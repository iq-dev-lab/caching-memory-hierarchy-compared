# 알아야 할 지연 숫자 — 6자릿수 격차가 왜 캐싱을 강요하는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 레지스터·L1·L2·L3·DRAM·SSD·네트워크의 지연이 실제로 몇 ns/µs/ms인가?
- "L1이 1초라면 DRAM은 100초, SSD는 1일, 네트워크는 100일"이라는 비유의 정확한 의미는?
- 왜 이 6자릿수 격차가 캐싱을 *선택*이 아니라 *강요*로 만드는가?
- Norvig/Dean의 "Latency Numbers Every Programmer Should Know"를 어떻게 읽어야 하는가?
- CPU L1부터 CDN까지의 모든 캐시가 *같은 격차*에 대한 답이라는 말의 의미는?

---

## 🔍 왜 이게 존재하는가

### 문제: 컴퓨터 안의 모든 저장소는 똑같이 빠르지 않다

```
프로그램이 데이터에 접근하려 할 때, 그 데이터가 어디 있느냐에 따라
대기 시간이 천차만별이다. 가장 가까운 곳(레지스터)과 가장 먼 곳(네트워크)의
차이는 1억 배가 넘는다.

  CPU 코어 ─┐
            ├── 레지스터 (0.3ns)
            ├── L1 캐시 (1ns)
            ├── L2 캐시 (4ns)
            ├── L3 캐시 (15ns)
            ├── DRAM (100ns)
            ├── NVMe SSD (100µs)
            ├── 같은 데이터센터 (500µs)
            └── 대륙 간 RTT (150ms)

  최단(레지스터) :   0.3 ns
  최장(대륙 간)  : 150,000,000 ns
  ────────────────────────────
  비율           : 약 5억 배
```

```c
// 문제 상황: 단순 합산도 데이터 위치에 따라 1000배 차이
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define N (256L * 1024 * 1024)  // 256MB — L3 (보통 ~32MB)를 훌쩍 넘김

int main() {
    int *a = malloc(N * sizeof(int));
    for (long i = 0; i < N; i++) a[i] = 1;

    struct timespec t0, t1;
    long sum = 0;

    // 1차 실행 — DRAM에서 가져옴
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (long i = 0; i < N; i++) sum += a[i];
    clock_gettime(CLOCK_MONOTONIC, &t1);
    printf("1st: %.3f sec\n", (t1.tv_sec - t0.tv_sec) + (t1.tv_nsec - t0.tv_nsec)/1e9);

    // 2차 실행 — 일부는 L3에 남아있을 수 있음
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (long i = 0; i < N; i++) sum += a[i];
    clock_gettime(CLOCK_MONOTONIC, &t1);
    printf("2nd: %.3f sec\n", (t1.tv_sec - t0.tv_sec) + (t1.tv_nsec - t0.tv_nsec)/1e9);

    return (int)sum;
}
// 결과 예 (M1 Pro):
//   1st: 0.180 sec   (DRAM 바운드)
//   2nd: 0.175 sec   (여전히 DRAM — 워킹셋이 L3보다 큼)
//
// N을 4MB로 줄이면:
//   1st: 0.003 sec
//   2nd: 0.001 sec   (L1/L2 히트)
//
// → 같은 코드, 같은 워크로드. 데이터 위치만 다르다.
```

```
캐시가 없다면 어떻게 될까:

  CPU 클럭        : 3 GHz → 한 사이클 0.33 ns
  메인 메모리     : 한 접근 100 ns ≈ 300 사이클
  
  매 명령어가 메모리에 접근한다면:
    유효 IPC = 1 / 300 = 0.003
    3 GHz CPU가 사실상 10 MHz CPU처럼 동작
    → 1980년대로 회귀

  → 그래서 CPU는 L1/L2/L3 캐시를 *반드시* 가진다.
  → 같은 문제가 OS(Page Cache), DB(Buffer Pool), 앱(Redis), 웹(CDN)에도 있다.
```

---

## 😱 잘못된 이해

### Before: "메모리는 빠르고 디스크는 느리다"

```
❌ 잘못된 이해
"메모리(RAM)는 빠른 저장소, 디스크는 느린 저장소. 끝."

✅ 실제
"메모리"라는 한 단어 안에 6자릿수의 격차가 숨어 있다.
  L1 캐시  : 1 ns
  DRAM    : 100 ns  ← 위의 100배
이 100배의 격차 때문에 CPU는 L1/L2/L3를 둔다.

마찬가지로 "디스크" 한 단어 안에도 격차가 있다.
  NVMe SSD : 100 µs
  HDD     : 10 ms   ← 100배
  네트워크 : 100 ms ← 1000배

격차는 *모든 층 사이*에 있고, 그 층마다 캐시가 끼어든다.
```

