# 메모리 계층 — 레지스터에서 네트워크까지 6자릿수 격차가 만든 강요

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "메모리는 빠르고 디스크는 느리다"는 한 줄이 *왜 부족한*가?
- 레지스터(~0ns)에서 네트워크(~ms)까지 *어떤 단계*에서 자릿수가 바뀌는가?
- 매 단계 ~10배 격차가 누적되면 캐시 없는 시스템이 어떤 식으로 *불가능*한가?
- 같은 6단계 그림이 CPU/OS/DB/Redis/CDN에서 *어떻게 재현*되는가?
- Norvig/Dean의 "프로그래머가 알아야 할 지연 숫자"가 왜 지금도 살아있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 빠른 저장소는 비싸고, 큰 저장소는 느리다

```
저장 매체의 물리적 한계:

  SRAM (L1/L2 캐시)      : 셀당 6 트랜지스터, 칩 면적의 50%, 전력의 30%
                            → 비싸서 KB ~ MB만
  DRAM (메인 메모리)      : 셀당 1 트랜지스터 + 1 커패시터, refresh 필요
                            → GB는 가능, 그러나 SRAM보다 100배 느림
  NAND Flash (SSD)        : 블록 단위 erase, wear leveling
                            → TB 가능, 그러나 DRAM보다 500배 느림
  HDD                     : 기계식 회전, seek time 5~10ms
                            → 비용 효율 최고, 그러나 SSD보다 100배 느림
  네트워크 (Datacenter)    : 빛의 속도 한계, 라우터 큐 대기
                            → 무한 확장, 그러나 ms 단위

"무한히 크면서 무한히 빠른" 저장소는 물리적으로 불가능.
→ 계층(hierarchy)을 쌓고, 각 층이 *아래 층을 캐싱*하는 구조가 강요됨.
```

### 강요의 실체: 캐시 없는 워크로드의 산수

```c
// 1억 회 메모리 접근하는 작업
for (int i = 0; i < 100_000_000; i++) {
    sum += array[i];
}

// 만약 모든 접근이 DRAM (~100ns)이라면:
//   100,000,000 × 100ns = 10초
//
// 만약 모든 접근이 L1 (~1ns)이라면:
//   100,000,000 × 1ns = 0.1초
//
// 만약 모든 접근이 SSD (~100µs)라면:
//   100,000,000 × 100,000ns = 10,000초 = 2.8시간
//
// 만약 모든 접근이 네트워크 (~1ms)라면:
//   100,000,000 × 1,000,000ns = 100,000초 = 27시간

// → 캐시가 *없다면* 어떤 응용도 응답 시간을 못 맞춤
// → 캐시는 "선택"이 아니라 "강요"다
```

---

## 😱 잘못된 이해

### Before: "메모리는 빠르고 디스크는 느리다"

```c
// ❌ 잘못된 이해
// "변수는 메모리(빠름)에 있고, 파일은 디스크(느림)에 있다. 끝."

// ✅ 실제:
// "메모리"는 단일 매체가 아니다. 적어도 4단계가 존재:
//   - L1d (~1ns, 32KB)
//   - L2  (~4ns, 256KB ~ 1MB)
//   - L3  (~12ns, 수십 MB)
//   - DRAM (~100ns, GB)
// 같은 변수도 *지금 어느 캐시에 있느냐*에 따라 100배 격차.
// 코드 한 줄이 같은 메모리 주소를 두 번 접근해도
// 첫 번째는 L3에서, 두 번째는 L1에서 가져올 수 있다.
```

### Before: "L1/L2/L3는 같은 종류, 크기만 다르다"

```c
// ❌ 잘못된 이해
// "L1, L2, L3는 그냥 크기가 다른 SRAM"

// ✅ 실제:
// 크기뿐 아니라 *조직*과 *공유 범위*가 다르다:
//   L1d : 코어 전용, 32KB, 8-way set associative, ~4 cycle
//   L1i : 코어 전용 (명령어), 32KB
//   L2  : 코어 전용 (또는 2코어 공유), 256KB~1MB, ~12 cycle
//   L3  : 소켓 내 *모든 코어 공유*, 수십 MB, ~40 cycle
//   DRAM: 소켓 전체, GB, ~200 cycle
//
// L3가 "공유"라는 사실이 멀티코어 일관성 문제(MESI)를 만든다.
```

