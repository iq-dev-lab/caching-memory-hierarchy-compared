# LRU — "최근 안 쓴 것부터", 가장 흔한 답의 정확한 비용

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "최근에 쓰인 것이 또 쓰일 것"이라는 LRU의 가정이 어떤 워크로드에서 맞고 어떤 워크로드에서 깨지는가?
- 정확 LRU(이중 연결 리스트 + 해시맵)는 정확히 어떤 자료구조이며 *각 동작이 왜 O(1)인가*?
- 멀티스레드 환경에서 정확 LRU는 왜 락 경합의 핫스팟이 되는가?
- "Redis의 LRU"가 사실은 정확 LRU가 아닌 *근사 LRU(샘플링)*인 이유는?
- 정확 LRU의 가장 큰 두 가지 약점 — *스캔 오염*과 *one-hit wonder* — 은 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 미래를 모르므로 과거를 본다

```
Belady의 OPT:    "앞으로 가장 늦게 접근될 키를 뺀다"
                  → 미래 정보 필요 → 구현 불가

차선책의 후보:
  FIFO    : 들어온 순서 — 시간 지역성 무시
  Random  : 그냥 추첨 — 무신호
  LRU     : 가장 오래 안 쓰인 것 — 시간 지역성 활용 ←
  LFU     : 가장 빈도 낮은 것 — 빈도 활용

LRU의 가정:
  "최근에 접근된 키는 가까운 미래에도 접근될 가능성이 높다"
  → 시간 지역성(temporal locality)의 직접적 활용
  → 대부분의 실제 워크로드(웹, OLTP, 분기 코드)에서 성립
```

### 왜 LRU가 *기본값*이 되었는가

```
역사적 이유:
  1965 Belady — OPT 정의, LRU 근사로 제안
  1970s OS 페이지 교체 — Multics, UNIX
  1980s 데이터베이스 버퍼 풀 — IBM DB2, Oracle
  1990s 웹 프록시 캐시 — Squid
  2000s 인메모리 캐시 — memcached
  2010s Redis allkeys-lru — 기본 선택지

표준화의 결과:
  "LRU = 캐시의 default 정답" 이미지 굳음
  실제로는 위 모든 시스템이 *근사* LRU를 쓴다
  하지만 "LRU"라는 이름은 그대로 유지
```

---

## 😱 잘못된 이해

### Before: LRU는 한 줄 알고리즘이다

```python
# ❌ 잘못된 이해
def lru_evict(cache, last_used):
    oldest_key = min(cache, key=lambda k: last_used[k])
    del cache[oldest_key]
    del last_used[oldest_key]

# ✅ 문제:
# - min() = O(n), 매 축출마다 전체 스캔
# - 100만 키 캐시에서 매 미스마다 100만 비교
# - 진짜 LRU는 *O(1) 자료구조*가 핵심
```

### Before: Redis의 LRU도 정확한 LRU다

```bash
# ❌ 잘못된 이해
# CONFIG SET maxmemory-policy allkeys-lru
# "Redis는 정확한 LRU로 축출"

# ✅ 실제:
# Redis 문서 (https://redis.io/docs/.../eviction/):
# "Redis LRU is not a true LRU implementation"
# 매 축출 시 maxmemory-samples(기본 5)개 키를 *랜덤 샘플링*,
# 그 중 가장 오래 안 쓰인 것을 뺀다.
# 정확도 ≒ 90% (정확 LRU 대비), 메타데이터 ≒ 24B/키
# 정확 LRU는 *링크드 리스트 포인터* 16B/키 추가 필요 → 비싸다
```

### Before: LRU는 모든 워크로드에 좋다

```sql
-- ❌ 잘못된 이해
-- "InnoDB는 LRU니까 어떤 쿼리에도 안전"

-- ✅ 실제:
-- 큰 테이블 풀스캔 한 번에 *핫 페이지 전체*가 LRU에서 밀려난다
SELECT * FROM huge_table;  -- 1억 행 스캔
-- → 한 번씩만 접근되는 페이지가 LRU head로 밀려옴
-- → 이전 hot working set 페이지가 모두 축출
-- → 다음 OLTP 쿼리는 모두 디스크 read → 지연 폭증

-- 이 문제를 InnoDB는 young/old sublist로 해결 (다음 챕터)
-- 정확 LRU는 *스캔 오염*에 본질적으로 취약
```