### Before: "캐시 미스 1번이면 큰일이다"

```
❌ 잘못된 이해
"L1 미스가 한 번이라도 나면 성능이 망한다"

✅ 실제
L1 미스는 매우 흔하다 — 평균 미스율 5~30%.
중요한 건 *누적 비용*이다.
  L1 히트 1ns × 95% + L2 히트 4ns × 4% + DRAM 100ns × 1%
    = 0.95 + 0.16 + 1.0
    = 2.11 ns (평균 접근 시간)
1%의 DRAM 접근이 전체 평균의 절반을 차지.

→ "100ns의 1%가 1ns의 95%를 압도한다"는 사실이
   캐시 설계의 핵심 직관이다.
```

### Before: "캐시는 그냥 빠르게 해주는 옵션"

```
❌ 잘못된 이해
"캐시는 성능 최적화 기법. 없어도 동작하는 보너스."

✅ 실제
캐시는 *선택이 아니라 강요*다.
6자릿수 격차를 가진 저장소를 직접 쓰면 시스템이 동작하지 않는다.
  - CPU가 매번 DRAM 가면 → 사실상 10 MHz CPU
  - 웹 서버가 매번 디스크 읽으면 → 1초당 ~100 req
  - 모바일 앱이 매번 서버 요청 → 한 화면이 5초

캐시는 "더 빠르게"가 아니라 "그나마 동작 가능하게" 만든다.
```

---

## ✨ 올바른 이해와 패턴

### After: 인간 시간으로 환산한 격차

```
L1 cache 1 ns = 1 second 로 환산하면:

  레지스터 (0.3 ns)       → 0.3초  — 같은 방의 책
  L1 (1 ns)              → 1초    — 책상 위 책
  L2 (4 ns)              → 4초    — 같은 방의 책장
  L3 (15 ns)             → 15초   — 옆방
  DRAM (100 ns)          → 100초  — 동네 도서관 (≈ 1.7분)
  SSD random (100 µs)    → 1일    — 다른 도시 도서관 (택배)
  같은 DC RTT (500 µs)   → 5.8일  — 옆 빌딩 도서관
  HDD seek (10 ms)       → 4개월  — 해외 주문
  대륙 간 RTT (150 ms)   → 4.7년  — 우주 정거장에서 책 가져오기
  사용자 클릭 (1 sec)    → 31년   — 한 세대

  → 1 사이클(0.3ns)을 1초로 보면, DRAM은 1.7분, SSD는 하루,
    대륙간 통신은 *5년*이 걸린다.
  → 이 격차 안에서 캐시 한 층이 끼지 않으면 시스템은 멈춘다.
```

### After: Norvig/Dean의 표준 숫자 (2020 기준)

```
| 작업                       | 지연        | 누적 비유          |
|---------------------------|-------------|-------------------|
| L1 cache reference        | 0.5 ns      | 0.5 sec           |
| Branch mispredict         | 3 ns        | 3 sec             |
| L2 cache reference        | 4 ns        | 4 sec             |
| Mutex lock/unlock         | 17 ns       | 17 sec            |
| Main memory reference     | 100 ns      | 1.7 min           |
| Compress 1KB w/ Snappy    | 2 µs        | 33 min            |
| Send 1KB over 1Gbps net   | 10 µs       | 2.7 hr            |
| SSD random read           | 16 µs       | 4.4 hr            |
| Read 1MB from memory      | 3 µs        | 50 min            |
| Read 1MB from SSD         | 49 µs       | 13.6 hr           |
| Round trip in same DC     | 500 µs      | 5.8 days          |
| Read 1MB from disk        | 825 µs      | 9.5 days          |
| Disk seek                 | 2 ms        | 23 days           |
| Read 1MB from network     | 10 ms       | 115 days          |
| Packet CA → Netherlands   | 150 ms      | 4.7 years         |

출처: "Latency Numbers Every Programmer Should Know"
     (Peter Norvig 원안, Jeff Dean 업데이트)
```

### After: 격차가 캐싱을 *강요*하는 메커니즘