### Before: "SSD는 빠르니 DRAM 캐시는 불필요"

```c
// ❌ 잘못된 이해
// "요즘 NVMe SSD는 100µs면 읽는다. 그럼 RAM 캐시 안 써도 되지?"

// ✅ 실제:
// DRAM 100ns vs NVMe 100µs = 1000배 격차
// "100µs도 빠른 거 아니야?" — CPU 입장에서는 1초가 16분
// SSD 100µs 동안 CPU는 ~30만 개의 명령을 실행할 수 있다
// → 매번 SSD를 직접 치면 CPU는 99.9% 대기 상태
// → OS page cache가 DRAM에 디스크 데이터를 미리 잡아두는 이유
```

---

## ✨ 올바른 이해와 패턴

### After: 6단계 메모리 계층 — 자릿수의 폭포

```
                        지연           대역폭          용량         비용/GB
─────────────────────────────────────────────────────────────────────────────
CPU 레지스터            0.3 ns         ~수 TB/s       KB           $$$$$
L1 cache                1 ns           ~수 TB/s       64 KB        $$$$
L2 cache                4 ns           ~수백 GB/s     1 MB         $$$
L3 cache                12 ns          ~수백 GB/s     32 MB        $$
DRAM                    100 ns         ~50 GB/s       64 GB        $
NVMe SSD                100 µs         ~3 GB/s        2 TB         ¢
SATA SSD                500 µs         ~500 MB/s      4 TB         ¢
HDD                     10 ms          ~150 MB/s      16 TB        sub-¢
Datacenter network      500 µs         ~10 GB/s       ∞            -
Internet (cross-region) 100 ms         varies         ∞            -

매 단계 격차:
  L1 → L2     : 4배
  L2 → L3     : 3배
  L3 → DRAM   : 8배
  DRAM → SSD  : 1000배   ← 가장 큰 절벽
  SSD → HDD   : 100배
  HDD → 네트워크: 10배
```

### After: Norvig/Dean의 "프로그래머가 알아야 할 숫자"

```
L1 cache reference                  0.5 ns
Branch mispredict                   5 ns
L2 cache reference                  7 ns                 14x L1
Mutex lock/unlock                   25 ns
Main memory reference               100 ns               20x L2, 200x L1
Compress 1KB with Snappy            3,000 ns = 3 µs
Send 1KB over commodity network     10,000 ns = 10 µs
Read 4KB randomly from SSD          150,000 ns = 150 µs
Read 1MB sequentially from memory   250,000 ns = 250 µs
Round trip in same datacenter       500,000 ns = 500 µs
Read 1MB sequentially from SSD      1,000,000 ns = 1 ms
HDD seek                            10,000,000 ns = 10 ms
Read 1MB sequentially from HDD      30,000,000 ns = 30 ms
Round trip CA → Netherlands → CA    150,000,000 ns = 150 ms

→ L1과 cross-region 네트워크: 3억 배 차이
→ 같은 1MB 읽기도 메모리(250µs) vs SSD(1ms) vs HDD(30ms): 100배
```

### After: 인간이 체감하는 시간으로 환산

```
L1 cache reference  = 0.5 ns          → 1초 (기준)
DRAM reference      = 100 ns          → 3분 20초
SSD random read     = 150 µs          → 3.5일
Datacenter RTT      = 500 µs          → 11.5일
HDD seek            = 10 ms           → 7.7개월
Cross-region RTT    = 150 ms          → 9.5년

CPU 입장에서 SSD 읽기 한 번은 "3.5일 기다리기".
캐시가 없다면 CPU는 영원히 대기실에 앉아있는 셈.
```

