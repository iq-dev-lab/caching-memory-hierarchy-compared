# 시간 지역성 — 최근 본 건 또 본다, 그리고 그것이 LRU의 전부다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "최근 접근한 데이터를 또 접근할 것"이라는 가정은 *어떤 통계적 성질*에 근거하는가?
- Redis의 핫 키, InnoDB의 핫 페이지, V8의 핫 함수, CPU의 핫 캐시라인이 왜 *같은 현상의 다른 이름*인가?
- Zipf 분포는 왜 캐시 설계자에게 거의 *유일한 친구*인가?
- LRU가 시간 지역성을 *어떻게* 활용하며, 어디서 깨지는가?
- "캐시 히트율 80%" 같은 숫자가 왜 워크로드 분포 없이는 무의미한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 무한한 데이터, 유한한 빠른 저장소

```
현실:
  - DB에 10억 개의 row가 있다
  - Redis에 들어가는 키는 100만 개
  - CPU L1 캐시는 32KB, RAM은 32GB
  - 1MB짜리 V8 inline cache 슬롯 vs 매일 호출되는 함수 수만 개

질문: 무엇을 캐시에 넣을 것인가?

순진한 답: "다 넣어라" → 캐시가 원본보다 크면 의미 없음
현실의 답: "곧 다시 쓸 것만" → 그 "곧 다시 쓸 것"을 어떻게 아는가?

→ 미래를 모르므로, 과거를 본다
→ "최근에 쓴 것"을 "곧 또 쓸 것"의 근사로 삼는다
→ 이것이 시간 지역성(Temporal Locality)의 정의
```

### 통계적 근거: 접근 빈도는 균등하지 않다

```
이상적 균등 분포 (uniform):
  10억 row → 각 row 접근 확률 = 1/10억
  → 캐시 32GB로 어떤 row를 잡아도 hit 확률 ≈ 0
  → 캐시 무의미

현실의 분포 (Zipf, 80/20 법칙):
  상위 1% row가 전체 접근의 80%를 차지
  → 그 1%만 캐시에 잡으면 hit 80% 달성
  → 캐시가 작아도 효과적

핵심:
  캐시의 가치 = (워크로드의 편향) × (그 편향을 잡는 정책의 정확도)
  분포가 균등하면 캐시는 도구로서 존재 의미가 없다
```

---

## 😱 잘못된 이해

### Before: 시간 지역성은 캐시의 "장점"이다

```
❌ "캐시를 쓰면 빠르다. 왜냐하면 시간 지역성이 있으니까."

✅ 실제:
시간 지역성은 캐시의 *전제조건*이지 *결과*가 아니다.
시간 지역성이 없는 워크로드(예: 한 번씩만 읽는 순차 스캔)에
캐시를 끼우면 오히려 느려진다 (캐시 운용 비용 + cold miss).

따라서 "캐시를 쓸지"의 첫 질문은 항상:
  "이 워크로드에 시간 지역성이 *얼마나* 있는가?"
```

### Before: 핫 키는 Redis의 개념이다

```
❌ "핫 키는 Redis 특유의 문제다."

✅ 실제:
핫 키 = 시간 지역성이 *극단적으로* 쏠린 상태.
같은 현상이 모든 레이어에 다 있다:

  Redis     → 핫 키 (hot key)
  InnoDB    → 핫 페이지 (hot page)
  CPU       → 핫 캐시라인 (hot cache line) — false sharing 원인
  V8        → 핫 함수 (hot function) — JIT 컴파일 대상
  Linux     → 핫 페이지 (active list)
  CDN       → 핫 URL (top URLs)
  React     → 자주 리렌더되는 컴포넌트의 useMemo

이름만 다를 뿐 "한 항목에 접근이 비정상적으로 집중됨"이라는
같은 통계적 사건을 가리킨다.
```

### Before: LRU는 시간 지역성을 "정확히" 활용한다

```
❌ "LRU는 가장 최근에 안 쓴 것부터 빼므로 최적이다."

✅ 실제:
LRU는 "최근성(recency)"을 "빈도(frequency)"의 근사로 쓴다.
이 근사가 깨지는 워크로드가 많다:

  - 한 번 큰 스캔 → 모든 핫 데이터를 밀어냄 (scan pollution)
  - 주기적 접근 (loop) → 캐시 크기 < 루프 크기면 0% hit
  - "최근에 한 번 봤지만 다시는 안 볼" 항목이 캐시를 점유

→ LFU, ARC, 2Q, TinyLFU, LIRS 등 변형이 등장한 이유
→ LRU는 *대부분 워크로드에 그럭저럭 잘 맞는* 휴리스틱
```