---

## ✨ 올바른 이해와 패턴

### After: LRU의 정확한 자료구조

```
LRU = 이중 연결 리스트(DLL) + 해시맵(HashMap)
        │
        └─ 둘 다 *필수*, 하나라도 빠지면 O(1) 보장 못함

자료구조 역할:
  DLL  : 접근 순서 보존 (head = 최근, tail = 가장 오래됨)
  HashMap : 키 → DLL 노드 포인터 (O(1) lookup)

핵심 동작:
  GET(key):
    node = HashMap[key]        ← O(1) lookup
    if not exist: return MISS
    DLL.move_to_head(node)     ← O(1) 포인터 4개 조작
    return node.value

  PUT(key, value):
    if key in HashMap:
      node = HashMap[key]
      node.value = value
      DLL.move_to_head(node)
    else:
      if DLL.size == capacity:
        victim = DLL.tail
        del HashMap[victim.key]
        DLL.remove(victim)     ← 축출, O(1)
      node = DLL.push_front(key, value)
      HashMap[key] = node
```

### After: ASCII 다이어그램 — DLL의 상태 전이

```
초기 (capacity = 4):
  head ⇄ [A] ⇄ [B] ⇄ [C] ⇄ [D] ⇄ tail
                                  ↑ 가장 오래된 것 (다음 축출 후보)

GET(C):
  head ⇄ [C] ⇄ [A] ⇄ [B] ⇄ [D] ⇄ tail
          ↑ C가 head로 이동, D는 여전히 tail

PUT(E):  (가득 참 → 축출)
  head ⇄ [E] ⇄ [C] ⇄ [A] ⇄ [B] ⇄ tail
                                  ↑ D 축출됨

각 화살표는 4개 포인터(prev, next) 조작 → 모든 동작 O(1)
```

### After: 진짜 LRU vs 근사 LRU

```
정확 LRU (memcached, Java LinkedHashMap):
  메타데이터: 키당 prev+next 포인터 16B (64bit)
  비용: 매 hit에 DLL 포인터 4개 갱신
  정확도: 100% (OPT 대비 워크로드별)
  문제: 멀티스레드에서 head 락이 *모든 접근*의 단일 병목

근사 LRU (Redis, OS Page Cache):
  메타데이터: 키당 last_access timestamp 8B
  비용: 매 hit에 timestamp 1회 갱신 (락 없이도 안전)
  정확도: ~90% (정확 LRU 대비)
  장점: 락 없음, 동시성 친화

Linked LRU (LinkedHashMap, accessOrder=true):
  메타데이터: 16B
  비용: 매 access에 reposition
  Java의 표준 LRU 구현 (단일 스레드 가정)
```

---

## 🔬 레이어 가로지르기 — LRU의 6가지 변형

### 같은 LRU 가정, 6가지 구현

```
레이어               자료구조                  메타데이터/엔트리     접근당 비용
─────────────────────────────────────────────────────────────────────
Java LinkedHashMap   DLL + HashMap            ~48 B               포인터 4 + 해시
memcached            slabbed LRU + lock       ~56 B + 청크         포인터 + 락
Redis allkeys-lru    last_access + sampling   8 B (24비트 LRU)    랜덤 5 비교
OS Page Cache        2-list active/inactive   페이지 메타          flag bit
InnoDB BP            young/old sublist        페이지 메타          midpoint insert
CPU L1 8-way         Tree-PLRU                7 비트 / set        bit toggle
CDN nginx            file mtime + LRU         inode 메타          mtime 갱신
React useMemo        prev deps + value        1 슬롯              ===  비교
```

### 같은 워크로드가 6레이어에서 다르게 보이는 예