---

## 🔬 레이어 가로지르기 — 같은 6단계가 모든 시스템에 반복된다

### 1. CPU의 메모리 계층

```
Register  →  L1d  →  L2  →  L3  →  DRAM  →  SSD
0.3 ns       1 ns    4 ns   12 ns  100 ns   100 µs

각 층은 아래 층의 "최근에 본 일부"를 보관.
캐시 미스는 자동으로 한 단계 아래로 내려가 가져옴.
프로그래머는 명령어 한 줄로 "메모리 접근"이라 쓰지만
실제로는 6단계 중 어느 층에서 응답할지가 매번 달라진다.
```

### 2. OS의 파일 I/O 계층

```
User buffer  →  Page Cache  →  Block layer  →  SSD/HDD
응용프로그램     커널 DRAM      I/O 스케줄러    물리 매체

read() 호출 시:
  - 페이지가 page cache에 있음 → DRAM 속도 (~100ns)
  - 페이지가 없음 → block layer로 → SSD에서 페치 (~100µs)
  - DRAM과 SSD의 1000배 격차가 그대로 page cache hit/miss에 노출
```

### 3. DB의 저장 계층

```
InnoDB Buffer Pool  →  OS Page Cache  →  SSD
DRAM (~100ns)          DRAM (~100ns)     ~100µs

같은 행을 SELECT:
  - BP에 있음     : ~1 µs (메모리 + 락 + 비교)
  - BP에 없음     : ~100 µs (SSD 페치 + 페이지 디코드)
  - 1000배 격차

DB는 "BP에 있느냐"를 InnoDB Buffer Pool Hit Rate로 노출.
99% 이상이면 양호, 95% 미만이면 SSD 격차에 노출된 상태.
```

### 4. 분산 시스템의 응답 시간 계층

```
Browser cache    →  CDN edge      →  Origin DC     →  DB
~0.1 ms             ~10 ms            ~50 ms          ~100 ms

같은 자원 GET:
  - 브라우저 캐시 hit : 0.1 ms
  - CDN edge hit      : 10 ms (가까운 PoP)
  - origin hit        : 50 ms (앱 서버 처리)
  - DB까지            : 100 ms (origin → DB 왕복)

매 단계가 ~10배 격차 — CPU 계층과 *같은 패턴*.
"브라우저 → CDN → origin → DB"는 "L1 → L2 → L3 → DRAM"의 분산 버전.
```

### 5. 동형성: 같은 그림의 반복

```
                    가까움/빠름        멂/느림
                    ────────────────────────────────
CPU                 L1 → L2 → L3 → DRAM → SSD
OS file             page cache → SSD
DB                  BP → page cache → SSD
Redis (캐시 패턴)   client → Redis → DB
Web                 browser → CDN → origin → DB
React useMemo       memo cell → re-compute

모든 층의 공통 패턴:
  [작고 빠른 캐시] 앞에 [크고 느린 원본]
  히트는 자릿수 빠르고, 미스는 자릿수 느리다
  → 6레이어가 본질적으로 같은 그림이라는 게 이 레포의 출발점
```

---

## 💻 실험으로 확인하기

### 실험 1: 캐시 계층별 지연 측정 (perf)

```bash
# 작은 배열 → L1 안에 fit
gcc -O0 -o small small.c
perf stat -e \
  L1-dcache-loads,L1-dcache-load-misses,\
  LLC-loads,LLC-load-misses,\
  cycles,instructions ./small

# small.c:
# #define N (8 * 1024)         // 32KB int 배열 = L1 안
# int arr[N];
# for (int i = 0; i < N * 1000; i++) sum += arr[i % N];

# 출력:
#   L1-dcache-load-misses : 0.05% (거의 다 히트)
#   LLC-load-misses       : 거의 0
#   cycles per access     : ~1 cycle ≈ 0.3 ns

# 큰 배열 → L3 초과
# #define N (16 * 1024 * 1024)  // 64MB int 배열
# 출력:
#   L1-dcache-load-misses : 95%
#   LLC-load-misses       : 90%
#   cycles per access     : ~200 cycle ≈ 60 ns
#
# → 같은 코드, 같은 명령어, 그러나 데이터 크기가 캐시 한계를 넘으면
#   200배 느려짐. 이것이 "워킹셋 절벽".
```