---

## ✨ 올바른 이해와 패턴

### After: 시간 지역성은 분포의 성질이다

```
정의:
  시간 지역성 = "임의 시점 t에 접근된 항목 x가
                t + Δt에 다시 접근될 확률 P(x|t,Δt)이
                Δt에 대해 단조 감소하지 않거나, 균등 분포보다 크다"

직관:
  방금 본 페이지 = 다시 볼 확률 높음
  10분 전 본 페이지 = 약간 낮음
  1년 전 본 페이지 = 매우 낮음
  → 이 단조 감소 곡선이 가파를수록 시간 지역성이 강함

수학적 묘사:
  많은 실세계 분포가 Zipf: P(rank=k) ∝ 1/k^s  (s ≈ 1)
  → 상위 k% 항목이 전체 접근의 큰 비율을 차지
  → 핫 키, 핫 페이지, 핫 URL의 정체
```

### After: 같은 현상의 6가지 이름

```
계층            이름            크기 단위        측정 명령
─────────────────────────────────────────────────────────────────
CPU L1/L2/L3   핫 캐시라인     64 B             perf stat cache-misses
OS Page Cache  핫 페이지       4 KB             /proc/meminfo Active
InnoDB BP      핫 페이지       16 KB            INNODB_BUFFER_POOL_STATS
Redis          핫 키           가변             redis-cli --hotkeys
V8             핫 함수         함수 1개         --trace-opt
CDN            핫 URL          URL 1개          X-Cache hit ratio
React          자주 렌더 컴포넌트  훅 1개      React DevTools Profiler

→ 모두 "접근 빈도가 다른 항목보다 압도적으로 높음"
→ 모두 LRU/LFU/Clock 등의 정책이 *그것을 잡으려* 설계됨
```

### After: Zipf의 보편성이 캐시 설계의 본질

```
Zipf 분포가 관찰되는 곳:
  - 자연어 단어 빈도 (Zipf's law)
  - 웹페이지 접근 (1998 Glassman, 1999 Breslau)
  - DB 쿼리 (대부분 OLTP)
  - DNS 질의
  - CDN URL 접근
  - 키-값 저장소 접근 (Memcached, Redis)
  - GitHub repo star 분포
  - 영화 시청 횟수
  - 도시 인구

→ 사람이 만드는 모든 접근 패턴은 거의 Zipf
→ 캐시는 이 보편 분포를 활용하는 도구
→ "왜 캐시가 어디에나 효과적인가"의 통계적 답
```

---

## 🔬 레이어 가로지르기

### 6레이어에서 시간 지역성을 활용하는 메커니즘

```
계층    데이터 단위    "최근"의 의미              구현
─────────────────────────────────────────────────────────────────
CPU L1  64B 캐시라인   직전 N 사이클 내 접근       의사-LRU (트리)
OS PC   4KB 페이지     active/inactive list 진입   Linux LRU 2-list + Clock
InnoDB  16KB 페이지    young/old sublist          LRU 변형 + mid-point insertion
Redis   key/value     LRU clock 또는 LFU counter  샘플링 LRU (기본 5개)
V8 IC   함수+호출지점  hidden class 매핑 유효성    inline cache slot (1~4)
CDN     URL 응답      TTL + LRU                  edge LRU + 출처 hit
React   useMemo 값    deps 동일 여부             단 1개 슬롯
```

### 같은 현상: "방금 본 것은 또 본다"

