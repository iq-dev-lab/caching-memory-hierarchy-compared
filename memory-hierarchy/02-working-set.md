# 워킹 셋 — 캐시에 *맞으면* 빠름, 넘으면 *절벽*

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "워킹 셋(working set)"의 정확한 정의는 무엇이며 왜 캐시 설계의 1차 입력인가?
- 워킹 셋이 캐시 사이즈를 넘는 순간 왜 *점진적 감소*가 아닌 *절벽(cliff)*이 나타나는가?
- L1 32KB, L3 32MB, Buffer Pool 128MB, CDN edge 100GB — 다 다른 크기의 *같은 절벽*이 있다는 말의 의미는?
- 워킹 셋이 *워크로드 시간에 따라 변한다*는 사실이 캐시 정책에 무엇을 요구하는가?
- 캐시 히트율 99% → 98%로 *1% 떨어졌을 때* 평균 지연이 왜 2배 가까이 뛸 수 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 같은 코드가 데이터 크기에 따라 성능이 *불연속적으로* 변한다

```
L1 32KB CPU에서 같은 배열 합산 코드:

  배열 8 KB    → 1.1 ns/access  (L1 히트)
  배열 16 KB   → 1.2 ns/access  (L1 히트)
  배열 24 KB   → 1.3 ns/access  (L1 히트)
  배열 32 KB   → 1.5 ns/access  (경계)
  배열 33 KB   → 3.8 ns/access  ← 2.5배 폭증 (L2로 떨어짐)
  배열 40 KB   → 3.9 ns/access
  배열 256 KB  → 4.0 ns/access  (L2 히트)
  배열 257 KB  → 12.5 ns/access ← 3배 폭증 (L3로)
  배열 8 MB    → 13.0 ns/access
  배열 8.1 MB  → 85 ns/access   ← 6배 폭증 (DRAM)

→ 1KB 차이가 자릿수를 바꾼다.
→ "조금씩 느려짐"이 아닌 "절벽".
```

```python
# 같은 패턴이 DB Buffer Pool에서도
# innodb_buffer_pool_size = 128MB일 때

# Table A (100MB)
SELECT * FROM tableA WHERE id = 42;
# → buffer pool에 100% fit → ~50µs

# Table B (130MB)
SELECT * FROM tableB WHERE id = 42;
# → buffer pool에 fit 안 됨 → SSD 페이지 읽기 발생 → ~200µs

# 30MB 차이가 평균 지연 4배 차이를 만듦
```

```
워킹 셋이라는 단어:
  Peter Denning (1968) 정의:
  "프로그램이 시간 t에서 직전 τ 구간 동안 참조한 페이지의 집합"
  W(t, τ) = { pages referenced in [t-τ, t] }

  →  τ 윈도우 안에서 *실제로 자주 만지는* 데이터의 집합
  →  이 집합 크기가 캐시보다 작으면 → 거의 히트
  →  넘으면 → 매번 미스가 *증식*

  핵심:
  "데이터 전체 크기"가 아니라 "한 시간 윈도우에서 만지는 부분 크기".
```

---

## 😱 잘못된 이해

### Before: 데이터가 1GB면 1GB 캐시가 필요하다

```
❌ 잘못된 이해
"우리 DB가 1TB니까 1TB 메모리가 필요하지 않으면 캐시는 무의미하다"

✅ 실제
1TB 데이터 중 *직전 1시간 동안 만지는 데이터*는 보통 1~10GB.
이게 워킹 셋. 캐시는 이 워킹 셋에 맞으면 된다.
→ 16GB Buffer Pool이 1TB DB의 95% 히트율을 내는 게 정상.
→ "데이터 크기 ≠ 워킹 셋 크기"가 캐시 성립의 핵심.
```

### Before: 히트율이 점진적으로 떨어진다

```
❌ 잘못된 이해
"캐시 크기를 줄이면 히트율이 비례해서 천천히 떨어진다"

✅ 실제
워킹 셋 경계를 넘는 순간 히트율이 *절벽처럼* 떨어진다.
캐시 80% → 70% 줄이면 히트율 99% → 98%일 수도 있고,
워킹 셋 경계라면 99% → 30%로 폭락할 수도 있다.

→ 캐시 사이즈 조정은 "선형 조정"이 아니라
   "절벽 위에 서 있는가 아래인가"의 문제.
```

