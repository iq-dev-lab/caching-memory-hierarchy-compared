# 축출의 보편성 — 캐시가 유한하다는 사실이 만드는 한 문제

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시가 가득 차면 누구를 뺄까?"라는 질문이 왜 CPU L1부터 React useMemo까지 *동일하게* 등장하는가?
- 축출 정책의 선택은 본질적으로 무엇을 결정하는 행위인가?
- "무한 캐시"가 가능하다면 축출 문제는 사라지는가? 왜 사라질 수 없는가?
- Belady의 OPT(최적 알고리즘)는 왜 *이론에서만* 존재하는가?
- 한 시스템의 축출 정책이 *다른* 시스템에서 그대로 통하지 않는 이유는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시는 *항상* 원본보다 작다

```
캐시의 정의에 내장된 제약:
  "느린 큰 저장소" 앞에 둔 "빠른 작은 저장소"

  CPU L1     : 32 KB   ←→  DRAM 64 GB    (200만 배)
  CPU L3     : 32 MB   ←→  DRAM 64 GB    (2000 배)
  Page Cache : 32 GB   ←→  SSD 2 TB      (60 배)
  InnoDB BP  : 128 MB ~ 64 GB ←→ 디스크 TB+ (10~10000 배)
  Redis      : 100 MB ~ 256 GB ←→ DB TB+  (10~10000 배)
  CDN edge   : 수 TB    ←→  origin PB     (수백 배)
  브라우저   : ~수백 MB ←→  웹 전체       (~∞)
  useMemo    : 1 슬롯  ←→  렌더 횟수      (∞)

  공통점: 캐시 크기 << 가능한 키 공간
       → 들어갈 수 없는 키가 *반드시* 있다
       → 가득 차면 *누군가는* 빠져야 한다
       → 누구를 뺄지 결정해야 한다
```

### 4문제 중 축출의 자리

```
캐시 = 4문제
  ① 지역성       — 무엇을 캐싱할 것인가
  ② 축출    ←── 가득 차면 누구를 뺄 것인가   (이 챕터)
  ③ 쓰기 정책   — 캐시에 쓴 값을 언제 원본에 반영
  ④ 무효화       — 원본이 바뀌면 캐시를 어떻게 버릴 것인가

축출의 본질:
  "이 키를 뺐을 때 *미래의 미스 비용*이 가장 작을 것"이라는
  *예측*에 베팅하는 행위
  → 미래는 알 수 없으므로, *과거*로 추정한다
  → 어떤 과거 신호(최근성/빈도/입장)를 쓸지가 정책의 정체
```

---

## 😱 잘못된 이해

### Before: 축출은 "메모리 부족" 시 발동되는 예외 상황이다

```c
// ❌ 잘못된 이해
// "캐시 잘 잡아놓으면 축출은 거의 안 일어난다.
//  축출은 예외 처리 같은 거다."

// ✅ 실제:
// 워크로드의 워킹 셋이 캐시 크기를 넘는 *순간*부터
// 축출은 모든 미스에 1:1로 발생한다.
// "miss → 새 키 적재 → 축출 1개" 가 정상 운영.
// CPU L1은 매 마이크로초마다 수천 번 축출한다.
// 축출은 예외가 아니라 *기본 동작*이다.
```

### Before: LRU만 알면 모든 캐시를 이해한 거다

```python
# ❌ 잘못된 이해
# "LRU = 캐시 축출의 정답.
#  OS도 LRU, DB도 LRU, Redis도 LRU, CPU도 LRU지?"

# ✅ 실제:
# 진짜 LRU는 *동시성*과 *비용* 때문에 거의 어디서도 정확히 구현되지 않는다.
#   - CPU L1: Tree-PLRU (의사-LRU, 트랜지스터 절약)
#   - Linux Page Cache: 2-list (active/inactive) — Clock 변형
#   - InnoDB Buffer Pool: young/old sublist — 5/8 + 3/8 분리 LRU
#   - Redis: 5개 키 샘플링 후 가장 오래된 것 (근사 LRU)
#   - CDN: LRU + TTL + admission control
# 모두 *LRU에서 출발*하지만 *제약*에 따라 변형되었다.
```

### Before: 무한 메모리만 있으면 축출 문제는 사라진다

