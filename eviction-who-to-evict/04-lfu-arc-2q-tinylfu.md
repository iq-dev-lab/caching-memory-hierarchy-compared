# LFU·ARC·2Q·TinyLFU — LRU의 약점을 어떻게 보완하는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- LFU(Least Frequently Used)의 가정이 LRU와 어떻게 다른가? *오래된 hot 페이지 문제*가 무엇인가?
- ARC(Adaptive Replacement Cache)의 4개 리스트(T1/T2/B1/B2)는 각각 무엇을 추적하는가?
- 2Q가 InnoDB의 young/old sublist와 어떤 관계인가? 같은 아이디어인가?
- TinyLFU의 *admission control*은 왜 입장 단계에서 거르는가? Bloom filter 비슷한 sketch가 어떻게 작동하는가?
- Caffeine 라이브러리의 W-TinyLFU가 사실상 *현재 최고 캐시 알고리즘*으로 평가받는 이유는?

---

## 🔍 왜 이게 존재하는가

### 문제: LRU의 3대 실패 시나리오

```
[1] 스캔 오염 (Scan Pollution)
    풀스캔 한 번 = 핫 페이지 전체가 밀려남
    예: SELECT * FROM huge_table 후 다음 OLTP 쿼리 모두 디스크

[2] One-Hit Wonder
    한 번만 접근될 키도 일단 캐시 차지
    예: 봇 트래픽, 깨진 URL 패턴

[3] 주기적 워크로드
    워킹셋 > 캐시 크기, 라운드 로빈
    예: 캐시 500, 키 1000 라운드 로빈 → LRU 히트율 0%

→ LRU의 가정(시간 지역성)이 깨지는 워크로드들
→ 다른 신호(빈도, 입장 자격, 적응성)가 필요
```

### 4가지 대응책의 등장 순서

```
1980s LFU       : "빈도"로 LRU 보완
1994  LRU-2     : 두 번째 마지막 접근 시간 추적
1994  2Q        : LRU-2의 단순화, 두 단계 큐
2003  ARC       : LRU + LFU 적응형 균형 (IBM)
2015  TinyLFU   : 입장 단계 빈도 추정 (admission)
2016  W-TinyLFU : Caffeine, TinyLFU + 작은 LRU window
```

---

## 😱 잘못된 이해

### Before: LFU는 항상 LRU보다 좋다

```python
# ❌ 잘못된 이해
# "빈도가 시간보다 더 정확한 신호니까 LFU가 LRU보다 무조건 좋다"

# ✅ 실제:
# 단순 LFU의 치명적 약점:
#   "오래전에 1000번 접근됐던 키"가 영원히 못 빠짐
#   현재는 더 이상 hot이 아닌데도 빈도 카운터가 높아 살아있음
# → 워크로드 변화에 *극도로 느린* 적응
# 해결: LFU + decay (시간 지남에 따라 카운터 감소) — Redis allkeys-lfu
```

### Before: ARC는 너무 복잡하니까 그냥 LRU 쓰자

```c
// ❌ 잘못된 이해
// "ARC는 리스트 4개 관리해서 복잡함, 운영상 LRU가 안전"

// ✅ 실제:
// ARC의 구현 복잡도는 ~300줄 (memcached LRU의 ~2배)
// 워크로드 적응 자동 → 운영자의 튜닝 부담 *감소*
// 실측에서 LRU보다 hit rate 5~15%p 우위 (Megiddo 논문)
// IBM이 *특허*를 보유했었어서 OSS 채택이 늦었던 게 진짜 이유
//   (특허 만료 후 ZFS ARC, PostgreSQL 검토 등 확산)
```

### Before: TinyLFU = LFU 더 작게 만든 것

```java
// ❌ 잘못된 이해
// "TinyLFU = Tiny + LFU = 작은 LFU"

// ✅ 실제:
// TinyLFU는 LFU가 아니다.
// LFU: 모든 키의 정확한 빈도 추적
// TinyLFU: count-min sketch로 *근사 빈도* 추정 + *admission control*
//   = "새 키가 들어오려면 기존 victim보다 더 자주 접근됐어야 한다"
// 핵심은 LFU의 통계 + LRU의 캐시 = 두 알고리즘의 결합
```