### Before: 워킹 셋은 고정 크기다

```
❌ 잘못된 이해
"우리 워킹 셋은 5GB로 정해져 있다"

✅ 실제
워킹 셋은 *시간에 따라 변한다*.
  - 평일 vs 주말
  - 정기 배치 (매일 0시 분석 작업이 워킹 셋을 폭증시킴)
  - 마케팅 캠페인 시작 직후 (이벤트 페이지 워킹 셋 추가)
  - 캐시 워밍업 직후 vs 안정 상태

→ 캐시는 *피크 워킹 셋*과 *평균 워킹 셋* 사이에서 결정.
→ 동적 워킹 셋이 ARC, TinyLFU 같은 적응형 알고리즘이 등장한 이유.
```

---

## ✨ 올바른 이해와 패턴

### After: 워킹 셋과 캐시 사이즈의 관계 — Cliff 그래프

```
히트율
 100% ─┤■■■■■■■■■■■■■■■■■■■■■■■■■■─────────
       │                          \
       │                           \  ← 절벽
   80% ─┤                            \
       │                             \
   60% ─┤                              \
       │                               \
   40% ─┤                                ──────
       │                                  cold misses 영역
   20% ─┤
       │
    0% ─┼──────────────────────────────────────
       0%      50%      100%      150%
              캐시 사이즈 / 워킹 셋 크기

→ 캐시 ≥ 워킹 셋: 거의 100% 히트 (모든 핫 데이터가 fit)
→ 캐시 < 워킹 셋: 매 액세스마다 축출 발생 → 미스 증식
→ 경계 통과가 *연속*이 아니라 *불연속*인 이유는
  같은 데이터가 다시 요청되기 *전에* 축출되기 때문 (Belady의 분석)
```

### After: AMAT 공식이 절벽을 설명한다

```
AMAT = hit_latency + miss_rate × miss_penalty

L1 1ns + 1% × 100ns = 2 ns
L1 1ns + 5% × 100ns = 6 ns
L1 1ns + 30% × 100ns = 31 ns   ← 히트율 70%에서 평균 31ns,
                                  L1을 안 쓴 것과 거의 같음

miss_penalty가 hit_latency보다 100배 크면,
miss_rate가 1% 변할 때마다 AMAT이 hit_latency만큼 변한다.

→ "히트율 99% vs 98%"가 평균 지연 1.5배 차이
→ "히트율 95% vs 85%"는 평균 지연 거의 2배 차이
→ 히트율의 마지막 몇 %가 *전부*다.
```

### After: 워킹 셋의 시간적 변동성

```
W(t, τ) — 시간 t와 윈도우 τ의 함수

  τ = 1초 윈도우  → 보통 작음 (현재 사용자 페이지)
  τ = 1분 윈도우  → 약간 큼  (최근 활동 페이지)
  τ = 1시간 윈도우 → 더 큼  (오늘 인기 페이지)
  τ = 1일 윈도우  → 크게 늘어남 (정기 배치 포함)

캐시 결정:
  L1 32KB (τ ≈ 수 µs 정도의 명령어 시간)
  L3 32MB (τ ≈ 수 ms — 한 함수 실행)
  Buffer Pool 128MB (τ ≈ 분~시간 — 진행 중인 트랜잭션들)
  Redis 100GB (τ ≈ 일 — 활성 사용자 데이터)
  CDN edge 1TB (τ ≈ 주 — 사이트 인기 페이지)

→ 위로 갈수록 *짧은 윈도우의 작은 워킹 셋*에 fit
→ 아래로 갈수록 *긴 윈도우의 큰 워킹 셋*에 fit
→ "메모리 계층 = 워킹 셋 윈도우의 계층"
```

---

## 🔬 레이어 가로지르기 — 같은 절벽, 다른 사이즈

### 모든 레이어에 있는 워킹-셋 cliff