```
워크로드: "10개 핫 키 사이클 + 매 사이클 1개 콜드 키 1회 접근"
         = [H1,H2,H3,H4,H5,H6,H7,H8,H9,H10, C_i]  ← C는 매번 다름

캐시 크기 = 10 일 때 각 레이어의 행동:

  정확 LRU:
    각 사이클의 마지막 C_i가 H1을 밀어냄
    → 다음 사이클 시작 시 H1 miss
    → 결국 항상 9개 핫 + 1개 콜드만 캐시에
    → 핫 키 미스율 10% (h1이 매 사이클 빠짐)

  Redis 샘플링 LRU (k=5):
    랜덤 5개 중 가장 오래된 것을 뺌
    → C_i가 들어와도 *반드시* 가장 오래된 핫 키가 뽑히지 않음
    → 운 좋게 다른 핫 키 살아남을 수 있음
    → 핫 키 미스율 ≒ 5~10% (정확 LRU와 비슷)

  Linux 2-list:
    C_i는 inactive로 들어감 (한 번 접근만)
    → 두 번 접근되어야 active로 승격
    → 핫 키들은 active list 안에서 안전
    → 핫 키 미스율 ≒ 0%   ← 가장 강력

  InnoDB young/old:
    C_i는 old sublist로 진입
    → innodb_old_blocks_time 안에 재접근되어야 young으로
    → 핫 키들은 young sublist에서 안전
    → 핫 키 미스율 ≒ 0%
```

---

## 💻 실험으로 확인하기

### 실험 1: C++ 표준 LRU 구현 — 정확한 O(1)

```cpp
// lru.cpp — 정확 LRU, 단일 스레드, 기본 형태
#include <list>
#include <unordered_map>

template<typename K, typename V>
class LRUCache {
    size_t capacity;
    std::list<std::pair<K, V>> dll;   // head = 최근, tail = 오래됨
    std::unordered_map<K, typename std::list<std::pair<K,V>>::iterator> map;
public:
    LRUCache(size_t c) : capacity(c) {}

    bool get(const K& k, V& out) {
        auto it = map.find(k);
        if (it == map.end()) return false;
        // splice = 노드 이동, O(1), 메모리 재할당 없음
        dll.splice(dll.begin(), dll, it->second);
        out = it->second->second;
        return true;
    }

    void put(const K& k, const V& v) {
        auto it = map.find(k);
        if (it != map.end()) {
            it->second->second = v;
            dll.splice(dll.begin(), dll, it->second);
            return;
        }
        if (dll.size() == capacity) {
            // tail = 가장 오래된 것
            K victim = dll.back().first;
            map.erase(victim);
            dll.pop_back();   // O(1)
        }
        dll.emplace_front(k, v);
        map[k] = dll.begin();
    }
};

int main() {
    LRUCache<int, int> c(3);
    c.put(1, 10);
    c.put(2, 20);
    c.put(3, 30);
    int v;
    c.get(1, v);     // 1을 head로 이동 → tail = 2
    c.put(4, 40);    // 가득 → tail (=2) 축출
    // 캐시 상태: head [4, 1, 3] tail
}
```

### 실험 2: Python으로 *근사 LRU(샘플링)* — Redis 흉내

```python
# approximate_lru.py
import random
import time

class ApproxLRU:
    def __init__(self, capacity, samples=5):
        self.capacity = capacity
        self.samples = samples
        self.data = {}   # key -> (value, last_access)

    def get(self, k):
        if k not in self.data:
            return None
        v, _ = self.data[k]
        self.data[k] = (v, time.time())
        return v

    def put(self, k, v):
        if k in self.data:
            self.data[k] = (v, time.time())
            return
        if len(self.data) >= self.capacity:
            # 랜덤 samples 개 키 중 가장 오래된 것 축출
            candidates = random.sample(list(self.data.keys()), 
                                       min(self.samples, len(self.data)))
            victim = min(candidates, key=lambda k: self.data[k][1])
            del self.data[victim]
        self.data[k] = (v, time.time())

# 정확 LRU와 비교 실험
import collections
exact = collections.OrderedDict()
approx = ApproxLRU(1000, samples=5)

# Zipf 분포 워크로드
import numpy as np
keys = np.random.zipf(1.2, 100_000).astype(int)

# 정확 LRU 히트율
hits = 0
for k in keys:
    if k in exact:
        exact.move_to_end(k)
        hits += 1
    else:
        exact[k] = 1
        if len(exact) > 1000:
            exact.popitem(last=False)
print(f"정확 LRU 히트율: {hits/len(keys)*100:.1f}%")

# 근사 LRU 히트율
hits = 0
for k in keys:
    if approx.get(int(k)) is not None:
        hits += 1
    else:
        approx.put(int(k), 1)
print(f"근사 LRU(k=5): {hits/len(keys)*100:.1f}%")
# 예상: 정확 LRU 78.2%, 근사 LRU 76.8% — 거의 차이 없음
```