---

## ✨ 올바른 이해와 패턴

### LFU — 빈도 기반

```
가정: "지금까지 자주 접근된 키가 앞으로도 자주 접근될 것"

자료구조:
  HashMap<Key, FreqNode>
  FreqList: 빈도별 LinkedList
  min_freq: 현재 최소 빈도

GET:
  키의 freq++, 다음 freq 리스트로 이동
PUT/축출:
  min_freq 리스트의 tail 축출

문제: 한 번 큰 빈도가 된 키는 영원히 우대
해결: 카운터 decay (시간 감소)

Redis LFU (log counter):
  실제 빈도가 아니라 *log-scaled* 카운터 사용
  확률적 증가: 빈도가 높을수록 증가 확률 ↓
  주기적 감소: lfu-decay-time (분 단위)
```

### ARC — 적응형 LRU + LFU 균형

```
4개 리스트:
  T1: "한 번만 접근된 페이지" (실제 캐시)
  T2: "두 번 이상 접근된 페이지" (실제 캐시)
  B1: T1에서 축출된 페이지의 *키만* (ghost)
  B2: T2에서 축출된 페이지의 *키만* (ghost)

자가 적응:
  p = T1의 목표 크기 (T2의 목표 = c - p)
  새 hit이 B1에서 → p 증가 (LRU 신호 강함)
  새 hit이 B2에서 → p 감소 (LFU 신호 강함)
  → 워크로드 *실시간 추적*

  ┌────────────┬────────────┐
  │     T1     │     T2     │  ← 실제 캐시 (총 c개)
  │ 한 번 접근  │ 자주 접근  │
  └────────────┴────────────┘
  ↑          ↑
  B1         B2  ← ghost 리스트 (키만 보관)
  T1 축출    T2 축출

핵심:
  ghost 리스트의 hit이 *워크로드 신호*
  B1 hit = "T1을 더 크게 했어야 했다" = LRU에 더 기울일 것
  B2 hit = "T2를 더 크게 했어야 했다" = LFU에 더 기울일 것
```

### 2Q — Johnson & Shasha 1994

```
3개 큐:
  A1in:   FIFO 큐, 처음 들어온 페이지
  A1out:  FIFO 큐, A1in에서 축출된 페이지의 키만 (ghost)
  Am:     LRU 큐, "검증된" 핫 페이지

규칙:
  새 페이지 → A1in 진입
  A1in 가득 → tail 축출, key를 A1out에 보존
  A1out 안의 키가 다시 접근되면 → Am LRU로 승격 (검증됨)
  Am 가득 → LRU 정책으로 축출

→ "한 번만 접근된 페이지"는 A1in을 지나가고 끝
→ "두 번 접근된 페이지"만 Am의 진짜 캐시에 들어옴
→ 스캔 오염 방지!

InnoDB young/old와 본질적으로 같은 아이디어:
  A1in ≒ old sublist
  Am   ≒ young sublist
  A1out ≒ (innodb_old_blocks_time 안의 시간 윈도)
```

### TinyLFU — Count-Min Sketch + admission

```
[1] 빈도 추정 — count-min sketch
    여러 해시 함수로 카운터 배열에 카운트
    실제 빈도 추정 (오차 있지만 *상한 보장*)
    공간 매우 작음 (~수 KB)

[2] Admission control — 입장 단계 거름망
    새 키 입장 시:
      sketch에서 새 키의 추정 빈도 = f_new
      victim 후보의 추정 빈도 = f_victim
      f_new > f_victim 이면 입장 허용
      아니면 입장 거부 → 캐시는 변하지 않음

[3] Aging — TinyLFU의 reset
    일정 카운트 도달 시 모든 카운터를 1/2로
    → "최근 빈도"에 더 무게

W-TinyLFU (Caffeine):
  작은 LRU window (예: 1%)
  나머지는 SLRU (Segmented LRU)
  Window는 burst 트래픽 흡수
  Main은 TinyLFU로 admission
  → 거의 모든 워크로드에서 OPT의 5%p 이내
```

---

## 🔬 레이어 가로지르기 — 알고리즘별 실제 채택처

### 6레이어 매핑