```
| 레이어         | 캐시 사이즈 | 비유적 워킹 셋          | 절벽 넘으면        |
|---------------|------------|------------------------|--------------------|
| CPU L1        | 32 KB      | 활성 함수의 핫 변수들    | L2로 (4배 느려짐)  |
| CPU L2        | 256 KB     | 한 함수의 전체 데이터    | L3로 (3배)         |
| CPU L3        | 8-32 MB    | 한 스레드의 활성 데이터  | DRAM (6배)         |
| TLB           | ~수백 엔트리 | 활성 4KB 페이지들       | TLB miss (수십 사이클) |
| OS Page Cache | RAM 대부분  | 활성 파일들              | SSD 읽기 (1000배)  |
| Buffer Pool   | 128MB~64GB  | 핫 테이블/인덱스 페이지  | 디스크 IO (1000배) |
| Redis         | GB~TB       | 활성 사용자 데이터       | DB 쿼리 (10배)     |
| CDN edge      | TB          | 인기 콘텐츠               | Origin (10배)      |
| Browser cache | MB~GB       | 자주 방문 사이트 자산    | 네트워크 (1000배)  |
| useMemo       | 의존성 1슬롯 | 직전 입력 1개            | 재계산 (가변)      |
```

### 같은 워크로드, 6레이어의 절벽 — 정렬

```
가상의 한 시간 동안의 워크로드:
  100GB 데이터 안에서 사용자 1만 명이 활성
  각 사용자 평균 100KB의 자기 데이터를 자주 만짐
  → 시간당 워킹 셋 ≈ 1 GB

이걸 각 레이어가 어떻게 받느냐:

  CPU L3 (32MB)
    워킹 셋 1GB >> 32MB → 절벽 *아래*
    → 캐시 매번 미스. CPU 캐시는 *함수 단위 작은 워킹 셋*에 적응
    → 따라서 코드 안의 hot path를 L3 fit하게 짜는 게 중요

  Buffer Pool (16GB)
    워킹 셋 1GB << 16GB → 절벽 *위*
    → 99%+ 히트 가능. DB가 제일 행복한 영역.

  Redis (4GB)
    워킹 셋 1GB < 4GB → 절벽 *위* (하지만 마진 작음)
    → 일시적 트래픽 폭증 시 절벽 *바로 옆*에 위태

  CDN edge (500GB / PoP)
    워킹 셋 1GB << 500GB → 절벽 한참 위
    → 코스트가 워킹 셋이 아니라 *콘텐츠 freshness*가 됨
```

### 같은 *데이터*가 레이어마다 *다른 워킹 셋*을 가진다

```
한 사용자가 프로필 페이지를 새로고침:

  L1: 렌더 함수의 변수 100 바이트
  L2: HTML 빌더의 1KB
  L3: React VDOM 100KB
  Page Cache: index.html 50KB
  Buffer Pool: user_profile 페이지 16KB
  Redis: user:42 hash 500 B
  CDN: HTML + JS bundle 1MB

→ 같은 액션도 레이어마다 *각자의 워킹 셋 단위*가 있다.
→ 한 레이어의 히트는 다른 레이어의 워킹 셋을 *건들지 않을 수도* 있다.
→ "전체 히트율 = 각 층 히트율의 곱"이 아니라 *복잡한 관계*.
```

---

## 💻 실험으로 확인하기

### 실험 1: CPU 캐시 절벽 직접 그리기

```c
// cliff.c — 배열 크기를 점진적으로 키우며 access time 측정
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define ITERS 50000000

double measure(int *a, long n) {
    struct timespec t0, t1;
    long sum = 0;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    long mask = n - 1;
    for (long i = 0; i < ITERS; i++) {
        sum += a[i & mask];
    }
    clock_gettime(CLOCK_MONOTONIC, &t1);
    return ((t1.tv_sec - t0.tv_sec)*1e9 + (t1.tv_nsec - t0.tv_nsec)) / (double)ITERS;
}

int main() {
    printf("size_KB,ns_per_access\n");
    for (int log2n = 10; log2n <= 26; log2n++) {
        long n = 1L << log2n;
        int *a = calloc(n, sizeof(int));
        for (long i = 0; i < n; i++) a[i] = i;
        double ns = measure(a, n);
        printf("%ld,%.2f\n", n*4/1024, ns);
        free(a);
    }
}
```

```bash
$ gcc -O2 cliff.c -o cliff && ./cliff > cliff.csv
$ python -c "
import csv
import matplotlib.pyplot as plt
rows = list(csv.DictReader(open('cliff.csv')))
xs = [int(r['size_KB']) for r in rows]
ys = [float(r['ns_per_access']) for r in rows]
plt.semilogx(xs, ys, 'o-')
plt.xlabel('Array size (KB)')
plt.ylabel('ns/access')
plt.title('Working set cliff')
plt.grid(True)
plt.savefig('cliff.png')
"
```