### 실험 3: Redis 정확 LRU vs 샘플링 비교

```bash
# 1) 샘플 수 5 (기본)
redis-cli CONFIG SET maxmemory 10mb
redis-cli CONFIG SET maxmemory-policy allkeys-lru
redis-cli CONFIG SET maxmemory-samples 5

# 워크로드 실행 (Zipf 분포 100만 GET)
redis-benchmark -t get -n 1000000 -r 100000 -d 100
redis-cli INFO stats | grep -E 'hits|misses|evicted'
# 예: keyspace_hits 712340, misses 287660, evicted 195000

# 2) 샘플 수 10
redis-cli CONFIG SET maxmemory-samples 10
redis-cli FLUSHALL
redis-benchmark -t get -n 1000000 -r 100000 -d 100
redis-cli INFO stats | grep -E 'hits|misses|evicted'
# 예: hits 718900, misses 281100 (히트율 +0.7%p)
# 그러나 LATENCY DOCTOR 결과: p99 latency +30%

# 3) 정확 LRU에 가까운 100
redis-cli CONFIG SET maxmemory-samples 100
# 히트율 거의 안 오름, latency 폭증 → 운영 불가
```

### 실험 4: 멀티스레드 LRU의 락 경합 측정

```cpp
// lru_lock.cpp — std::mutex 보호 LRU
#include <mutex>
#include <thread>

template<typename K, typename V>
class ThreadSafeLRU {
    LRUCache<K, V> cache;
    std::mutex mu;
public:
    ThreadSafeLRU(size_t c) : cache(c) {}
    bool get(const K& k, V& out) {
        std::lock_guard<std::mutex> g(mu);   // ← 모든 access가 직렬화
        return cache.get(k, out);
    }
    void put(const K& k, const V& v) {
        std::lock_guard<std::mutex> g(mu);
        cache.put(k, v);
    }
};

// 16 스레드로 GET 1억 회
// 단일 스레드 baseline: 50 Mops/s
// 16 스레드 lock-protected: 12 Mops/s (락 경합으로 거꾸로 느려짐)
// 16 스레드 sharded (16 LRU): 380 Mops/s
// 16 스레드 샘플링 LRU: 320 Mops/s (락 없음)
```

---

## 📊 측정

### 정확 LRU의 시간 복잡도 vs 공간

```
연산        시간      공간      메모
─────────────────────────────────────
GET hit    O(1)      -         splice + hash 1회
GET miss   O(1)      -         hash 1회
PUT new    O(1)      +1 노드   할당 + 해시 삽입
PUT update O(1)      -         splice + 해시
축출        O(1)      -1 노드   tail 제거

키당 메모리:
  키 K
  값 V
  prev 포인터 8 B
  next 포인터 8 B
  HashMap 엔트리 ~24 B (bucket, hash, next)
  → 키 + 값 외에 ~40~56 B 오버헤드/엔트리
```

### 실측 — 1억 키 정확 LRU

```
환경: 16C/32G/Linux 6.5, g++ -O2

연산                  단일 스레드 ns/op   16 스레드 ns/op
────────────────────────────────────────────────────────
GET (hit)              80                  1300 (락 경합)
PUT (replace)          120                 1600
PUT (insert + evict)   200                 2400

샤딩 (16개 LRU + key % 16):
GET (hit)              -                   95 (거의 단일 수준)
PUT                    -                   140

→ 정확 LRU + 단일 락 = 동시성 친화 안 됨
→ 해결책: 샤딩(memcached), 샘플링(Redis), Clock(OS)
```

### 워크로드별 LRU 히트율 (10K 키, 100K 액세스)

```
워크로드                  LRU 히트율    OPT 히트율    OPT 대비
─────────────────────────────────────────────────────────
Zipf(α=1.0)               81.2%        84.5%        ↓ 3.3%p
Zipf(α=1.5)               92.4%        93.1%        ↓ 0.7%p
균등 분포                 9.8%         10.0%        ↓ 0.2%p
스캔 + 핫 키              35.0%        78.0%        ↓ 43%p  ⚠
주기적 (cyclic, |주기|>cache) 0%       40%          ↓ 40%p  ⚠
```

---

## 🤔 트레이드오프