```
알고리즘        실제 채택 시스템                                  비고
──────────────────────────────────────────────────────────────
LFU            Redis allkeys-lfu / volatile-lfu                log counter + decay
               CPU L2 partial (BIP, DIP)                       하드웨어 hint
ARC            ZFS ARC (cache)                                  IBM 특허 → Sun 라이선스
               PostgreSQL (검토 단계)
               (RDB)IBM DB2 / Informix
2Q             FreeBSD UFS                                      파일 시스템 캐시
               MariaDB / 일부 변형                              
               InnoDB young/old ≒ 2Q 변형                       midpoint LRU
LRU-K          Oracle DB 일부 버전                              K=2 일반적
TinyLFU        Caffeine (Java)                                  Spring Boot 기본
W-TinyLFU      Caffeine (Spring Boot 캐시 기본)                 거의 모든 Java
               Spring 6 캐시 추상화 기본                        
               Aerospike, Apache Ignite 옵션                    
의사-LRU       CPU L1, L2 (Intel, AMD, ARM)                     Tree-PLRU
샘플링 LRU     Redis allkeys-lru                                k=5 기본
2-list Clock   Linux Page Cache                                 active/inactive
Clock-sweep    PostgreSQL                                       usage_count 0~5
```

### "같은 통찰"의 가족 관계

```
"한 번 본 것 vs 여러 번 본 것을 분리하라" 가족:
  InnoDB young/old sublist
  2Q (A1in / Am)
  LRU-2
  ARC (T1 / T2)
  Linux 2-list Clock (inactive / active)
  W-TinyLFU (Window / Main)

→ 5개 다른 시스템이 *같은 핵심 인사이트*를 다른 방식으로 구현
→ 스캔 오염 방지의 *동일한 답*
```

### 같은 워크로드에서 6 알고리즘 비교 (Web 트레이스)

```
워크로드: P1 트레이스 (Megiddo 논문)
캐시 크기: 4096

알고리즘     히트율    OPT 대비    메모리 / 엔트리
─────────────────────────────────────────────
OPT          51.6%    -           -
ARC          47.0%   -4.6%p       ~48 B
W-TinyLFU    47.2%   -4.4%p       ~32 B
LRU-2        46.8%   -4.8%p       ~32 B
2Q           45.0%   -6.6%p       ~24 B
LRU          39.4%   -12.2%p      ~24 B
LFU          25.5%   -26.1%p      ~16 B
FIFO         30.0%   -21.6%p      ~8 B

→ W-TinyLFU가 OPT에 가장 가까움
→ 단순 LFU는 실패 (적응성 없음)
```

---

## 💻 실험으로 확인하기

### 실험 1: 단순 LFU + 약점

```python
# lfu.py
import heapq
from collections import defaultdict

class LFUCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.data = {}
        self.freq = defaultdict(int)
        self.timestamp = 0
        self.last_access = {}

    def get(self, key):
        if key not in self.data:
            return None
        self.freq[key] += 1
        self.timestamp += 1
        self.last_access[key] = self.timestamp
        return self.data[key]

    def put(self, key, value):
        if key in self.data:
            self.data[key] = value
            self.freq[key] += 1
            return
        if len(self.data) >= self.capacity:
            # 가장 적은 빈도, 동일하면 가장 오래된 것
            victim = min(self.data, key=lambda k: (self.freq[k], self.last_access[k]))
            del self.data[victim]
            del self.freq[victim]
        self.data[key] = value
        self.freq[key] = 1
        self.timestamp += 1
        self.last_access[key] = self.timestamp

# 워크로드 변화 시나리오
# Phase 1: A를 1000번 접근 → A의 freq=1000
# Phase 2: A는 더 이상 안 씀, B/C/D를 각각 100번 접근
# 결과: A가 영원히 캐시에 남음 (freq 1000 vs 100)
# → LFU의 핵심 약점
```

### 실험 2: Redis LFU 사용 — log counter