```
CPU 예:
  for (int i = 0; i < N; i++) sum += a[i];
  → 변수 sum이 매 사이클 같은 캐시라인에 접근
  → L1 데이터 캐시에 영구 거주 (시간 지역성 극단)

InnoDB 예:
  SELECT * FROM users WHERE id = 12345;  -- 첫 호출
  -- 16KB 페이지 로드 (디스크 미스)
  SELECT * FROM users WHERE id = 12345;  -- 두 번째
  -- 페이지가 Buffer Pool에 있음 (hit)
  → 같은 페이지 접근의 시간 간격이 작을수록 hit 확률 ↑

Redis 예:
  redis> GET session:user:42
  redis> GET session:user:42   -- 1초 뒤 다시
  → "최근 접근됨" 표시 갱신 → LRU 정책에서 축출 후보에서 제외

V8 예:
  function add(x) { return x.a + x.b; }
  add({a:1, b:2});  -- 첫 호출: hidden class 학습
  add({a:3, b:4});  -- 같은 hidden class → mono IC hit
  → 같은 형태 객체를 연속 받음 = 시간 지역성

CDN 예:
  GET /article/2024-elections.html  -- 선거 다음 날: 폭증
  → 같은 URL이 단기간 폭증 (정확한 Zipf head)
  → CDN edge에 장기 캐싱

React 예:
  const result = useMemo(() => compute(a, b), [a, b]);
  → 같은 deps로 컴포넌트 재렌더 → 캐시된 값 재사용
```

### 핫 키 / 핫 페이지 / 핫 라인의 정량 비교

```
일반 OLTP 워크로드에서 측정 (실측 예시):

CPU L1 cache miss rate :  ~2~5%
  → 95~98%가 핫 라인에 접근, hot working set이 32KB에 맞음

OS page cache hit ratio:  ~80~95% (DB 데이터 페이지)
  → /proc/vmstat의 nr_active_file / (nr_active + nr_inactive)

InnoDB buffer pool hit ratio: ~99%
  → SHOW ENGINE INNODB STATUS:
       Buffer pool hit rate 1000 / 1000

Redis hit rate         :  ~95~99%
  → INFO stats: keyspace_hits / (keyspace_hits + keyspace_misses)

CDN cache hit ratio    :  ~80~95% (잘 설정된 경우)
  → CloudFront, Fastly 대시보드의 hit ratio

V8 IC mono ratio       :  ~95% (V8 자체 통계, dynamic-typed JS)
  → --trace-ic 출력에서 [LoadIC] 분기별 통계
```

---

## 💻 실험으로 확인하기

### 실험 1: Zipf 분포 시뮬레이션 + LRU 히트율

```python
import random
import numpy as np
from collections import OrderedDict

class LRU:
    def __init__(self, capacity):
        self.cap = capacity
        self.cache = OrderedDict()
        self.hits = 0
        self.misses = 0

    def get(self, key):
        if key in self.cache:
            self.cache.move_to_end(key)
            self.hits += 1
            return True
        self.misses += 1
        if len(self.cache) >= self.cap:
            self.cache.popitem(last=False)
        self.cache[key] = True
        return False

def zipf_workload(n_items=10000, n_requests=100000, s=1.0):
    # Zipf 분포: rank k의 확률 ∝ 1/k^s
    ranks = np.arange(1, n_items + 1)
    weights = 1.0 / np.power(ranks, s)
    weights /= weights.sum()
    return np.random.choice(n_items, size=n_requests, p=weights)

# 실험: 캐시 크기를 바꿔가며 히트율 측정
for cap in [10, 100, 500, 1000, 5000]:
    cache = LRU(cap)
    for key in zipf_workload(s=1.0):
        cache.get(key)
    hit_rate = cache.hits / (cache.hits + cache.misses) * 100
    print(f"cap={cap:5d}  hit={hit_rate:5.1f}%")

# 출력 예:
# cap=   10  hit= 27.3%
# cap=  100  hit= 56.8%
# cap=  500  hit= 75.4%
# cap= 1000  hit= 82.1%
# cap= 5000  hit= 94.6%
#
# → 캐시 5%(500/10000)로 75% 히트, 10%로 82%
# → Zipf 분포의 위력 — 작은 캐시도 강력
```

### 실험 2: 균등 분포에서 LRU 실패

```python
# 같은 LRU에 균등 분포 워크로드
def uniform_workload(n_items=10000, n_requests=100000):
    return np.random.randint(0, n_items, size=n_requests)

for cap in [10, 100, 1000, 5000]:
    cache = LRU(cap)
    for key in uniform_workload():
        cache.get(key)
    hit_rate = cache.hits / (cache.hits + cache.misses) * 100
    print(f"uniform cap={cap:5d}  hit={hit_rate:5.1f}%")

# 출력 예:
# uniform cap=   10  hit=  0.1%
# uniform cap=  100  hit=  1.0%
# uniform cap= 1000  hit= 10.0%
# uniform cap= 5000  hit= 50.0%
#
# → 히트율 = 캐시 크기 / 전체 크기
# → 시간 지역성 없으면 캐시는 그냥 "무작위 표본"
```