```
출력 예 (csv):
   4,1.10
   8,1.12
  16,1.15
  32,1.18    ← L1 경계
  64,3.80    ← cliff #1
 128,3.85
 256,3.90    ← L2 경계
 512,12.20   ← cliff #2
1024,12.50
4096,12.80
8192,13.10   ← L3 경계
16384,85.40  ← cliff #3 (DRAM)
32768,92.10
```

### 실험 2: MySQL Buffer Pool 절벽

```sql
-- innodb_buffer_pool_size = 128MB로 설정
SET GLOBAL innodb_buffer_pool_size = 134217728;

-- 테스트 테이블 생성 (100MB)
CREATE TABLE small_t (id INT PRIMARY KEY, data CHAR(255));
INSERT INTO small_t SELECT i, REPEAT('x', 255) FROM seq_1_to_400000;

-- 테스트 테이블 (200MB) — buffer pool을 넘김
CREATE TABLE big_t (id INT PRIMARY KEY, data CHAR(255));
INSERT INTO big_t SELECT i, REPEAT('x', 255) FROM seq_1_to_800000;

-- 측정
-- 1) small_t — fit
FLUSH TABLES;
RESET QUERY CACHE;
SELECT BENCHMARK(10000, (SELECT data FROM small_t WHERE id = RAND() * 400000));
-- → ~50ms (10000 쿼리, 평균 5µs/쿼리 = BP 히트)

-- 2) big_t — not fit
FLUSH TABLES;
SELECT BENCHMARK(10000, (SELECT data FROM big_t WHERE id = RAND() * 800000));
-- → ~2000ms (10000 쿼리, 평균 200µs/쿼리 = BP miss → SSD)

SHOW ENGINE INNODB STATUS\G
-- BUFFER POOL AND MEMORY
-- Buffer pool hit rate 1000 / 1000, young-making rate ...   ← small_t
-- Buffer pool hit rate 250 / 1000, young-making rate ...    ← big_t
```

### 실험 3: Redis 워킹 셋 측정

```bash
# Redis가 어디까지 RAM에 들어가는지 보기
redis-cli INFO memory
# used_memory:3892456888    ← 3.6 GB
# maxmemory:4294967296      ← 4 GB
# maxmemory_policy:allkeys-lru
# mem_fragmentation_ratio:1.05

redis-cli INFO stats
# keyspace_hits:8234123
# keyspace_misses:42213     ← 0.5% miss
# evicted_keys:0            ← 워킹 셋이 fit

# 데이터를 더 넣어 워킹 셋을 5GB로 만들면:
redis-cli INFO stats
# keyspace_hits:8234123
# keyspace_misses:1842213   ← 18% miss로 폭증
# evicted_keys:1234500      ← 축출이 시작됨

# Memory tracking로 hot key 보기
redis-cli --hotkeys
# - 1 active key with high tracker count: key:user:42  (count: 8421)
# - ...
```

### 실험 4: CDN의 워킹 셋 가시화

```bash
# Cloudflare/Fastly 같은 CDN의 분석 페이지에서:
#   - Cache HIT ratio
#   - Top URLs by hit count
#   - 90th percentile origin offload

# 예시: 한 사이트의 30일 통계
# Total requests: 1.2 B
# Cache hits: 1.15 B   (95.8%)
# Top 100 URLs covered 78% of all hits
# Top 1000 URLs covered 96% of all hits
# 
# → 워킹 셋이 *Zipf*에 가까운 분포
# → 1000개 URL이 edge에 fit하면 96% hit
# → 10만 개 URL이면 99%
```

---

## 📊 측정

### 워킹 셋 vs 캐시 사이즈 — 절벽 정량화