```bash
# Redis LFU 활성화
redis-cli CONFIG SET maxmemory 100mb
redis-cli CONFIG SET maxmemory-policy allkeys-lfu

# 키별 LFU counter 확인
redis-cli SET mykey "value"
redis-cli OBJECT FREQ mykey
# (integer) 5  ← log-scaled counter (실제 빈도 아님)

# 1000번 GET 후
for i in $(seq 1 1000); do redis-cli GET mykey > /dev/null; done
redis-cli OBJECT FREQ mykey
# (integer) 12  ← 1000번 접근했는데 5 → 12만 증가
# 로그 스케일: 확률적 증가, 빈도가 높을수록 증가 확률 ↓

# Decay 확인
redis-cli CONFIG SET lfu-decay-time 1   # 1분마다 감소
# 1분 후
redis-cli OBJECT FREQ mykey
# (integer) 11  ← 1 감소

# Tunable
redis-cli CONFIG SET lfu-log-factor 10  # 카운터 증가 속도 조절
```

### 실험 3: ARC 시뮬레이션

```python
# arc.py — 단순화된 ARC
class ARCCache:
    def __init__(self, c):
        self.c = c
        self.p = 0          # T1 target size
        self.T1 = []        # 실제 캐시 (한 번만)
        self.T2 = []        # 실제 캐시 (여러 번)
        self.B1 = []        # ghost (T1에서 축출)
        self.B2 = []        # ghost (T2에서 축출)
        self.data = {}      # 실제 값

    def get(self, key):
        if key in self.T1:
            self.T1.remove(key)
            self.T2.insert(0, key)   # 두 번 접근 → T2 승격
            return self.data[key]
        if key in self.T2:
            self.T2.remove(key)
            self.T2.insert(0, key)   # T2 안에서 LRU 갱신
            return self.data[key]
        return None

    def put(self, key, value):
        # 1. ghost에서 hit?
        if key in self.B1:
            # B1 hit → p 증가 (T1 더 크게)
            self.p = min(self.c, self.p + max(1, len(self.B2) // max(1, len(self.B1))))
            self._replace(key)
            self.B1.remove(key)
            self.T2.insert(0, key)
            self.data[key] = value
            return
        if key in self.B2:
            # B2 hit → p 감소 (T2 더 크게)
            self.p = max(0, self.p - max(1, len(self.B1) // max(1, len(self.B2))))
            self._replace(key)
            self.B2.remove(key)
            self.T2.insert(0, key)
            self.data[key] = value
            return
        # 2. 새 키
        if len(self.T1) + len(self.B1) == self.c:
            if len(self.T1) < self.c:
                self.B1.pop()
                self._replace(key)
            else:
                victim = self.T1.pop()
                del self.data[victim]
        # ...
        self.T1.insert(0, key)
        self.data[key] = value

    def _replace(self, key):
        if self.T1 and (len(self.T1) > self.p or
                        (key in self.B2 and len(self.T1) == self.p)):
            victim = self.T1.pop()
            self.B1.insert(0, victim)
            if victim in self.data: del self.data[victim]
        elif self.T2:
            victim = self.T2.pop()
            self.B2.insert(0, victim)
            if victim in self.data: del self.data[victim]
```

### 실험 4: Caffeine W-TinyLFU 사용

```java
// build.gradle: implementation 'com.github.ben-manes.caffeine:caffeine:3.1.8'
import com.github.benmanes.caffeine.cache.*;

Cache<String, Long> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .recordStats()
    .build();

// 워크로드: Zipf 1.0 분포 100만 GET
Random r = new Random(42);
for (int i = 0; i < 1_000_000; i++) {
    int key = zipf.sample();
    cache.get("key" + key, k -> expensiveLoad(k));
}

CacheStats stats = cache.stats();
System.out.println("hit rate: " + stats.hitRate());
// 예상: ~87% (LRU는 같은 워크로드에서 ~81%)
// → 6%p 우위
```

### 실험 5: ARC vs LRU vs LFU 시뮬레이션