```
저장소 A (빠름, 작음) ← 캐시 ─ 저장소 B (느림, 큼)
                       ↑
                       이게 모든 캐시의 본질

각 격차마다 한 층이 끼어들 강력한 동기가 있다:

  CPU 코어 ←─ L1 (1ns)        ─┐
            ←─ L2 (4ns)        │  격차 100×
            ←─ L3 (15ns)       │  → CPU 캐시 3단계
            ←─ DRAM (100ns)   ─┘

  DRAM ←──── Page Cache       ─┐
       ←──── SSD (100µs)       │  격차 1000×
       ←──── Buffer Pool      ─┘  → OS Page Cache, DB Buffer Pool

  Backend ← Redis (500µs DC)   ─┐
          ← DB (수 ms)          │  격차 10×
          ← Redis (인메모리)   ─┘  → 앱 캐시 (Redis)

  Browser ← Memory Cache       ─┐
          ← Disk Cache          │  격차 1000×
          ← CDN edge (10ms)     │  → CDN, HTTP 캐시
          ← Origin (100ms)     ─┘
```

---

## 🔬 레이어 가로지르기 — 같은 격차, 다른 답

### 6레이어의 지연 격차와 캐시 응답

```
| 레이어        | 빠른 곳        | 느린 곳        | 격차    | 캐시 메커니즘          |
|--------------|---------------|---------------|--------|---------------------|
| CPU          | L1 (1ns)      | DRAM (100ns)  | 100×   | L1/L2/L3 SRAM       |
| CPU instr.   | branch pred.  | mispredict    | 30×    | 분기 예측기           |
| OS file I/O  | page cache    | SSD (100µs)   | 1000×  | OS Page Cache       |
| DB read      | buffer pool   | disk page     | 1000×  | InnoDB Buffer Pool  |
| App data     | Redis (인메모리) | DB query   | 10×    | Redis / Memcached   |
| HTTP/CDN     | edge (10ms)   | origin (100ms)| 10×    | CDN edge cache      |
| Browser      | memory cache  | network       | 1000×  | HTTP browser cache  |
| JS engine    | inline cache  | dictionary    | 10×    | V8 IC, hidden class |
| React render | useMemo       | recompute     | 가변   | useMemo / memo()    |
```

### 같은 워크로드, 6레이어에서 *동시*로 지연을 측정

```
가상의 한 요청: GET /user/42

  [Browser]
    HTTP cache hit?  → 0 ms (memory cache)
    No  ↓

  [CDN edge]
    Edge cache hit?  → 10 ms (가까운 PoP)
    No  ↓

  [Origin server]
    [Application]
      Redis hit?     → 500 µs (인메모리)
      No  ↓
      [Database]
        Buffer Pool hit? → 5 µs (DRAM)
        No  ↓
        [OS]
          Page Cache hit? → 100 ns (DRAM 액세스)
          No  ↓
          [SSD]
            Read page    → 100 µs

각 층의 히트가 *그 다음 층의 지연*을 막아준다.
한 층이 망가지면 전체 지연이 자릿수 단위로 폭증.
이게 "재귀 캐싱"(03번 문서)이 가져오는 누적 효과.
```

---

## 💻 실험으로 확인하기

### 실험 1: L1 / L2 / L3 / DRAM 경계를 직접 보기

```c
// cache-stride.c — 배열 크기 변화로 캐시 경계 시각화
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define ITERS 100000000

double measure(int *a, long n) {
    struct timespec t0, t1;
    long sum = 0;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (long i = 0; i < ITERS; i++) {
        sum += a[i & (n-1)];  // n은 2의 거듭제곱
    }
    clock_gettime(CLOCK_MONOTONIC, &t1);
    return ((t1.tv_sec - t0.tv_sec)*1e9 + (t1.tv_nsec - t0.tv_nsec)) / (double)ITERS;
}

int main() {
    for (int log2n = 10; log2n <= 26; log2n++) {
        long n = 1L << log2n;
        int *a = calloc(n, sizeof(int));
        printf("%6ld KB  %.2f ns/access\n", n*4/1024, measure(a, n));
        free(a);
    }
}
```