```javascript
// ❌ 잘못된 이해
// "메모리가 충분히 크면 모두 캐싱하면 되니까 축출 안 해도 됨"

// ✅ 실제:
// 무한 캐시는 다음을 의미한다:
//   - lookup 비용이 캐시 크기에 따라 증가 (해시 충돌, 트리 깊이)
//   - 일관성 비용 증가 (모든 키를 무효화해야 함)
//   - GC/write 비용 증가 (디스크 swap-in)
//   - 워밍업 비용 증가 (cold miss가 영원히 따라옴)
// 또 "값이 stale"이 되는 키들이 영원히 남는다.
// 즉 무한 캐시는 캐시가 아니라 *복제 저장소*다.
// 캐시의 핵심 가치 = "선택적으로 *작게* 유지"이고,
// 그 핵심에는 항상 축출이 있다.
```

---

## ✨ 올바른 이해와 패턴

### After: 축출 정책 = "미래 접근 분포에 대한 가정"

```
LRU      가정: "최근에 접근된 것이 곧 또 접근될 것이다"
              → 시간 지역성 + Zipf 분포에 강함
              → 스캔(한 번만 접근)에 약함

LFU      가정: "지금까지 자주 접근된 것이 앞으로도 자주 접근될 것이다"
              → 정상 상태에 강함
              → 워크로드 변화에 느림 (오래된 hot 키가 못 빠짐)

FIFO     가정: "들어온 순서대로 효용이 떨어진다"
              → 구현 싸지만 시간 지역성 무시 → 거의 항상 LRU에게 짐

Clock    가정: "LRU의 *순서 정보*까지는 필요 없고,
                '최근 한 번이라도 본 적 있는가' 정도면 충분"
              → 하드웨어/대규모에서 LRU의 락 경합 회피

ARC      가정: "워크로드가 시간 지역성 강할 수도, 빈도 강할 수도 있으니
                둘 다 추적하고 자가 적응"
              → 실측에서 LRU 압도, 그러나 메타데이터 많음

TinyLFU  가정: "축출 전에 *입장*을 거르자.
                count-min sketch로 빈도 추정, 새 키가 기존 키보다
                자주 접근될 것 같을 때만 입장 허용"
              → 스캔 내성 (one-hit wonder 차단)
```

### After: Belady의 OPT — 닿을 수 없는 상한

```
Belady's Algorithm (OPT, 1966):
  "앞으로 가장 늦게 접근될 키를 축출한다"
  → 미래를 안다면 *증명 가능한 최적*
  → 미래를 모르므로 *현실에서 구현 불가*

OPT는 "기준선":
  실제 알고리즘은 모두 OPT보다 미스율이 높다
  → "OPT에서 얼마나 멀리 있는가"가 알고리즘의 성능 척도

실험적 결과 (Megiddo & Modha, ARC 논문):
  Web 워크로드 캐시 크기 16K:
    LRU      미스율  50.0%
    2Q       미스율  47.2%
    LRU-2    미스율  47.0%
    ARC      미스율  46.3%
    OPT      미스율  37.5%   ← 닿을 수 없는 하한

  → 좋은 알고리즘도 OPT에서 ~10%p 떨어져 있다
```

### After: 축출의 보편 구조

```
모든 캐시의 축출 코드는 본질적으로 다음 구조:

  on_miss(key):
    if cache.is_full():
      victim = pick_victim()      ← 정책의 정체
      evict(victim)               ← 축출 (필요시 dirty면 write-back)
    cache.insert(key, value)

  on_hit(key):
    update_metadata(key)          ← 정책의 통계 갱신 (LRU면 head로 이동)

  pick_victim()의 구현이 정책마다 다를 뿐
  나머지 골격은 전 레이어 공통
```

---

## 🔬 레이어 가로지르기 — 같은 문제, 다른 답

### 6레이어의 축출 정책 한눈에

```
레이어               용량       정책                  희생자 선정의 신호
────────────────────────────────────────────────────────────────────
CPU L1 (8-way)     32 KB    Tree-PLRU (의사 LRU)   7비트 트리 (way당 하나)
CPU L3             ~32 MB    BIP / SRRIP            re-reference 예측
OS Page Cache       (DRAM)    2-list Clock           active/inactive 이동
InnoDB Buffer Pool  ~GB       young/old sublist LRU  midpoint insertion
Redis (LRU 정책)    ~100GB    근사 LRU (샘플링)      5개 샘플 중 가장 오래된 것
Redis (LFU 정책)    ~100GB    log counter + decay    빈도 카운터
CDN edge            TB        LRU + TTL + admission  size-aware, TinyLFU 변형
HTTP 브라우저       수백 MB    LRU + age + quota      origin별 quota
useMemo             1 슬롯    overwrite              직전 deps만 보관
React.memo          N (props) shallow compare        의존성 변경 시 폐기
JIT code cache      MB        LFU + age              덜 쓰인 코드 폐기
```