### 실험 3: Redis 핫 키 탐지

```bash
# redis-cli로 hot key 추적
$ redis-cli --hotkeys

# Sampling Redis to find hot keys ...
# [00.00%] Hot key 'session:user:42' found so far with counter 1024
# [12.50%] Hot key 'product:1' found so far with counter 8941
# [25.00%] Hot key 'category:electronics' found so far with counter 2031
# ...

# Summary:
# -------------------
# Sampled 100000 keys in the keyspace!
# hot key found with counter: 8941   keyname: product:1
# hot key found with counter: 7204   keyname: product:2
# hot key found with counter: 5103   keyname: product:5

# 또는 LFU 정책 사용 시 OBJECT FREQ로 직접
$ redis-cli SET maxmemory-policy allkeys-lfu
$ redis-cli OBJECT FREQ product:1
(integer) 254     # LFU 카운터값
```

### 실험 4: InnoDB 핫 페이지

```sql
-- young/old sublist 통계로 핫 페이지 비율 확인
SELECT
  POOL_ID,
  COUNT(*) AS total_pages,
  SUM(CASE WHEN IS_YOUNG = 'YES' THEN 1 ELSE 0 END) AS young_pages,
  SUM(CASE WHEN IS_YOUNG = 'NO' THEN 1 ELSE 0 END) AS old_pages
FROM information_schema.INNODB_BUFFER_PAGE
GROUP BY POOL_ID;

-- 결과 예:
-- POOL_ID | total_pages | young_pages | old_pages
-- 0       | 8192        | 6552        | 1640
--   → 80%가 young (자주 접근), 20%가 old (대기 영역)
--   → 핫 페이지가 명확하게 분리됨

-- BP 히트율 확인
SHOW ENGINE INNODB STATUS\G
-- ...
-- BUFFER POOL AND MEMORY
-- ----------------------
-- Buffer pool hit rate 1000 / 1000, young-making rate 12 / 1000 not 985 / 1000
-- → 1000/1000 = 100% 단기 히트율
-- → young-making rate: old → young 이동률 (= 자주 재접근)
```

### 실험 5: V8 핫 함수

```bash
$ cat hot.js
function multiply(a, b) { return a * b; }
for (let i = 0; i < 1_000_000; i++) multiply(i, i + 1);

$ node --trace-opt hot.js | head
# [marking 0x... <JSFunction multiply (sfi = 0x...)> for optimized recompilation]
# [compiling method 0x... <JSFunction multiply> using TurboFan]
# [optimizing 0x... <JSFunction multiply>]
#
# → multiply가 "핫 함수"로 인식되어 TurboFan으로 JIT 컴파일
# → 호출 빈도 임계치(보통 ~10000회)를 넘으면 hot
# → V8의 시간 지역성 활용
```

---

## 📊 측정

### Zipf 파라미터별 LRU 히트율 (캐시 = 데이터의 5%)

```
Zipf s    분포 강도         히트율    설명
─────────────────────────────────────────────────────────────
s = 0     완전 균등         5%       캐시 크기와 동일 (= 우연)
s = 0.5   약한 편향         28%      "긴 꼬리" 워크로드
s = 0.8   중간 편향         52%      일반 웹
s = 1.0   고전 Zipf         75%      자연어, 일반 OLTP
s = 1.2   강한 편향         88%      "핫 키" 명확
s = 1.5   매우 강           96%      극단적 쏠림 (소셜 미디어 셀럽 포스트)
```

### 실제 시스템의 보고된 hit ratio

```
시스템                       hit ratio   비고
─────────────────────────────────────────────────────────────
CPU L1 데이터 (OLTP)         95~98%     hot working set이 작음
CPU L2                       80~90%     L1 miss의 80%를 흡수
CPU L3                       60~80%     LLC, 마지막 방어선
Linux page cache (DB)        80~95%     warm 상태 기준
InnoDB Buffer Pool           99%+       프로덕션 OLTP 표준
Redis (잘 설계된 키 공간)    95~99%     Zipf 워크로드 가정
Memcached (Facebook 2013)    98.2%      Facebook 사례
CDN (Cloudflare 전체)        90%+       정적 콘텐츠
CDN (jQuery 같은 popular URL) 99%+      극단적 hot URL
V8 monomorphic IC ratio      ~95%       잘 짜인 코드
React useMemo deps 안정 비율 ~80%        도메인 의존
```