### 실험 2: OS Page Cache의 디스크 격차

```bash
# 차가운 캐시
sync && echo 3 | sudo tee /proc/sys/vm/drop_caches

# 1GB 파일 처음 읽기 (SSD에서 직접)
time cat /tmp/1gb.bin > /dev/null
# real    1m12s   ← SSD 속도

# 두 번째 읽기 (page cache hit)
time cat /tmp/1gb.bin > /dev/null
# real    0.4s    ← DRAM 속도

# 격차: 180배
# → page cache는 OS가 자동으로 DRAM에 디스크 캐싱한 결과
```

### 실험 3: DB Buffer Pool의 격차

```sql
-- MySQL InnoDB
-- 캐시 비우기 (BP 재시작)
SET GLOBAL innodb_buffer_pool_size = 128M;

-- 첫 쿼리 (BP miss, SSD 페치)
SELECT SQL_NO_CACHE * FROM orders WHERE user_id = 12345;
-- Query OK, ~50 ms

-- 같은 쿼리 (BP hit)
SELECT SQL_NO_CACHE * FROM orders WHERE user_id = 12345;
-- Query OK, ~0.5 ms

-- 격차: 100배
SHOW ENGINE INNODB STATUS\G
-- Buffer pool hit rate 1000 / 1000  (100%)
```

### 실험 4: 네트워크 계층 격차 (CDN)

```bash
# 같은 자원을 CDN, origin에서 직접 받기
curl -w "%{time_total}\n" -o /dev/null -s \
  https://cdn.example.com/static/app.js
# 0.012s   ← CDN edge

curl -w "%{time_total}\n" -o /dev/null -s \
  https://origin.example.com/static/app.js
# 0.083s   ← origin DC

# 미국 리전에서 EU origin 호출
curl -w "%{time_total}\n" -o /dev/null -s \
  https://eu-origin.example.com/static/app.js
# 0.180s   ← cross-region

# 같은 1KB 자원이지만 hop 수와 거리에 따라
# 12ms / 83ms / 180ms로 자릿수가 변함
```

---

## 📊 측정

### 같은 작업을 6레이어에서 측정 — "1KB 읽기" 정규화

```
레이어                          평균 지연     상대 비용  hit 시 비용
──────────────────────────────────────────────────────────────────
CPU 레지스터                    0.3 ns       1x         0.3 ns
L1 cache                        1 ns         3x         1 ns
L2 cache                        4 ns         13x        4 ns
L3 cache                        12 ns        40x        12 ns
DRAM                            100 ns       333x       100 ns
NVMe SSD                        100 µs       333,000x   100 µs
HDD                             10 ms        33,000,000x 10 ms
Datacenter RTT                  500 µs       1,666,000x 500 µs
Cross-region RTT                100 ms       333,000,000x 100 ms

→ 같은 1KB도 어느 층에서 응답하느냐에 따라 9자릿수 차이
→ 캐시는 "9자릿수의 격차를 줄여주는 장치"
```

### 캐시 히트율이 평균 지연에 미치는 영향

```
평균 지연 = p_hit * t_hit + (1 - p_hit) * t_miss

예: L1(1ns) / DRAM(100ns)
  히트율 99%   → 1 + 0.01 * 100 = 2 ns
  히트율 95%   → 1 + 0.05 * 100 = 6 ns
  히트율 90%   → 1 + 0.10 * 100 = 11 ns
  히트율 50%   → 1 + 0.50 * 100 = 51 ns
  히트율 0%    → 100 ns

→ 99% vs 95%의 단순 4%p 차이가 평균 지연을 3배로 만든다
→ 캐시 시스템은 "마지막 1%의 히트율" 싸움
```