### 왜 같은 LRU가 이렇게 다른 모양인가

```
제약 차이가 정책 모양을 결정:

  CPU L1: 1 cycle 안에 끝나야 함 → 진짜 LRU 못 씀 (트리 PLRU)
  OS Page Cache: 페이지당 4KB, 수백만 페이지 → 락 경합 회피 (Clock)
  InnoDB BP: 큰 테이블 스캔이 핫 페이지 밀어내면 안 됨 (young/old 분리)
  Redis: 단일 스레드 + 메모리 빠듯 → 정확한 LRU 메타데이터 못 둠 (샘플링)
  CDN: 캐시 크기 vs 객체 크기 차이 6자릿수 → size-aware admission 필요
  useMemo: 컴포넌트당 캐시 크기가 *1*이라는 극단적 제약

→ 같은 "LRU"라는 단어가 6개의 *완전히 다른* 구현이 된다
```

### 실제 코드/문서 인용 비교

```c
// 1) Linux 커널 mm/swap.c — 2-list 변형
//    페이지가 처음 접근될 때: inactive list 진입
//    두 번째 접근될 때만:    active list 승격
//    → "한 번 본 것"과 "여러 번 본 것"을 분리 추적

// 2) MySQL InnoDB — buf/buf0lru.cc
//    SET GLOBAL innodb_old_blocks_pct = 37;  // old sublist 비율
//    SET GLOBAL innodb_old_blocks_time = 1000; // ms — 승격 임계
//    → 새 페이지는 old sublist 진입, 일정 시간 후 재접근되어야 young 승격

// 3) Redis — config
//    CONFIG SET maxmemory-policy allkeys-lru
//    CONFIG SET maxmemory-samples 5     // 샘플링 크기
//    → 정확한 LRU 아닌 *5개 중 가장 오래된 것* 축출

// 4) Nginx CDN — proxy_cache_path
//    proxy_cache_path /var/cache levels=1:2
//                     keys_zone=mycache:10m
//                     max_size=10g inactive=60m;
//    → LRU + inactive 임계 (60분 미접근 시 강제 만료)

// 5) React useMemo — 컴포넌트별 1슬롯
//    const v = useMemo(() => expensive(a,b), [a,b]);
//    → deps 바뀌면 직전 값 *덮어쓰기* (축출 = 덮어쓰기와 동치)
```

---

## 💻 실험으로 확인하기

### 실험 1: 워킹 셋이 캐시를 넘는 순간 — *cliff* 관찰

```c
// gcc -O2 cliff.c -o cliff && ./cliff
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

int main() {
    for (size_t kb = 16; kb <= 65536; kb *= 2) {
        size_t n = kb * 1024 / sizeof(int);
        int *a = malloc(n * sizeof(int));
        for (size_t i = 0; i < n; i++) a[i] = i;

        struct timespec t0, t1;
        clock_gettime(CLOCK_MONOTONIC, &t0);
        volatile long sum = 0;
        for (int rep = 0; rep < 100; rep++) {
            for (size_t i = 0; i < n; i++) sum += a[i];
        }
        clock_gettime(CLOCK_MONOTONIC, &t1);
        double ns_per_op = (t1.tv_sec - t0.tv_sec)*1e9 +
                           (t1.tv_nsec - t0.tv_nsec);
        ns_per_op /= (100.0 * n);
        printf("size %6zuKB  %.2f ns/access\n", kb, ns_per_op);
        free(a);
    }
}
```

예상 결과:

```
size     16KB   0.30 ns/access   ← L1 hit
size     64KB   0.45 ns/access   ← L1 miss, L2 hit (cliff)
size    512KB   1.10 ns/access   ← L2 miss, L3 hit (cliff)
size  32768KB   8.50 ns/access   ← L3 miss, DRAM (cliff)

→ 캐시 크기를 넘는 순간 축출이 일어나기 시작 = cliff
→ 이 cliff의 *위치*가 캐시 크기, *기울기*가 정책 품질
```

### 실험 2: Redis의 축출 카운터 관찰