```
사례: Redis 캐시 4GB, 워킹 셋 변동

워킹 셋(GB) | hit rate | avg latency  | p99 latency
─────────────────────────────────────────────────────
   1.0     | 99.8%   |    520 µs    |   2 ms
   2.0     | 99.5%   |    540 µs    |   3 ms
   3.0     | 99.0%   |    560 µs    |   4 ms
   3.5     | 98.0%   |    600 µs    |   8 ms
   3.9     | 95.0%   |    750 µs    |  15 ms
   4.0     | 80.0%   |  2,100 µs    |  50 ms    ← 절벽
   4.5     | 40.0%   |  6,500 µs    | 120 ms
   5.0     | 25.0%   |  8,500 µs    | 150 ms    ← origin DB 한계 도달
   6.0     | 18.0%   | 10,000 µs    | 200 ms    ← 시스템 전체 다운 위험

→ 4.0 GB에서 3.9 GB로 100MB 차이가 히트율 80% → 95% 차이
→ 4.0 GB → 4.5 GB로 500MB 더한 게 80% → 40% 차이
→ 절벽 위에선 변화 둔감, 절벽 직후엔 *극도로* 민감
```

### 같은 워킹 셋을 여러 레이어가 받는 비용

```
워킹 셋 1GB를 5레이어가 흡수할 때 비용:

L3 cache 32MB
  → 워킹 셋 30배 → 실질 캐시 무효
  → DRAM 액세스 빈도 ↑↑↑
  
DRAM 64GB
  → 워킹 셋 64배 마진 → 거의 100% 히트
  → 비용: 메모리 모듈 가격 ($300/64GB)
  
SSD 1TB
  → 위와 무관 (DRAM 전부 흡수)
  → 비용: $100
  
Redis 16GB (분리 인스턴스)
  → 워킹 셋 16배 마진 → 99%+ 히트
  → 비용: 메모리 + 운영 (월 $50)
  
CDN edge 1TB
  → 콘텐츠 차원이 다름 (정적 자산)
  → 비용: 트래픽당 과금 ($0.08/GB)

→ 각 레이어가 *자기 워킹 셋*에 fit하는 게 효율의 핵심.
→ "전체 시스템 평균 지연" = 각 레이어의 *절벽 위치* 함수.
```

### 워킹 셋의 *시간 변동* 측정

```
24시간 동안 한 웹서비스 워킹 셋:

00:00 ─────────  500 MB  (조용한 새벽)
03:00 ─────────  2 GB    (배치 작업 시작)
06:00 ─────────  3 GB    (분석 작업 추가)
09:00 ─────────  5 GB    (출근 트래픽)
12:00 ─────────  8 GB    (점심 피크)
15:00 ─────────  7 GB
18:00 ─────────  10 GB   (저녁 피크)
21:00 ─────────  8 GB    (콘텐츠 소비)
24:00 ─────────  4 GB

→ 워킹 셋이 20배 변동
→ Redis를 12GB로 잡으면 새벽에는 24× 마진, 저녁에는 1.2× 마진
→ 저녁 피크 직전에 캠페인 시작하면 → 절벽으로 떨어짐
→ ARC/TinyLFU 같은 *적응형* 알고리즘이 등장한 이유
```

---

## 🤔 트레이드오프

```
캐시 사이즈를 워킹 셋보다 크게 잡기:
  ✅ 거의 100% 히트, 절벽 회피
  ✅ 피크에도 안정적
  ❌ 메모리/비용 낭비
  ❌ 데이터가 *너무 많이* 남아 무효화 비용 증가
  ❌ 워밍업 시간이 길어짐

캐시 사이즈를 워킹 셋과 같게 잡기:
  ✅ 비용 효율적
  ❌ 절벽 *바로 옆*에 서 있음
  ❌ 일시적 트래픽 증가/배치 작업이 즉시 사고로 이어짐
  ❌ 운영자가 항상 긴장

캐시 사이즈를 워킹 셋보다 작게 잡기:
  ✅ 비용 매우 적음
  ❌ 히트율이 *매우 민감*하게 변함
  ❌ 절벽 아래에 머무름 (실질적으로 캐시 무용지물)
  → Buffer Pool 8MB의 1TB DB 같은 상황

실전 휴리스틱:
  - L1/L2/L3 = HW 결정 (코드를 거기에 맞춤)
  - Buffer Pool = 워킹 셋의 1.5~2배 (피크 흡수 마진)
  - Redis = 워킹 셋의 2~3배 (운영 마진)
  - CDN edge = 워킹 셋 차원이 무한대 (콘텐츠 freshness가 코스트)

워킹 셋의 *측정*이 캐시 사이즈 결정의 1차 입력:
  1) 현재 사이즈에서 히트율 측정
  2) 사이즈 *증가/감소*에 따른 히트율 곡선 그리기
  3) 절벽 위치 찾기 → 거기서 마진 잡기
```