### 워킹셋 크기 vs 평균 지연 (cliff)

```
워킹셋 크기   히트되는 캐시  평균 지연
────────────────────────────────────
< 32 KB       L1            ~1 ns
< 1 MB        L2            ~4 ns
< 32 MB       L3            ~12 ns
< 64 GB       DRAM          ~100 ns
> 64 GB       SSD로 떨어짐  ~100 µs   ← 1000배 절벽

→ 워킹셋이 한 계층의 용량을 넘는 순간 자릿수가 바뀜
→ 점진적 저하가 아니라 "cliff"
```

---

## 🤔 트레이드오프

```
빠른 저장소 (L1, L2):
  ✅ 응답 자릿수 빠름
  ✅ 코어 옆에 붙어 있어 데이터 이동 비용 적음
  ❌ 비싸서 KB ~ MB만
  ❌ 발열 + 면적 + 전력 모두 큼
  → 워킹셋이 작은 코드에만 효과

큰 저장소 (DRAM, SSD):
  ✅ TB 단위 용량 가능
  ✅ 비용 효율 최고
  ❌ 지연 자릿수 느림
  ❌ 매 접근이 자릿수의 비용
  → 캐시 없이 직접 치면 CPU 활용률 1% 미만

계층 구조의 트레이드오프:
  ✅ 평균적으로 빠르면서 평균적으로 크다
  ✅ 응용은 "그냥 메모리 접근"만 신경 쓰면 됨
  ❌ 캐시 미스의 비결정적 지연 → 실시간 시스템 어려움
  ❌ 캐시 일관성 문제 (멀티코어, 분산) — 4번째 문제

언제 어느 층을 가속해야 하나:
  CPU 바운드 + 작은 워킹셋: L1/L2 적중률 (perf로 측정)
  메모리 집약: L3 → DRAM 대역폭
  파일 I/O 집약: OS page cache + SSD
  분산 응용: CDN + Redis로 DB 부담 완화
  → 같은 "캐시" 단어가 6단계 다른 의미를 가짐
```

---

## 📌 핵심 정리

```
메모리는 단일 매체가 아니다
  레지스터 → L1 → L2 → L3 → DRAM → SSD → HDD → 네트워크
  매 단계 ~10배 (DRAM→SSD는 ~1000배) 격차
  L1에서 cross-region까지 약 9자릿수

격차가 캐시를 강요한다
  CPU가 매 명령마다 DRAM을 직접 치면 활용률 1% 미만
  SSD를 직접 치면 1만 분의 1
  "선택"이 아니라 "강요" — 캐시 없으면 시스템이 동작 못함

같은 6단계 그림이 모든 레이어에 재현된다
  CPU         : L1 → L2 → L3 → DRAM → SSD
  OS          : user buffer → page cache → SSD
  DB          : BP → page cache → SSD
  Redis       : client → Redis → DB
  HTTP/CDN    : browser → CDN → origin → DB
  React       : memo cell → re-compute

워킹셋이 캐시를 넘으면 절벽
  점진적 저하가 아니라 자릿수가 바뀜
  cliff graph가 모든 캐시 시스템에서 동일

히트율의 마지막 1%가 자릿수 결정
  99% → 95% (단순 4%p) 가 평균 지연을 3배로
  캐시 시스템은 "마지막 1%" 싸움

다음 챕터 예고
  02 → 지역성: 캐시가 왜 효과적인가 (통계적 가정)
  03 → 4문제: 모든 캐시가 환원되는 4가지 결정
  04 → 무효화의 본질적 어려움
```

---

## 🤔 생각해볼 문제

**Q1.** "캐시 히트율 95%면 매우 좋은 수치다"라는 평가가 *어떤 워크로드에서는 사실이고 어떤 워크로드에서는 재앙*인지 설명하라.

**Q2.** 매 단계 ~10배 격차 중 DRAM → SSD만 *유독 1000배*인 이유는 무엇인가? 이 절벽이 시스템 설계에 어떤 압력을 만드는가?