```bash
# 작은 maxmemory로 일부러 축출 유도
redis-cli CONFIG SET maxmemory 10mb
redis-cli CONFIG SET maxmemory-policy allkeys-lru

# 1MB 짜리 키 20개 삽입 (10mb 초과)
for i in $(seq 1 20); do
  redis-cli SET key:$i "$(head -c 1M < /dev/urandom | base64)" > /dev/null
done

# 축출된 키 수 확인
redis-cli INFO stats | grep -E 'keyspace|evicted'
# evicted_keys: 11    ← 절반 가까이 축출됨
# expired_keys: 0
# keyspace_hits / keyspace_misses 도 함께 관찰
```

### 실험 3: InnoDB young/old 비율 확인

```sql
-- 현재 정책 확인
SHOW VARIABLES LIKE 'innodb_old_blocks%';
-- innodb_old_blocks_pct  = 37     (old 비율 37%)
-- innodb_old_blocks_time = 1000   (1초 안 재접근이면 young 승격 안 함)

-- 실제 buffer pool에서 young/old 페이지 비율
SELECT
  PAGE_TYPE,
  COUNT(*) AS pages
FROM information_schema.INNODB_BUFFER_PAGE
GROUP BY PAGE_TYPE
ORDER BY pages DESC;

-- 스캔 쿼리 실행 후 hit rate 변화
SHOW ENGINE INNODB STATUS\G
-- Buffer pool hit rate XXXX / 1000
-- 큰 테이블 스캔 직후 hit rate가 떨어지지 않으면
-- young/old 분리 LRU가 잘 작동 중
```

### 실험 4: CDN 축출 — HTTP X-Cache 헤더로 추적

```bash
# 1) 캐시 키 1만 개를 한 번씩 요청 (캐시 채우기)
for i in $(seq 1 10000); do
  curl -s -o /dev/null https://cdn.example.com/asset/$i.png
done

# 2) 이미 캐싱된 첫 번째 객체가 살아있는지 확인
curl -sI https://cdn.example.com/asset/1.png | grep -i x-cache
# X-Cache: MISS   ← 1번 객체가 *축출되었음*

# 3) 또 다른 신호 — Age 헤더
curl -sI https://cdn.example.com/asset/1.png | grep -i age
# Age: 0  ← origin에서 다시 가져옴

→ CDN도 결국 LRU + TTL — 캐시 크기 한계에서 축출됨
```

---

## 📊 측정

### "축출이 얼마나 일어나는가"의 6레이어 측정

```
레이어             측정 명령                              관심 메트릭
────────────────────────────────────────────────────────────────
CPU L1            perf stat -e L1-dcache-load-misses     미스율
CPU LLC           perf stat -e LLC-load-misses          LLC 미스율
OS Page Cache     vmstat 1 (si/so 컬럼)                 swap-in/out
                   /proc/vmstat pgmajfault                major page fault
InnoDB BP         SHOW ENGINE INNODB STATUS              hit rate / 1000
                   information_schema.INNODB_BUFFER_POOL_STATS
Redis             INFO stats | grep evicted_keys         축출된 키 수
                   INFO stats | grep keyspace_hits|misses 히트율
HTTP/CDN          curl -I → X-Cache, Age 헤더            HIT/MISS 분포
                   nginx access log $upstream_cache_status
useMemo (React)   React DevTools Profiler "why-did-render" 재계산 횟수
```

### 같은 워크로드, 6레이어 축출 카운터 (예시)

```
워크로드: 1 GB 파일을 *처음부터 끝까지* 순차 읽기 1회
         (모든 캐시 크기 < 1 GB)

레이어              축출 수            왜
─────────────────────────────────────────────────────────
CPU L1 (32 KB)     16,000,000        매 64B 캐시라인 입장 시 1축출
CPU L3 (32 MB)     32,000            매 32MB 워킹셋 초과 시
Page Cache (free)  250,000 페이지    free 부족하면 inactive 축출
InnoDB BP (해당없음 — 파일읽기) -      DB가 아니면 N/A
Redis (해당없음) -                    캐시되지 않음
CDN (캐싱 가능)    0 (단일 객체)      축출 안 일어남, MISS 후 채워짐
useMemo (해당없음) -                  앱 레벨에서 캐시 안 함
```

### 좋은 축출 정책의 신호

```
좋은 정책:
  히트율 > 80%
  축출률 ≒ 미스율 × (가득 찬 비율)
  운영 중 정책 변경 시 안정적 적응

나쁜 신호:
  히트율 < 50% → 워킹셋 > 캐시 크기 (정책 문제 아님, 크기 문제)
  축출률 >> 미스율 → 핫 키가 반복적으로 축출됨 (정책 부적합)
  hit rate가 진동 → thrashing (정책이 워크로드와 안 맞음)
```