```
출력 예 (Intel i7, L1=32KB L2=256KB L3=8MB):

     4 KB   1.10 ns/access     ← L1 히트 영역
     8 KB   1.12 ns/access
    16 KB   1.15 ns/access
    32 KB   1.18 ns/access     ← L1 경계
    64 KB   3.80 ns/access     ← L2 영역으로 떨어짐
   128 KB   3.85 ns/access
   256 KB   3.90 ns/access     ← L2 경계
   512 KB  12.20 ns/access     ← L3로 떨어짐
  1024 KB  12.50 ns/access
  4096 KB  12.80 ns/access
  8192 KB  13.10 ns/access     ← L3 경계
 16384 KB  85.40 ns/access     ← DRAM
 32768 KB  92.10 ns/access
 65536 KB  98.40 ns/access
131072 KB 105.20 ns/access     ← 완전 DRAM 바운드

→ 4개의 *명확한 단차*가 보인다. 이게 메모리 계층의 정체.
```

### 실험 2: perf로 캐시 미스를 정량화

```bash
# L1, LLC(=L3) 미스율을 동시에 측정
$ perf stat -e cycles,instructions, \
             L1-dcache-loads,L1-dcache-load-misses, \
             LLC-loads,LLC-load-misses \
             ./cache-stride

 Performance counter stats for './cache-stride':

       8,200,442,318      cycles
       6,100,121,000      instructions       (#  0.74 insn per cycle)
       2,500,000,500      L1-dcache-loads
         800,210,300      L1-dcache-load-misses   (# 32.01% of L1 loads)
         800,030,100      LLC-loads
         790,100,000      LLC-load-misses         (# 98.76% of LLC loads)

       2.531 seconds time elapsed

→ L1 미스 32% → 0.74 IPC (이상적 4)로 떨어짐.
   L3 거의 전부 미스 → DRAM 바운드.
   "캐시 미스가 IPC를 직접 깎아먹는다"의 정량적 증거.
```

### 실험 3: 디스크 vs 페이지 캐시

```bash
# 1) 페이지 캐시 비우기
$ echo 3 | sudo tee /proc/sys/vm/drop_caches

# 2) 1차 읽기 — SSD에서 가져옴
$ time cat /var/log/large.log > /dev/null
real    0m0.812s     ← 800ms

# 3) 2차 읽기 — Page Cache 히트
$ time cat /var/log/large.log > /dev/null
real    0m0.043s     ← 43ms (약 19배 빠름)

→ 같은 파일, 같은 명령. Page Cache 한 층 차이로 자릿수 변화.
```

### 실험 4: CDN 히트율을 헤더로 확인

```bash
$ curl -I https://cdn.example.com/asset.js

HTTP/2 200
cache-control: public, max-age=31536000
age: 12345
x-cache: HIT
x-cache-hits: 42
server-timing: cdn-cache;desc=HIT;dur=2
content-length: 84231

# x-cache: HIT  → CDN edge에서 응답 (10ms 정도)
# x-cache: MISS → origin까지 갔다옴 (100ms+)
```

---

## 📊 측정 — 6 레이어 한 표

### 표준 지연 숫자 (2025 기준 추정)

```
| 작업                                  | 지연         | 사이클 (3GHz) |
|--------------------------------------|--------------|---------------|
| Register access                       | 0.3 ns       | 1             |
| L1 cache hit                          | 1.0 ns       | 3             |
| Branch mispredict penalty             | 3 ns         | 10            |
| L2 cache hit                          | 4 ns         | 12            |
| L3 cache hit                          | 15 ns        | 45            |
| DRAM access                           | 100 ns       | 300           |
| Lock/unlock uncontended               | 20 ns        | 60            |
| Atomic CAS                            | 30 ns        | 90            |
| Compress 1KB Snappy                   | 2 µs         | 6,000         |
| Context switch                        | 3 µs         | 9,000         |
| Read 1MB sequentially from DRAM       | 3 µs         | 9,000         |
| NVMe SSD random read (4KB)            | 100 µs       | 300,000       |
| Read 1MB from NVMe SSD                | 200 µs       | 600,000       |
| Round-trip same datacenter            | 500 µs       | 1,500,000     |
| Redis GET (local DC)                  | 500 µs       | 1,500,000     |
| MySQL point lookup (BP hit)           | 50 µs        | 150,000       |
| MySQL point lookup (BP miss, SSD)     | 200 µs       | 600,000       |
| HDD seek                              | 10 ms        | 30,000,000    |
| CDN edge cache hit                    | 10-30 ms     | ~50M          |
| Origin server response                | 100-300 ms   | ~500M         |
| TCP CA → Europe RTT                   | 150 ms       | 450,000,000   |
| Cold start (Lambda)                   | 200-2000 ms  | ~5B           |
```

### "1초로 환산한" 격차표 (한 화면 요약)