---

## 📌 핵심 정리

```
워킹 셋의 정의 (Peter Denning, 1968)
  W(t, τ) = 시간 [t-τ, t] 동안 참조된 페이지들의 집합
  → 데이터 전체가 아닌 *현재 자주 만지는* 부분
  → 시간 윈도우 τ에 따라 크기가 달라짐

캐시의 성공 조건
  cache_size ≥ working_set
  → 절벽 위 → 거의 100% 히트
  cache_size < working_set
  → 절벽 아래 → 미스 증식

절벽이 *연속이 아닌 불연속*인 이유
  같은 데이터가 다시 요청되기 전에 축출 → 매번 cold miss
  히트율 떨어짐이 비례가 아니라 가속됨

AMAT으로 본 절벽
  hit_lat + miss_rate × miss_penalty
  miss_penalty가 hit_lat의 100배일 때
  miss_rate 1% 변화가 AMAT 50~100% 변화

레이어마다 *다른 워킹 셋 단위*
  L1: 함수 단위 µs 시간의 KB 워킹 셋
  Buffer Pool: 트랜잭션 분 시간의 MB 워킹 셋
  Redis: 활성 사용자 시간 단위의 GB 워킹 셋
  CDN: 인기 콘텐츠 일 단위의 TB 워킹 셋
  → 메모리 계층 = 워킹 셋 시간 윈도우의 계층

워킹 셋의 시간 변동성
  피크/평균 워킹 셋 차이가 큼
  → 적응형 알고리즘 (ARC, TinyLFU) 필요
  → 운영 마진을 *피크 워킹 셋* 기준으로

실전 결정 순서
  1) 현재 히트율 측정
  2) 사이즈 변화에 따른 히트율 곡선
  3) 절벽 위치 = 워킹 셋 추정치
  4) 절벽 위에서 1.5~2× 마진 확보

다음 챕터 예고
  03 → 워킹 셋이 다 안 들어가도 *재귀 캐싱*으로 누적 히트율 확보
  04 → 같은 지표로 6레이어 측정하는 명령어들
  05 → 모든 캐시는 "느린 저장소 앞의 작은 빠른 저장소"
```

---

## 🤔 생각해볼 문제

**Q1.** "Redis 캐시 사이즈를 10% 줄여도 평균 지연은 거의 안 변할 것이다"라는 SRE의 주장은 어떤 조건에서는 맞고 어떤 조건에서는 *재앙*이 되는가? 사이즈를 줄이기 전에 어떤 측정을 해야 안전한가?

**Q2.** CPU 코드에서 *데이터 사이즈*는 그대로 두고 *액세스 패턴*만 바꿨더니 캐시 미스율이 30%에서 5%로 떨어졌다고 하자. 워킹 셋의 정의(Denning) 관점에서 이것이 어떻게 가능한가? 워킹 셋이 *작아진* 것인가, 아닌가?

**Q3.** 한 데이터센터에 1만 명이 동시 접속하는 게임 서버가 있다. 사용자당 데이터 100KB로, 워킹 셋은 1GB로 보인다. 그러나 운영팀은 Buffer Pool 8GB가 모자라다고 한다. Denning의 모델로 무슨 일이 일어났을 가능성을 두 가지 추론하라.