### 캐시 크기 vs 히트율의 보편적 곡선

```
hit ratio
   ^
100|                          ┌────────  ← Zipf 워크로드
   |                       ┌──┘
 80|                   ┌───┘
   |               ┌───┘
 60|           ┌───┘
   |       ┌───┘
 40|   ┌───┘
   |┌──┘
 20│┘
   |                          ─────────  ← 균등 분포
   |        ─────────────
   └─────────────────────────────────────────> cache size
   0     1%   5%   10%   25%   50%   100%

→ Zipf: 초기 가파른 상승, 곧 평탄화
→ 균등: 선형 (그래서 캐시 무가치)
```

---

## 🤔 트레이드오프

```
시간 지역성에 의존하는 캐시의 한계:

✅ Zipf 워크로드에서는 작은 캐시로도 큰 효과
✅ 구현이 단순 (LRU 한 줄: list.move_to_front)
✅ 워크로드 변화에 자연스럽게 적응 (새 hot key가 자동 등장)
✅ 측정과 디버깅이 쉬움 (hit/miss 카운터)

❌ 균등/한 번씩 워크로드 (scan)에서는 무용지물 — 오히려 손해
❌ "최근성"이 "빈도"의 근사일 뿐 — 진짜 핫과 우연 접근을 못 구분
❌ Scan pollution: 한 번의 대규모 스캔이 모든 핫 데이터 축출
❌ Loop pattern: 캐시보다 큰 루프는 0% hit (LRU 최악)
❌ 핫 키 1개에 트래픽 집중 시 핫스팟 발생 (Redis 단일 노드 한계)

이래서 등장한 변형들:
  LFU         : 빈도 직접 측정 (오래된 데이터에 손해)
  LRU-K       : 마지막 K번째 접근까지 보기
  ARC         : recency + frequency 자동 균형
  2Q          : A1(in/out) + Am — 단발성 vs 지속성 분리
  TinyLFU     : Bloom 필터로 빈도 추정 후 admission
  MySQL young/old : 첫 접근은 old, 일정 시간 후 또 접근 시 young으로
                    → scan pollution 방지 (mid-point insertion)
  CPU 의사-LRU : 트리 구조로 LRU 근사 (하드웨어 비용↓)
```

---

## 📌 핵심 정리