```
L1                    1 초
L2                    4 초
L3                   15 초
DRAM                  1.7 분        ← 100×
NVMe SSD              1 일          ← 1000×
Redis (DC)            5.8 일
HDD seek             23 일
1MB over network     115 일         ← 4개월
대륙 간 RTT           4.7 년         ← 한 세대
사용자 클릭          31 년

→ 자릿수 = 시간 축의 도약. 1ns ↔ 100ms는 1초 ↔ 31년의 도약.
→ 이 표를 외우면 "왜 이 캐시가 필요한가"의 답이 자동으로 나온다.
```

### 격차의 누적 효과

```
한 요청이 모든 캐시를 *놓치면*:

  Browser miss   :     0 → 다음 층으로
  CDN miss       :  +100 ms
  Origin app     :   +50 ms (앱 처리)
  Redis miss     :  +500 µs
  DB BP miss     :  +200 µs (SSD 페이지 읽기)
  Page cache miss:  +100 µs (이미 위에 포함될 수 있음)
  Network return : +100 ms

  Total: ~250 ms

한 요청이 모든 캐시를 *히트하면*:

  Browser hit    :  ~5 ms  (memory cache 즉시)
  Total: ~5 ms

→ 50배 차이. 이게 캐시 한 줄의 히트율 1% 차이가
   엔지니어 한 명의 분기 OKR을 가른다는 말의 정체.
```

---

## 🤔 트레이드오프

```
캐시 한 층을 추가할 때:
  ✅ 평균 지연이 한 자릿수 단위로 줄어든다
  ✅ 원본(DRAM/SSD/Origin)의 대역폭을 절약
  ✅ 비용이 큰 자원(IO, CPU, 네트워크)을 보호
  ❌ 일관성 문제(무효화) 발생 — "캐시 무효화는 컴퓨터 과학의 2대 난제"
  ❌ 메모리/하드웨어 비용 증가
  ❌ 새로운 실패 양식(stampede, hot key, cold start)

캐시를 *추가하지 않는* 결정도 있다:
  - 데이터 크기 < 캐시 비용  (예: 한 번만 쓰는 파일)
  - 일관성 요구가 매우 강함 (예: 금융 트랜잭션)
  - 액세스 패턴이 무작위 (지역성 없음)
  - 단발성 워크로드 (캐시가 데워질 시간이 없음)

이 문서가 강조하는 한 줄:
  "지연 격차가 1자릿수면 캐시는 선택, 2자릿수면 권고,
   3자릿수면 강요, 6자릿수면 캐시 없이는 시스템이 안 동작한다."
```

---

## 📌 핵심 정리

```
지연의 자릿수
  레지스터 0.3ns → L1 1ns → L2 4ns → L3 15ns → DRAM 100ns
                                                  → SSD 100µs → DC 500µs
                                                  → HDD 10ms → 대륙간 150ms
  최단/최장: 약 5억 배

인간 시간 비유 (L1 = 1초 기준)
  DRAM 1.7분, SSD 1일, DC RTT 5.8일, 대륙간 4.7년

격차가 캐시를 강요한다
  격차 1자릿수 → 캐시는 선택
  격차 2자릿수 → 캐시 권고
  격차 3자릿수 이상 → 캐시 없으면 동작 불가
  → 6자릿수 격차의 메모리 계층은 매 층에 캐시를 요구

평균 접근 시간(AMAT) 공식
  AMAT = hit_latency + miss_rate × miss_penalty
  L1 1ns + 1% × 100ns = 2ns ← 1% DRAM 접근이 전체의 절반

같은 그림이 모든 레이어에 반복
  CPU L1/L2/L3 ↔ DRAM
  OS Page Cache ↔ SSD
  DB Buffer Pool ↔ 디스크 페이지
  Redis ↔ DB
  CDN edge ↔ Origin
  Browser cache ↔ 네트워크
  useMemo ↔ 실제 계산

다음 챕터 예고
  02 → 워킹 셋이 캐시를 넘으면 절벽이 나타난다 (cliff graph)
  03 → 각 층이 바로 아래를 캐싱하는 재귀 구조
  04 → 같은 지표(히트율)를 6레이어에서 동시 측정
  05 → "느린 저장소 앞의 빠른 작은 저장소" — 한 줄 그림으로 마무리
```

---

## 🤔 생각해볼 문제

**Q1.** "L1 캐시가 1초라면 대륙간 RTT는 4.7년"이라는 비유를 들었을 때, 왜 이 비유가 단순히 "재밌는 비교"를 넘어 시스템 설계 결정에 실제 영향을 주는가? 사례 한두 개를 들어 설명하라.