> 💡 **해설**
>
> **Q1.** 안전한 경우: 현재 캐시가 워킹 셋의 *충분히 위쪽*에 있을 때(예: 워킹 셋 4GB, 캐시 16GB). 10% 줄여 14.4GB가 되어도 여전히 워킹 셋 4GB의 3.6배 마진이라 히트율은 99.x%에서 99.x%로 거의 변화 없음. 평균 지연도 무시할 정도의 변화. 재앙이 되는 경우: 캐시가 *절벽 바로 위*에 있을 때(예: 워킹 셋 5GB, 캐시 6GB). 10% 줄여 5.4GB가 되면 워킹 셋의 1.08배 마진. 일시적 트래픽 변동 한 번에 워킹 셋 5.5GB가 되어 *절벽 통과* → 히트율 99% → 60%로 폭락 → 평균 지연 5배, p99 30배, 백엔드 DB 폭주. 안전하게 줄이려면: (1) 히트율-사이즈 곡선을 *현재 사이즈 ±20% 구간*에서 측정(과거 데이터로 시뮬레이션 또는 카나리아), (2) keyspace_hits/misses 추세를 7일 윈도우로 비교, (3) evicted_keys가 0인지 확인 (0이면 워킹 셋이 fit, >0이면 절벽 가까움), (4) 피크 시간대의 워킹 셋 추정, (5) p99 응답 시간이 어느 사이즈에서 *불연속 점프*하는지 확인. 절벽 위치에서 최소 1.5× 마진을 두지 않으면 줄이면 안 된다.
>
> **Q2.** Denning의 정의는 W(t, τ) = 직전 τ 구간에서 *참조된* 페이지의 집합. 데이터 사이즈는 *가능한 페이지 풀*의 크기이지 워킹 셋이 아니다. 액세스 패턴이 바뀌면 *같은 데이터*라도 *같은 시간 윈도우 안에서 만지는 페이지 집합*이 달라진다. 예를 들어, 2D 행렬을 *열 우선*으로 순회하면 매 액세스가 다른 4KB 페이지(또는 다른 64B 캐시라인)에 떨어져 작은 시간 안에 수십~수백 페이지를 만진다 → 워킹 셋이 큼. 같은 데이터를 *행 우선*으로 순회하면 한 페이지를 64회씩 연속 만진 후 다음 페이지로 → 작은 시간 윈도우 안에서 만지는 페이지 집합 자체가 1~2개 → 워킹 셋이 *극적으로 작아짐*. 따라서 답은: 워킹 셋이 *작아진 게 맞다*. Denning의 워킹 셋은 "데이터 크기"가 아니라 "시간 τ 안에 참조된 *고유 페이지 수*"이기 때문이다. 이게 "공간 지역성을 살리는 코드"가 캐시 친화적인 메커니즘적 이유.
>
> **Q3.** 사용자 1만 명 × 100KB = 1GB 워킹 셋 추정은 *순진한 가정*이다. Denning 모델로 두 가능성을 본다. (가능성 1) *부차적 데이터*가 보이지 않게 워킹 셋에 포함됨: 사용자 데이터 100KB 외에 매 요청이 인덱스 페이지, 메타데이터 테이블, 통계 페이지, 활성 세션 페이지를 함께 참조한다. 예컨대 인덱스 자체가 500MB, 통계 테이블 200MB, 세션 페이지 100MB → 부차 워킹 셋이 800MB. 사용자 1만 명 분산하면 사용자 데이터 0.5GB(LRU로 일부 축출)만 활성, 부차 800MB가 *항상* 핫 → 실질 워킹 셋이 1.3~1.5GB. 거기에 모든 요청이 *공유 페이지*를 만지면 그게 hot spot이 되어 buffer pool 페이지 락 경합으로 effective capacity가 줄어듦 → 캐시 capacity의 50%만 효율적 → 8GB 중 4GB만 효과 → 부족. (가능성 2) *워킹 셋의 시간 윈도우 가정 오류*: 게임 서버는 "현재 1만 명"이지만 인사이드 액션이 *과거 1시간 사용자의 데이터*까지 읽어야 함(리더보드, 메시지 히스토리, 친구 활동). 시간 윈도우 τ를 5분으로 잡으면 1GB, 1시간으로 잡으면 10GB, 24시간으로 잡으면 100GB. 운영팀이 "지금 1만 명이지만 데이터 액세스 패턴은 과거 24시간 사용자 5만 명을 건드림"이라면 워킹 셋이 5GB 이상이 되어 8GB 버퍼풀의 절벽 가까이에 위치. 두 경우 모두 *워킹 셋을 정확하게 측정해야* 답이 나옴 — Denning 정의의 "참조된 페이지 *집합*"을 perf/SHOW INNODB STATUS로 실제 관찰해야 한다.

---

<div align="center">

**[⬅️ 이전: 알아야 할 지연 숫자](./01-latency-numbers.md)** | **[다음: 계층 간 재귀 캐싱 ➡️](./03-recursive-caching.md)**

</div>