```
시간 지역성 = 분포의 성질
  "최근 접근한 항목이 다시 접근될 확률 > 무작위 확률"
  Zipf 분포(P ∝ 1/k^s)가 이를 정량화
  사람이 만드는 거의 모든 접근 패턴이 Zipf

같은 현상, 6가지 이름
  CPU 핫 라인 / OS 핫 페이지 / InnoDB 핫 페이지
  Redis 핫 키 / V8 핫 함수 / CDN 핫 URL
  → 모두 "접근이 비균등하게 일부 항목에 쏠림"

LRU는 시간 지역성을 활용하는 가장 단순한 휴리스틱
  최근성 = 빈도의 근사
  이 근사가 깨지는 워크로드(scan, loop)에서는 변형 필요
  → MySQL young/old, ARC, 2Q, TinyLFU 등

캐시 설계의 첫 질문
  "이 워크로드에 시간 지역성이 얼마나 있는가?"
  Zipf s 파라미터 추정 → 예상 hit ratio 계산
  s ≥ 1.0이면 캐시는 거의 항상 효과적

4문제 격자에서 시간 지역성의 위치
  ① 지역성  : ← 여기, 다음 문서들과 함께 "무엇을 캐싱할지"
  ② 축출    : 시간 지역성 가정 위에 LRU/LFU/Clock이 동작
  ③ 쓰기    : 쓰기 패턴도 시간 지역성을 따름 (자주 쓰는 페이지)
  ④ 무효화 : 핫 키 무효화는 stampede 위험 직결

다음 챕터 예고
  02 → 공간 지역성 (옆 것도 같이 — prefetch)
  03 → 분기 지역성 (같은 길로 갈 가능성 — V8 IC, CPU BTB)
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 e-commerce 사이트에서 Redis 캐시 hit rate가 갑자기 95%에서 60%로 떨어졌다. 데이터 크기, 캐시 크기, 트래픽량 모두 변하지 않았다. 어떤 시간 지역성 관련 원인이 가능한가? 3가지 시나리오를 들고, 각각을 진단할 명령을 제시하라.

**Q2.** "시간 지역성이 강한 워크로드"와 "공간 지역성이 강한 워크로드"는 같은가 다른가? 한 가지가 있고 다른 한 가지는 없는 워크로드 예를 각각 만들어라.

**Q3.** Zipf 분포가 *깨지는* 워크로드의 대표적 케이스는 무엇이며, 이때 일반 LRU보다 어떤 정책이 더 적합한가? 구체적인 시스템과 정책 이름까지 답하라.

> 💡 **해설**
>
> **Q1.** 데이터/캐시/트래픽 양이 같아도 *분포가 변하면* hit rate가 변한다. (1) 워크로드 분포 변화: 새로운 기능 출시(예: 검색 도입)로 접근 키가 평탄화 → Zipf s 파라미터 하락. 진단: `redis-cli --hotkeys` 출력에서 상위 키 카운터의 분산 비교 (이전 vs 현재). 상위 키의 비중이 낮아졌다면 분포가 평탄해진 것. (2) 대규모 스캔 작업 도입: 야간 배치, 데이터 마이그레이션 등이 핫 키를 축출. 진단: `redis-cli INFO stats` 의 `evicted_keys` 급증 + 시간대 상관. (3) 키 네임스페이스 폭증: 같은 정보를 더 잘게 쪼개는 키 설계 변경(예: `user:123:profile` → `user:123:name`, `user:123:email`)으로 unique key 수 폭증 → 캐시 메모리 한도에서 쫓겨남. 진단: `redis-cli DBSIZE` 추이 + `INFO keyspace`의 expires 비율. 핵심은 "캐시는 분포의 성질에 의존하지, 데이터 크기에만 의존하지 않는다".
>
> **Q2.** 같지 않다. 시간 지역성 = "같은 항목을 또 본다", 공간 지역성 = "옆 항목도 본다". 시간 강함 + 공간 약함: 해시 테이블 lookup이 hot key 1개에 몰림. `GET product:1`을 1초에 1만 번 호출 → 같은 64B 캐시라인 반복 접근(시간 강), 다른 키는 안 봄(공간 약). 공간 강함 + 시간 약함: 1GB 로그 파일을 한 번 처음부터 끝까지 grep. 인접 페이지를 순차로 읽음(공간 강), 같은 페이지를 두 번 안 읽음(시간 약 = scan). 후자가 캐시에 가장 나쁜 워크로드 — readahead/prefetch는 효과적이지만 일반 LRU는 무용지물. 이래서 MySQL의 mid-point insertion 같은 scan-resistance가 필요해진다(다음 문서들에서 자세히).
>
> **Q3.** Zipf가 깨지는 대표 케이스: (1) **분석/스트리밍 워크로드** — 한 번씩 모두 읽음(scan). 정책: scan-resistance LRU (MySQL InnoDB의 young/old sublist), 혹은 캐시 우회(O_DIRECT). (2) **루핑 워크로드** — N개 항목을 주기적으로 도는데 캐시 < N이면 LRU 0% hit. 정책: LFU 또는 LIRS (Low Inter-reference Recency Set) — 재방문 간격을 측정해 핫 항목 식별. (3) **신규/시간 의존성** — 트위터 타임라인 같은 "최신 글 폭증". 정책: 명시적 TTL + write-through + 비동기 backfill. (4) **광고/추천 폭주** — 단시간 단일 키 폭증 후 사라짐. 정책: TinyLFU의 admission control (W-TinyLFU는 Caffeine 캐시가 사용; YouTube/Netflix 추천에서도 변형 사용). 결론: LRU는 일반 OLTP·웹의 디폴트일 뿐, 워크로드 분포가 다르면 정책도 달라야 한다.

---

<div align="center">

**[다음: 공간 지역성 ➡️](./02-spatial-locality.md)**

</div>