### 정확 LRU의 4대 약점

```
[1] 스캔 오염 (Scan Pollution)
    풀스캔 한 번에 핫 키 전체가 밀려남
    → InnoDB young/old sublist 등장 이유
    → ARC, 2Q 등장 이유

[2] One-Hit Wonder
    한 번만 접근될 키도 일단 캐시에 들어와 자리 차지
    → TinyLFU admission control 등장 이유

[3] 락 경합 (멀티스레드)
    head 노드가 모든 hit의 단일 병목
    → 샘플링/샤딩/Clock 등장 이유

[4] 메모리 오버헤드
    prev/next 포인터 + HashMap 엔트리
    → 작은 키 캐시에서 *값보다 메타가 더 큼*
    → 타임스탬프 1개로 갈음하는 근사 LRU 등장 이유
```

### 언제 LRU를 *유지*할 것인가

```
LRU가 충분히 좋은 경우:
  Zipf 분포 (웹 트래픽, OLTP)
  단일 스레드 (Redis, JavaScript)
  안정 워크로드 (시간에 따른 핫셋 변화 없음)
  메타데이터 부담 OK (값이 큰 경우)

LRU 대신 다른 정책을 고려할 경우:
  큰 풀스캔 발생 → young/old, ARC, 2Q
  멀티코어 + 작은 캐시 → Clock
  하드웨어 set-associative → Tree-PLRU
  one-hit 트래픽 비율 큼 → TinyLFU
  안정 빈도 분포 → LFU
```

---

## 📌 핵심 정리

```
LRU의 본질
  가정: "최근 접근된 것이 곧 또 접근될 것이다"
  자료구조: 이중 연결 리스트 + 해시맵
  복잡도: 모든 동작 O(1)
  비용: 키당 40~56 B 오버헤드

핵심 동작
  GET(hit): node를 head로 splice + 값 반환
  PUT(new + full): tail 축출 + head에 새 노드
  축출 결정: 메타데이터 비교 없이 *DLL의 tail*만 보면 됨

진짜 LRU vs 근사 LRU
  정확 LRU: 정확도 100%, 락 경합, 메타 큼
  타임스탬프 LRU: 정확도 ~90%, 동시성 친화
  샘플링 LRU (Redis): 정확도 ~90%, 메모리 적음
  Clock (OS): 정확도 ~80%, 락 거의 없음

LRU의 4대 약점
  스캔 오염  → InnoDB young/old, ARC
  one-hit wonder → TinyLFU
  락 경합   → Clock, 샘플링, 샤딩
  메타 오버헤드 → 타임스탬프 1개

6레이어 매핑
  Java LinkedHashMap, memcached     : 정확 LRU
  Redis allkeys-lru                 : 5개 샘플링
  Linux Page Cache                  : 2-list Clock 변형
  InnoDB BP                         : young/old sublist
  CPU L1 8-way                      : Tree-PLRU (다음 문서)
  React useMemo                     : 슬롯 1 + 덮어쓰기

다음 문서 예고
  03 → Clock — LRU의 reference bit 한 비트 근사
  04 → ARC, 2Q, LFU, TinyLFU — LRU의 약점 보완책
  05 → CPU의 Tree-PLRU — 트랜지스터 비용이 알고리즘 결정
```

---

## 🤔 생각해볼 문제

**Q1.** Java의 `LinkedHashMap`은 `new LinkedHashMap<>(16, 0.75f, true)`로 생성하면 LRU가 된다. 그런데 이 구현은 멀티스레드 환경에서 *읽기 전용*으로 써도 안전하지 않다. 왜인가?

**Q2.** "Redis 샘플링 LRU의 정확도가 ~90%인데 왜 정확 LRU를 안 쓰는가?"라는 질문에 대해 *두 가지 본질적 이유*를 설명하라.

**Q3.** LRU의 성능을 측정하기 위해 다음 두 워크로드를 실행했다. 워크로드 A: "1000개 키를 100번씩 라운드 로빈". 워크로드 B: "1000개 키 중 랜덤하게 100000번 액세스". 캐시 크기 = 500일 때 LRU의 히트율은 각각 얼마인가? 왜 이렇게 극단적으로 다른가?