```python
# compare.py
import collections

def lru_sim(keys, cap):
    c = collections.OrderedDict(); h = 0
    for k in keys:
        if k in c: c.move_to_end(k); h += 1
        else:
            c[k] = 1
            if len(c) > cap: c.popitem(last=False)
    return h / len(keys)

def lfu_sim(keys, cap):
    d = {}; f = {}; h = 0
    for k in keys:
        if k in d:
            f[k] += 1; h += 1
        else:
            if len(d) >= cap:
                v = min(d, key=f.get)
                del d[v]; del f[v]
            d[k] = 1; f[k] = 1
    return h / len(keys)

# 워크로드 1: Zipf
import numpy as np
zipf_keys = np.random.zipf(1.2, 100_000) % 1000
print("Zipf LRU:", lru_sim(zipf_keys, 200))
print("Zipf LFU:", lfu_sim(zipf_keys, 200))
# 예상: LRU ~76%, LFU ~78%

# 워크로드 2: 변화하는 hot set
phase1 = np.random.choice(range(0, 100), 50_000)
phase2 = np.random.choice(range(100, 200), 50_000)
mixed = np.concatenate([phase1, phase2])
print("변화 LRU:", lru_sim(mixed, 50))
print("변화 LFU:", lfu_sim(mixed, 50))
# 예상: LRU ~50%, LFU ~30% ← LFU가 Phase 1 키 못 버림
```

---

## 📊 측정

### 알고리즘별 정확도 vs 비용 매트릭스

```
알고리즘         히트율 (OPT 대비)  메타데이터/엔트리   계산 비용/access
────────────────────────────────────────────────────────────────
OPT             100%                -                   -
W-TinyLFU       -5%p                ~32 B + sketch      sketch lookup
ARC             -5%p                ~48 B                4 리스트 검사
LRU-2           -5%p                ~32 B                heap ops
2Q              -7%p                ~24 B                FIFO + LRU
LRU             -12%p               ~24 B                DLL 갱신
LRU-K (K=2)     -6%p                ~40 B                K log N
LFU             -26%p               ~16 B                min freq
Clock           -13%p               1 비트              bit set
Random          -25%p               0                   random()
FIFO            -22%p               ~8 B                pointer
```

### 워크로드 의존성 — "한 알고리즘이 모든 워크로드에 최적이 아님"

```
워크로드            최고          LRU       LFU       ARC       W-TinyLFU
──────────────────────────────────────────────────────────────────
Zipf(1.0)          W-TinyLFU    81%       78%       86%       87%
Zipf(1.5)          비슷         92%       89%       93%       93%
순차 스캔          ARC          0%        0%        80%       85%
주기적 cyclic      ARC          0%        0%        45%       30%
변화하는 hot       W-TinyLFU    52%       30%       73%       78%
랜덤              모두 비슷    10%       10%       11%       11%

→ ARC와 W-TinyLFU가 *대부분 워크로드에서 LRU 압승*
→ 단순 LFU는 변화에 약함 (적응성 없음)
```

### Spring Boot 캐시 — 실측 (실제 서비스)

```
한 e-commerce 서비스의 상품 캐시 (캐시 크기 100K, 트래픽 10K rps):

알고리즘          평균 히트율   p99 latency  GC 부담
─────────────────────────────────────────────────
ConcurrentHashMap 단순 (수동)  72%          15 ms       ↑
Caffeine LRU                   78%          8 ms        ↓
Caffeine W-TinyLFU (기본)      89%          7 ms        ↓
Redis allkeys-lru              82%          4 ms (네트워크) -

→ Caffeine W-TinyLFU가 같은 메모리로 17%p 더 높은 히트율
→ DB 부하 1/4로 감소
```

---

## 🤔 트레이드오프

### 알고리즘 선택 결정 트리

```
워크로드 알 수 있나?
├─ Yes — Zipf 안정
│   └─ LRU 충분 (단순함이 미덕)
├─ Yes — 빈도 우세 + 변화 없음
│   └─ LFU + decay
├─ Yes — 자주 스캔
│   ├─ DB → InnoDB young/old (2Q 변형)
│   └─ App → 2Q, ARC, TinyLFU
└─ No — 운영 중 워크로드 변화
    └─ ARC, W-TinyLFU (자가 적응)

운영 환경?
├─ 단일 스레드 (Redis) → 샘플링 LRU/LFU
├─ 멀티 스레드 (App) → Caffeine W-TinyLFU
├─ OS 페이지 → 2-list Clock (이미 채택)
└─ CPU → Tree-PLRU (다음 문서)

특허/라이선스?
├─ ARC: 만료됨 (구 IBM, 현재 자유)
└─ TinyLFU: Apache 2.0 (Caffeine)
```

### 각 알고리즘의 *진짜* 비용