---

## 🤔 트레이드오프

### 정책의 4축

```
정확도 (오라클 OPT와 얼마나 가까운가)
  ARC > LFU > LRU > Clock > FIFO > Random
  단, 워크로드별로 순서가 *완전히 뒤집힐 수* 있음

비용 (per access overhead)
  Random < FIFO < Clock < LRU < LFU < ARC
  CPU 캐시는 정확도 < 비용 (cycle 예산)
  Redis는 정확도 ≒ 비용 (메모리 예산)

동시성 친화성 (락 경합)
  Random ≒ Clock < (샘플링 LRU) < (정확 LRU)
  멀티코어/분산 환경일수록 정확 LRU 회피

자가 적응성 (워크로드 변화에 적응)
  ARC > 2Q ≒ TinyLFU > LRU > LFU > FIFO
  운영자가 튜닝 안 해도 되는지 여부
```

### 한 시스템의 정답이 다른 시스템의 오답인 이유

```
"Redis의 LFU가 좋다면 CPU L1도 LFU 써야 하지 않나?"
  → ❌
  → CPU L1은 1 cycle 안에 끝나야 함. LFU 카운터 갱신은 불가능.
  → 트랜지스터 예산이 정확도보다 우선.

"CPU의 Tree-PLRU가 좋다면 Redis도 그걸 써야 하지 않나?"
  → ❌
  → Redis는 *분산*된 100만 키를 다룸. 트리 PLRU의 way 개념이 없음.
  → 메타데이터 1B/키 × 100만 = 1MB도 단일 스레드에선 부담.
  → "5개 샘플링"이 더 합리적.

"CDN의 TinyLFU가 좋다면 OS Page Cache도 그걸 써야 하지 않나?"
  → △
  → 가능하지만 Linux는 *이미* 워킹중인 2-list가 안정적이고
    커널 변경 비용이 높음.
  → 알고리즘 적합성 외에도 *기존 시스템과의 호환성*이 정책 결정에 작용.
```

---

## 📌 핵심 정리

```
축출은 캐시의 *기본 동작*
  유한 캐시 + 무한 키 공간 = 매 미스마다 축출
  CPU L1은 마이크로초당 수천 번 축출 중
  "축출은 예외"가 아니라 "축출이 정상"

정책 = 미래 분포에 대한 가정
  LRU: 시간 지역성
  LFU: 정상 빈도
  ARC: 적응형 (LRU+LFU)
  TinyLFU: 입장 admission control
  Clock: LRU의 락 회피 근사
  Tree-PLRU: 하드웨어 비용 회피 근사

같은 LRU가 6레이어에서 다르게 보이는 이유
  CPU L1   : 트랜지스터 예산  → Tree-PLRU
  Page Cache: 락 경합 회피     → 2-list Clock
  InnoDB BP : 스캔 내성        → young/old sublist
  Redis    : 메타데이터 절약  → 5개 샘플링
  CDN      : 크기 + 입장 제어 → TinyLFU 변형
  useMemo  : 슬롯 1개          → 덮어쓰기

축출 정책 선택의 결정 트리
  CPU 1 cycle?       → Tree-PLRU
  대규모 동시성?     → 샘플링/Clock
  스캔 내성 필요?    → 2Q, ARC, TinyLFU
  안정 빈도 분포?    → LFU
  운영자 튜닝 회피?  → ARC

OPT는 닿을 수 없는 상한
  알고리즘 성능 = "OPT에서 얼마나 떨어졌는가"
  실측 ~10%p 떨어진 것도 "좋은" 알고리즘

다음 문서 예고
  02 → LRU 자체의 정확한 구현과 비용
  03 → Clock — LRU의 락 회피 근사
  04 → LFU/ARC/2Q/TinyLFU — LRU의 약점 극복
  05 → CPU의 의사-LRU — 트랜지스터가 알고리즘을 결정
  06 → 6레이어 매핑 표 (이 챕터 종합)
```

---

## 🤔 생각해볼 문제

**Q1.** Redis는 maxmemory 설정 시 "정확한 LRU"가 아니라 "샘플링 LRU"를 쓴다. maxmemory-samples를 5에서 100으로 늘리면 어떤 트레이드오프가 발생하는가? 100이 5보다 *항상* 좋지 않은 이유를 설명하라.