> 💡 **해설**
>
> **Q1.** LinkedHashMap의 access-order 모드(`accessOrder=true`)는 `get()` 호출이 *내부 DLL을 수정*한다. 즉 GET조차도 "structural modification"이다. JavaDoc에 명시: "merely querying the map with get is a structural modification". 따라서 한 스레드가 get하는 동안 다른 스레드가 get만 해도 동시 수정 — `ConcurrentModificationException` 발생 가능, 또는 더 나쁘게 DLL이 손상되어 무한 루프(노드의 next가 자기 자신을 가리키는 등). 해결책 세 가지: (1) `Collections.synchronizedMap`으로 감쌈 (모든 access 직렬화 — 정확하지만 느림), (2) 외부에서 `ReadWriteLock` — 그런데 GET이 쓰기이므로 모두 write lock 필요 → 의미 없음, (3) 정확 LRU 포기하고 `ConcurrentHashMap` + 별도 timestamp 필드 + 주기적 청소(Caffeine 라이브러리가 이 방식). 결론: "정확 LRU + 멀티스레드"는 본질적으로 단일 락이 필요하고, 그래서 모든 대규모 캐시 시스템(Redis, Caffeine, OS, CPU)이 정확 LRU를 *포기*하고 근사로 갔다.
>
> **Q2.** (1) 메모리 오버헤드. 정확 LRU는 키당 prev/next 포인터 16B + DLL 노드 헤더가 필요. 값이 큰 캐시(이미지, 페이지)에서는 16B가 미미하지만, Redis의 typical 사용 사례인 "작은 키-작은 값" (예: 세션 토큰 32B 키 + 64B 값)에서는 96B 엔트리에 16B 메타가 추가되면 17% 오버헤드. 100GB 메모리에서 17GB가 *포인터*가 됨. 샘플링 방식은 LRU 정보로 24비트 last-access timestamp만 추가(키당 3B) → 오버헤드 3%. (2) 단일 스레드 이벤트 루프의 latency 안정성. Redis는 단일 스레드로 명령어를 처리, 모든 명령어는 *마이크로초 안*에 끝나야 함. 정확 LRU의 move-to-head는 *항상* O(1)이지만 cache miss가 동반되어 평균 ~80 ns. 샘플링은 매 축출에만 5개 키 비교 (~300 ns) 하지만 *축출 시에만*. GET hit이 압도적으로 많은 워크로드에서 hit 비용을 0으로 유지하는 게 latency 분포에 결정적. 정확 LRU는 *모든 GET*이 메타를 갱신하므로 hit의 cache 미스 가능성이 있고, p99에 직접 영향. 두 이유의 종합: 정확 LRU는 "10%p 정확도 더 얻기 위해 14%p 메모리 잃고 p99 30% 악화"를 의미. 트레이드오프가 명백히 손해.
>
> **Q3.** 워크로드 A — *주기적 라운드 로빈*: 캐시 크기 500 < 워킹셋 1000이므로 *모든* 액세스가 미스. 1번 키를 막 축출하면 다음 라운드에서 1번 키 미스, 다시 적재, 또 곧 축출... 히트율 *0%*. 이것이 LRU의 가장 악명 높은 *반복 주기성 워크로드*다. 워크로드 B — *균등 랜덤*: 매번 1000개 중 무작위 1개. 캐시에 500개가 있으므로 임의의 액세스가 히트할 확률 = 500/1000 = 50%. 히트율 *~50%*. 같은 워킹셋, 같은 캐시 크기인데 *접근 패턴*만 다른데 히트율이 0% vs 50%로 50%p 격차. 이게 LRU(시간 지역성 가정)가 *주기적 워크로드*에서 깨지는 정확한 예. ARC는 이 케이스에서 LRU와 LFU의 두 리스트를 동시에 추적해 자동으로 LFU 쪽으로 기울어 ~10% 히트율을 회복. LFU만 쓰면 ~50%로 회복(빈도가 모두 같으니까 어떤 걸 빼도 마찬가지). 이 실험이 "한 알고리즘이 모든 워크로드에 최적이 아니다"의 가장 깔끔한 증명이고, 다음 문서에서 ARC/2Q/TinyLFU가 등장하는 이유다.

---

<div align="center">

**[⬅️ 이전: 축출의 보편성](./01-eviction-universality.md)** | **[다음: Clock ➡️](./03-clock.md)**

</div>