```
LFU:
  ✅ 안정 워크로드에서 LRU 우위
  ❌ 변화 적응 못함 (오래된 hot 영원히)
  ⚠ decay 메커니즘 필요 (튜닝 어려움)

ARC:
  ✅ 자가 적응, OPT에 가까움
  ❌ 4 리스트 관리 — 메모리 2배
  ⚠ ghost 리스트도 캐시 크기만큼 → 운영 메모리 검토

2Q:
  ✅ 스캔 내성, ARC보다 단순
  ❌ A1in 크기 수동 튜닝
  ⚠ ghost 리스트 크기 결정

TinyLFU/W-TinyLFU:
  ✅ admission control로 one-hit 차단
  ✅ Count-min sketch가 매우 작음 (~수 KB)
  ❌ 하드웨어 부담 (해시 다회)
  ⚠ aging 주기 결정
```

---

## 📌 핵심 정리

```
LRU의 3대 약점과 해결책
  스캔 오염     → 2Q, ARC, InnoDB young/old, 2-list Clock
  one-hit       → TinyLFU admission control
  주기적 변화  → ARC, W-TinyLFU 자가 적응

LFU
  가정: "지금까지 자주 접근 = 앞으로도 자주"
  약점: 오래된 hot 못 버림
  실용형: log counter + decay (Redis)

ARC (IBM, 2003)
  T1/T2 + B1/B2 (ghost) 4 리스트
  ghost hit이 워크로드 신호
  자가 적응 — 운영자 튜닝 불필요
  실측 OPT의 5%p 이내

2Q (Johnson 1994)
  A1in (FIFO) + Am (LRU)
  "두 번 접근된 것만 진짜 캐시로"
  InnoDB young/old와 같은 인사이트

TinyLFU
  Count-min sketch (~수 KB)로 빈도 추정
  Admission control: f_new > f_victim 일 때만 입장
  Aging으로 카운터 reset

W-TinyLFU (Caffeine, 2016)
  작은 LRU window + TinyLFU main
  burst 흡수 + admission
  거의 모든 워크로드에서 OPT의 5%p 이내
  Java 진영의 사실상 표준

6레이어 채택 현황
  Redis        : allkeys-lfu (log counter)
  Caffeine     : W-TinyLFU (Spring Boot 기본)
  ZFS          : ARC
  MySQL InnoDB : young/old sublist (2Q 변형)
  PostgreSQL   : clock-sweep (다른 가족)
  Linux        : 2-list Clock (같은 인사이트)

핵심 통찰
  "한 알고리즘이 모든 워크로드에 최적이 아니다"
  → 워크로드 가정에 베팅
  → 자가 적응 알고리즘(ARC, W-TinyLFU)이 안전한 기본값

다음 문서 예고
  05 → CPU 캐시의 Tree-PLRU
     하드웨어 비용이 알고리즘 선택을 *완전히 결정*
  06 → 6레이어 매핑 표 (이 챕터 종합)
```

---

## 🤔 생각해볼 문제

**Q1.** Redis의 `lfu-log-factor`와 `lfu-decay-time`의 두 파라미터는 LFU의 두 약점("증가 끝없음"과 "감소 없음")을 각각 해결한다. 이 두 파라미터를 *모두* 0으로 설정하면 무슨 일이 일어나는가?

**Q2.** ARC의 ghost 리스트(B1, B2)는 *값을 저장하지 않는다*. 그런데도 메모리를 캐시 크기만큼 차지한다. 왜 ghost 리스트를 더 작게 만들면 안 되는가? 또는, ghost를 더 크게 만들면 어떤 이득이 있는가?

**Q3.** TinyLFU의 count-min sketch는 *false positive*(실제보다 빈도를 높게 추정)는 가능하지만 *false negative*는 불가능하다. 이 특성이 admission control의 안전성에 어떻게 기여하는가?