**Q2.** "캐시 한 층을 더하면 일반적으로 좋다"는 말이 *항상* 참은 아니다. 캐시 추가가 *오히려 손해*인 시나리오 두 가지를 들고, 그 이유를 평균 접근 시간(AMAT) 관점에서 정량적으로 설명하라.

**Q3.** Norvig/Dean의 지연 표는 *2010~2020 사이에 항목이 거의 그대로*인데, 한 항목만 큰 폭으로 변했다. 무엇이고 왜인가? 그 변화가 다른 레이어의 캐시 설계에 어떤 영향을 줬는가?

> 💡 **해설**
>
> **Q1.** 비유는 의사결정의 *방향성*을 즉각 직관화한다. 사례 (1) 모놀리스를 마이크로서비스로 쪼갤 때 — "함수 호출 0.3ns → HTTP 호출 500µs"는 약 백만 배 차이, 인간 시간으로 0.3초 ↔ 5.8일. "0.3초 → 1주일 걸리는 옵션으로 분기"한다는 결정을 일주일에 백 번 한다고 생각하면 호출 횟수를 줄이는 BFF·배치·캐시 설계가 즉시 필수가 된다. 사례 (2) DB 인덱스를 안 만들었을 때 — "5µs 인덱스 룩업 → 100ms 풀스캔"은 2만 배, 한 사용자가 30초 대기할 일이 약 7일 대기로 비유됨. 추상 숫자보다 "한 세대 vs 1초"의 비유가 "이건 절대 안 됨"이라는 직관을 박는다. 이 직관이 PR 리뷰, 설계 회의에서 "이 호출은 캐시해야 한다/직접 호출 금지"를 즉시 판단하게 만든다.
>
> **Q2.** AMAT = hit_lat + miss_rate × miss_penalty 식을 보자. 시나리오 (1) — *히트율이 낮은 캐시* : 예컨대 Redis 앞에 L1 LRU 50KB 앱 내 캐시를 끼웠는데 히트율이 10%라면, AMAT = 0.1µs × 0.9 + (0.1 + 500)µs × 0.1 = 50.1µs로, 원래 Redis 직접 호출 500µs의 약 10%가 되긴 하지만, 캐시 추가의 *유지비*(메모리, 일관성 코드, 무효화 버그)가 더 크면 손해다. 시나리오 (2) — *원본이 이미 빠른 경우* : DRAM L1 5KB SRAM 캐시 앞에 더 빠른 L0 캐시 1KB를 추가했을 때, L0 hit 0.5ns + miss 95% × (0.5 + 1)ns = 1.93ns로, 원래 L1 1ns보다 *오히려 느림*. 이게 인텔 CPU가 L0 캐시를 안 두는 이유다. 즉 캐시는 *(hit_lat << miss_penalty)* 이고 *(miss_rate가 충분히 낮을 때)*만 이긴다. 6자릿수 격차에선 거의 항상 이기지만, 격차가 작아질수록 위험하다.
>
> **Q3.** 가장 크게 변한 항목은 "디스크"다. 2010년 표의 디스크 seek 10ms는 HDD 기준이었는데, 2020년 NVMe SSD는 random read ~16µs로 약 *600배 빨라졌다*. 그 영향: (1) DB 설계가 바뀌었다 — RocksDB·LSM 트리의 write-amplification 부담이 SSD 수명만 신경 쓰면 되는 수준으로 줄어, B-Tree에 가까운 무작위 갱신도 다시 실용적이 됨. (2) 페이지 캐시의 *상대적 가치가 줄었다* — HDD 시대에는 페이지 캐시 히트가 1000배 이득이었으나 NVMe 시대에는 100배 정도. 그래서 io_uring·O_DIRECT처럼 페이지 캐시를 *우회*하는 패턴이 다시 등장. (3) Redis의 자리 변화 — Redis 500µs와 NVMe 200µs의 격차가 좁아지면서 "Redis를 굳이 안 끼우고 SSD-backed KV(예: RocksDB/Tikv)로 가도 되는 워크로드"가 늘어남. 즉 한 자릿수의 지연 변화가 위쪽의 모든 캐시 설계를 재조정하게 만든다. 이게 "지연 숫자는 시스템 아키텍처의 1차 입력"이라는 말의 의미다.

---

<div align="center">

**[다음: 워킹 셋 ➡️](./02-working-set.md)**

</div>