**Q2.** "캐시 크기를 두 배로 늘리면 히트율이 두 배가 되어야 하지 않나?"라는 직관은 어떤 워크로드에서 맞고, 어떤 워크로드에서 깨지는가?

**Q3.** CPU L1 캐시가 32KB라는 사실은 "축출은 항상 일어난다"를 보장한다. 그런데 매 작업마다 축출이 일어남에도 평균 접근 시간은 ~1ns로 유지된다. 이 *역설*은 어떻게 가능한가?

> 💡 **해설**
>
> **Q1.** 샘플링 크기를 늘리면 "선택된 5개 중 가장 오래된 것"이 진짜 LRU에 더 가까워진다 — 즉 *정확도*가 오른다. 그러나 비용도 함께 오른다. (1) 매 축출 결정에 100개 키의 메타데이터를 읽음 → 단일 스레드 Redis에서는 명령어 처리 지연이 증가 → p99 latency가 악화. (2) 100개 샘플의 idle time을 모두 비교하는 코드 자체가 캐시 미스를 일으킴 (Redis 본인 프로세스의 L1/L2 미스). (3) 워크로드가 *균등 분포*에 가까우면 어차피 어떤 키를 빼도 비슷하므로 100개 샘플의 추가 정확도가 거의 안 나옴 — 비용만 늘어남. Redis 기본값 5는 "샘플 5개에서 가장 오래된 키를 뺀다 + history 1개를 다음 결정까지 보존"의 조합으로, OPT에 비해 약 5%p 떨어진 수준이지만 매 축출이 O(상수). 100을 쓰는 게 정당화되는 경우는 극도로 핫한 작은 키 집합과 매우 콜드한 거대 집합이 *공존*하고, p99 latency가 덜 중요한 워크로드. 일반 웹/모바일 캐시는 5~10이 sweet spot.
>
> **Q2.** 워크로드가 *지수 분포(Zipf)*일 때는 깨진다. 상위 1%가 트래픽 80%를 차지하는 분포라면, 캐시가 워킹셋 상위 1%만 담을 정도로 작아도 히트율 80%. 캐시를 두 배로 늘려서 상위 2%를 담아도 히트율은 ~85%로 조금만 오른다. *수확체감*이다. 반대로 *균등 분포*(예: 분석 쿼리, 콜드 스토리지 스캔)에서는 캐시 크기가 워킹셋의 90%가 되어도 히트율이 90%고, 100%면 100%로 *선형* 증가. 또 워킹셋이 캐시 크기 *근처*에서 cliff가 일어남. 즉 "두 배 늘리면 두 배" 직관은 *균등 분포 + 캐시가 워킹셋보다 작은* 좁은 영역에서만 맞는다. 실제 웹/DB 워크로드는 Zipf가 많아 캐시 *크기 증가의 수익률*은 빠르게 떨어지고, 캐시 크기보다 *정책 품질*과 *워크로드 변화 대응*이 히트율에 더 큰 영향을 미친다.
>
> **Q3.** 답은 "축출 비용 ≠ 미스 비용"에 있다. (1) CPU L1의 축출은 단지 *way 안의 라인을 새 라인으로 덮어쓰는* 동작이고, 트리 PLRU 비트를 토글하는 것 외에 *추가 비용이 거의 0*이다 — 캐시라인 적재와 같은 사이클 안에 끝난다. (2) 평균 접근 시간 = (히트율 × 히트 시간) + (미스율 × 미스 시간). 코드의 시간 지역성이 좋으면 미스율 < 5%, 히트 시간 ~1ns, 미스 시간 ~100ns → 평균 ~6ns. (3) 더 중요한 건 *측정 시점*. ns/access가 평균이고, 미스는 *블록 단위로 묶여서* prefetcher가 다음 라인을 미리 가져오면서 hot 루프 안에서는 미스가 *분산*되어 보이지 않는다. (4) 즉 축출은 매 사이클 일어나지만 *축출 자체의 비용은 0*이고, *축출 결정의 정확도*만 평균 접근 시간에 영향을 준다. Tree-PLRU의 의의는 "결정 정확도를 *큰* 트랜지스터 비용 없이* 유지"하는 것이다. 이 통찰은 다음 문서들에서 "정책 자체의 비용" vs "정책 정확도의 효과"를 구분하는 기준이 된다.

---

<div align="center">

**[다음: LRU ➡️](./02-lru.md)**

</div>