> 💡 **해설**
>
> **Q1.** `lfu-log-factor=0`이면 카운터 증가가 *확률적*이 아닌 *항상 증가*가 된다. 단, Redis LFU의 카운터는 8 비트(0~255 max)로 제한되어 있어 빠르게 255에 saturate. 매우 hot한 키와 약간 hot한 키의 카운터가 모두 255가 되어 *구분 불가*. `lfu-decay-time=0`이면 카운터가 *시간 감소 안 함*. 한 번 hot이 된 키가 영원히 hot으로 인식. 두 파라미터를 *모두 0*으로 설정하면: 시작 시점에 hot이 된 키들이 모두 255로 빠르게 차고, 그 후로는 모든 키의 카운터가 255라 빈도 비교 의미가 없어짐. 사실상 *FIFO에 가까운 행동*(아무거나 빼게 됨)으로 퇴화. 워크로드 변화도 못 잡고 동율 비교도 못함. Redis 운영 가이드가 lfu-log-factor 10, lfu-decay-time 1을 기본값으로 권장하는 이유: 로그 스케일 증가로 카운터 saturate 회피, 1분 단위 감소로 변화 적응 보장. 두 파라미터는 LFU를 *현실 운영 가능*하게 만드는 안전장치.
>
> **Q2.** Ghost 리스트는 "이 키가 *최근에 캐시에 있었지만 축출됐다*"는 *기억*을 보존한다. 메모리 = key 자체만 보존 (값은 안 보존) ≒ key당 ~24B. 캐시 크기 100만이면 ghost 리스트 메모리 ≒ 24MB. ARC가 ghost 리스트를 캐시 크기만큼 유지하는 이유: ARC의 적응성은 "B1/B2 hit"이 신호이고, ghost 크기 = "얼마나 먼 과거까지 기억할 것인가"를 결정. ghost가 너무 작으면: 축출 직후 다시 요청된 키가 ghost에서 hit 못하고 새 키로 인식 → p (T1/T2 비율)가 갱신되지 않음 → 자가 적응 망함. ghost가 더 크면: 더 오래된 축출까지 기억 → 워크로드 변화 신호를 더 정확히 잡음 → 적응이 더 정밀. 하지만 비용도 증가 — ghost 메모리 + ghost 검색 시간. ARC 논문의 분석: ghost = c (캐시 크기와 동일)가 sweet spot — 적응성 충분 + 메모리 부담 작음(값 미저장이므로). 이게 ARC를 "메모리 2c 알고리즘"으로 분류하는 이유. 실용적 절충: PostgreSQL이 ARC를 채택 안 한 한 가지 이유가 이 ghost 메모리 부담 + 페이지 단위에서는 ghost 비용이 명목 메모리 대비 큼.
>
> **Q3.** Count-min sketch의 보장: 실제 빈도 ≤ 추정 빈도 (절대 부족 추정 안 함). 해시 충돌로 추정이 *높아질 수* 있지만 *낮아질 수는 없음*. Admission control의 의사 코드: `if estimated_freq(new_key) > estimated_freq(victim_key): admit`. 만약 false negative가 가능하면 (실제로 자주 접근될 key의 빈도를 낮게 추정), hot한 새 키가 입장 거부되는 *심각한 누락*이 발생. 캐시 효율이 크게 떨어짐. False positive(victim의 빈도를 높게 추정)는 *반대 방향*: hot한 새 키도 입장 못함 가능. 그런데 sketch의 핵심 보장은 *실제 빈도가 추정보다 크지 않다*. 즉 *낮은 빈도의 victim의 추정이 더 높게 나올 수* 있지만, 그것보다 *낮은 추정을 가진 새 키*는 *진짜로 더 낮은 빈도*. 이게 admission control의 안전성: false positive로 *잘못 입장 막을 수* 있지만, *잘못 입장 허용하지는 않음*. 캐시의 hot 키 보호를 우선시 — 새 키가 들어와 hot 키 밀어내는 *나쁜 일*은 절대 안 일어남. 워크로드 변화로 새 hot이 생겨도 다행히 (1) 그 새 키도 sketch에 카운트 누적, (2) Aging으로 주기적 reset, (3) W-TinyLFU의 small LRU window가 즉시 흡수 → 시간이 지나면 새 hot도 main에 입장. 결국 "안전 우선 + 시간 적응"의 우아한 설계.

---

<div align="center">

**[⬅️ 이전: Clock](./03-clock.md)** | **[다음: CPU 캐시 의사-LRU ➡️](./05-pseudo-lru.md)**

</div>