**Q3.** "현대 SSD는 100µs로 빠르니 모든 데이터를 SSD에 두고 캐시 없이 운영하자"는 제안에 무엇이 틀렸는가? *CPU 입장*에서 SSD가 얼마나 느린지 정량적으로 답하라.

> 💡 **해설**
>
> **Q1.** 평균 지연 식 `p_hit*t_hit + (1-p_hit)*t_miss`에 따라 95%의 의미는 t_hit과 t_miss의 비에 달려있다. CPU L1과 L2의 격차는 ~4배라 95% 히트율이면 평균 지연이 hit의 ~1.15배에 그친다 — 양호. 그러나 DRAM과 SSD의 격차는 1000배라 95% 히트율은 평균 `0.95*100ns + 0.05*100µs = 95ns + 5000ns ≈ 5µs`로 hit의 50배. 같은 95%가 한쪽에선 +15%, 다른 쪽에선 +5000%의 비용을 만든다. 결론: 캐시 평가는 히트율 단독이 아니라 *miss penalty와의 곱*으로 봐야 한다. Redis 캐시(t_miss=DB ~5ms)는 99.5% 미만이면 위험, CPU L1(t_miss=L2 ~4ns)은 90%도 견딜만하다. "마지막 1%의 히트율"이 자릿수를 결정한다는 명제가 워크로드와 layer마다 다르게 강해진다.
>
> **Q2.** DRAM과 SSD의 격차는 물리 매체의 본질에서 온다. DRAM은 전기적으로 충방전하는 캐패시터 — 접근 시간이 RC 시정수 수준(나노초). NAND Flash는 산화막의 floating gate에 전자를 가두는 방식이라 read 자체는 빠르지만 페이지(보통 4~16KB) 단위로만 접근 가능하고, 컨트롤러를 거치는 NVMe/PCIe 프로토콜 오버헤드가 큼. 또 wear leveling, garbage collection, FTL 매핑 등 컨트롤러 로직이 마이크로초 단위. 결국 DRAM은 "직접 전기로 접근하는 셀", SSD는 "프로토콜과 컨트롤러를 통한 블록 디바이스"라 자릿수가 다르다. 이 절벽은 두 가지 압력을 만든다: (1) DRAM에 들어가는 워킹셋과 그 위로 새는 워킹셋이 *완전히 다른 SLA*를 가짐 → OS page cache, DB BP, Redis가 그 압력의 응답. (2) "메모리 컴퓨팅" 패러다임 — Spark, Redis, in-memory DB 모두 "데이터를 DRAM에 욱여넣어 SSD 절벽을 피하자"는 동일 전략.
>
> **Q3.** SSD 100µs는 CPU 입장에서 매우 느리다. 현대 CPU는 ~3GHz, ILP 4 정도라 초당 ~120억 명령. 100µs = 10⁻⁴초 동안 CPU는 ~120만 명령을 실행할 수 있다. 즉 SSD 한 번 읽는 동안 CPU가 메모리 접근 1만 회 또는 단순 산술 100만 회를 할 시간을 *대기*하는 셈. "CPU 1초"를 인간이 체감하는 1초로 환산하면 SSD 100µs는 약 3.5일. 사람으로 치면 "한 줄 답을 듣기 위해 3.5일 기다리는" 비효율. 따라서 SSD를 직접 치는 워크로드는 CPU 활용률이 1% 미만으로 떨어진다. 캐시 없이 운영하면 같은 컴퓨팅 파워를 100배 더 사야 한다 — 비용은 SSD 단가 차이를 상쇄하고도 남는다. OS가 자동으로 page cache를 운영하고, DB가 BP를 강요하는 이유다. "SSD가 빠르다"는 인간 시간 기준 표현이고, CPU 시간 기준으로는 여전히 자릿수 느린 매체다.

---

<div align="center">

**[다음: 지역성의 보편성 ➡️](./02-universality-of-locality.md)**

</div>
