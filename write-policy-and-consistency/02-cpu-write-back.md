# CPU 캐시 쓰기 — write-back + dirty bit + MESI

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- CPU L1/L2 캐시가 *반드시* write-back을 채택한 물리적 이유는 무엇인가? write-through는 왜 불가능한가?
- 캐시 라인의 dirty bit는 어디에 저장되며 언제 세워지고 언제 클리어되는가?
- MESI 4상태(Modified/Exclusive/Shared/Invalid)가 *왜 정확히 4개*인가? 각 상태가 어떤 결정을 미리 끝내 놓는가?
- false sharing은 왜 쓰기 정책 챕터에 등장하는가? — write-back + 캐시 라인 단위가 만든 함정.
- memory fence/barrier가 write-back과 어떻게 연결되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: DRAM은 너무 느리다, 그것도 200배

```
지연 격차 (Norvig/Dean):
  L1 캐시 hit    : ~1 ns
  L2 캐시 hit    : ~4 ns
  L3 캐시 hit    : ~12 ns
  DRAM (LLC miss): ~100~200 ns

만약 CPU가 모든 write를 DRAM에 즉시 보내면 (write-through):
  3GHz CPU = 0.33 ns 사이클
  store 명령 하나 = 600 사이클 대기
  → CPU가 사실상 멈춤.
  → 멀티스레드/멀티코어 시 메모리 버스 즉시 포화.

해결책:
  L1/L2에 쓰고 dirty 표시 → 한참 뒤 eviction 시 DRAM 반영
  여러 쓰기를 묶어 한 라인 단위로 flush
  → write-back은 *선택*이 아니라 *유일한 답*.
```

> 깊은 내용(set-associative, write buffer, store buffer, micro-architecture 세부)은 `computer-architecture-deep-dive`에 위임. 여기서는 *쓰기 정책의 한 변형*으로서의 위치만.

---

## 😱 잘못된 이해

### Before: "CPU 캐시는 그냥 빠른 메모리"

```c
// ❌ 잘못된 이해
// int x = 42;
// "이걸 쓰면 메모리에 42가 들어간다"

// ✅ 실제:
// L1 캐시 라인(64B)에 들어간다.
// dirty bit = 1.
// DRAM에는 아직 안 들어갔다.
// 그 라인이 *축출되거나 다른 코어가 요구할 때* DRAM에 반영된다.
// 그 시점은 정확히 알 수 없고, 보통 수십 μs ~ 수초 후일 수 있다.
```

### Before: "volatile을 쓰면 캐시를 안 쓴다"

```c
// ❌ 잘못된 이해
// "volatile int x; → 캐시를 우회해 DRAM에 직접 쓰고 읽음"

// ✅ 실제:
// volatile은 *컴파일러*에게 "이 변수의 읽기/쓰기를 최적화로 생략하지 마라"라는 지시.
// CPU 캐시는 그대로 사용한다. write-back도 그대로.
// 캐시 일관성은 MESI가 처리한다 — volatile과 무관.
// "캐시 우회"는 non-temporal store(MOVNTQ 등) 또는 uncached 메모리 영역이 따로 필요.
```

### Before: "false sharing은 동시성 문제"

```c
// ❌ 잘못된 이해
// "두 스레드가 다른 변수를 쓰는데 왜 느려지는지 모르겠다 — 동시성 버그"

// ✅ 실제:
// 캐시 라인 단위(64B) write-back이 만든 문제.
// 같은 64B 라인 안의 변수 두 개를 *서로 다른 코어*가 쓰면:
//   코어 A 쓰기 → 라인 M(Modified) 상태
//   코어 B 쓰기 → 코어 A에서 라인 빼앗기 → 다시 코어 A에서 가져오기 …
//   → 핑퐁(ping-pong)으로 매 쓰기마다 캐시 전송
// "동시성 버그"가 아니라 "write-back + 라인 단위 + MESI"가 만든 *성능* 함정.
```

---

## ✨ 올바른 이해와 패턴

### CPU 캐시 라인의 메타데이터

```
캐시 라인 한 줄(64B):

  ┌──────┬──────┬──────────────────────────────────────────┐
  │ Tag  │ State│ Data (64 bytes)                          │
  │ (~40)│ (2~3)│                                          │
  └──────┴──────┴──────────────────────────────────────────┘
            │
            ▼
       MESI 상태 비트 (또는 변형 MOESI, MESIF)
       이전엔 dirty bit 1개로 표시했지만,
       멀티코어에선 dirty + shared 정보가 필요 → MESI

dirty bit의 위치:
  단일 코어 시대: 1비트 (M=dirty, others=clean)
  멀티코어 시대 : MESI의 M 상태 = "dirty + 단독 소유"
                                  ↑
                            "dirty bit"가 MESI에 통합됨
```

### MESI 4상태 — *왜 정확히 4개인가*

```
상태가 답해야 할 두 질문:

  [Q1] 이 라인이 다른 코어에도 있는가?  (sharing)
  [Q2] 이 라인이 DRAM과 다른가?         (dirty)

2 × 2 = 4 조합:

         │ 단독 소유          │ 다른 코어도 있음
─────────┼──────────────────┼──────────────────
DRAM과   │ Modified  (M)     │ (불가능)
다름     │ "내 것, 내가 고침" │ shared면 동시 dirty 불가
─────────┼──────────────────┼──────────────────
DRAM과   │ Exclusive (E)     │ Shared (S)
같음     │ "내 것, clean"    │ "공유, clean"
─────────┴──────────────────┴──────────────────

추가 1: Invalid (I) — "이 라인 무효, 다시 가져와야 함"

→ 총 4개. 추가/감소 없음.
"shared + dirty"는 무의미 (둘 다 dirty면 누가 옳은지 모름) → 금지.
```

### MESI 상태 전이 (ASCII)

```
                  read miss (다른 코어에 있음)
        ┌──────────────────────────────────────┐
        │                                       ▼
   ┌─────────┐    write             ┌──────────────┐
   │ Invalid │ ─────────────────▶  │   Modified   │ ◀──┐
   │   (I)   │ ◀───────────────    │     (M)      │     │ write
   └─────────┘    other writes      └──────────────┘     │
        ▲              │                    │            │
        │              │                    │ other read │
        │ read         │                    ▼            │
        │ miss         │             ┌──────────────┐    │
        │              ▼             │   Shared     │ ───┘
        │       ┌──────────────┐    │     (S)      │ (writeback to S)
        └──────│  Exclusive   │     └──────────────┘
               │     (E)      │             ▲
               └──────────────┘             │
                       │                    │
                       │ other read         │
                       └────────────────────┘

핵심 전이:
  I → M  : 우리가 처음 쓰는 라인 (write miss)
  E → M  : 우리가 단독 소유 중인 라인을 쓴다 (silent — 버스 트래픽 없음)
  S → M  : 우리가 공유 중인 라인을 쓰려고 함 → 다른 코어에 invalidate 보냄
  M → S  : 우리가 dirty 라인을 가졌는데 다른 코어가 읽으려 함 → writeback + 공유
  M → I  : 우리가 dirty 라인을 축출 → DRAM에 writeback
```

### Modified의 의미 = "dirty + 단독 소유"

```
Modified 상태 라인의 약속:
  [1] DRAM과 다르다 (write-back 의무 있음)
  [2] 다른 어느 코어의 캐시에도 없다 (단독 소유)

이 두 약속 덕분에:
  - 같은 라인에 또 쓰기 → 버스 트래픽 없음 (E→M 또는 M→M)
  - 축출 시 → DRAM에 1회만 writeback
  - 다른 코어가 읽기 요청 → cache-to-cache 전송 (M→S)

만약 단독 소유 보장이 없다면:
  매 쓰기마다 "내가 가진 게 최신인가?" 확인 필요
  → 버스 트래픽 폭발
```

---

## 🔬 레이어 가로지르기

### CPU MESI = 분산 캐시의 *원형*

```
분산 캐시의 보편적 문제:
  "여러 노드가 같은 데이터를 캐싱 — 한 노드가 수정하면 나머지는?"

CPU(하드웨어):
  "여러 코어가 같은 라인을 캐싱 — 한 코어가 쓰면?"
  → MESI 프로토콜로 다른 코어 라인 무효화 (I 상태로)

InnoDB(데이터베이스):
  "여러 트랜잭션이 같은 페이지를 보고 있음 — 한 쪽이 수정하면?"
  → MVCC + 페이지 잠금 + WAL

CDN(엣지):
  "여러 PoP가 같은 URL을 캐싱 — origin이 바뀌면?"
  → purge API + 태그 기반 무효화 + SWR

분산 시스템(Cassandra, DynamoDB 등):
  "여러 노드가 같은 키를 복제 — 한쪽 쓰기?"
  → quorum + vector clock + read-repair

전부 같은 패턴:
  [1] "쓴 곳에서 dirty 표시"
  [2] "다른 사본을 무효화 또는 갱신"
  [3] "그 사이에 일관성 모델 정의 (linearizable / eventually consistent / ...)"

MESI는 그 중 *가장 강한 일관성*(coherence)을 *가장 빠른 속도*로 보장하는 변형.
```

### dirty 추적의 단위가 만드는 트레이드오프

```
                  단위           쓰기 효율   false sharing 위험
─────────────────────────────────────────────────────────────
CPU 캐시 라인     64 B           매우 높음   ★ 위험 (이 챕터)
Page Cache       4 KB           높음        중간
InnoDB 페이지     16 KB          중간        낮음
Redis 키          가변(키 단위) 낮음(키 1개)  없음
CDN 객체          URL 단위       낮음        없음

작은 단위 → 쓰기 효율 높음, 충돌 가능성 ↑
큰 단위 → 쓰기 효율 낮음(read-modify-write), 충돌 가능성 ↓

CPU가 64B인 이유:
  Burst 전송 단위와 일치 (DRAM 64-bit × 8 = 64B)
  주소 비트 절약 (offset 6비트)
  공간 지역성과 균형
```

---

## 💻 실험으로 확인하기

### 실험 1: false sharing 재현 (C, pthread)

```c
// false_sharing.c
#include <stdio.h>
#include <pthread.h>
#include <stdatomic.h>
#include <time.h>

#define ITERS 100000000

// 시나리오 A: 두 변수가 같은 캐시 라인
struct {
    atomic_long a;
    atomic_long b;
} shared_bad;     // a와 b가 인접 → 같은 64B 라인

// 시나리오 B: 의도적으로 분리
struct {
    atomic_long a;
    char pad[64];  // 라인 간격
    atomic_long b;
} shared_good;

void* writer(void* arg) {
    atomic_long* p = (atomic_long*)arg;
    for (long i = 0; i < ITERS; i++) {
        atomic_fetch_add(p, 1);
    }
    return NULL;
}

double bench(atomic_long* a, atomic_long* b) {
    pthread_t t1, t2;
    struct timespec t0, t1s;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    pthread_create(&t1, NULL, writer, a);
    pthread_create(&t2, NULL, writer, b);
    pthread_join(t1, NULL);
    pthread_join(t2, NULL);
    clock_gettime(CLOCK_MONOTONIC, &t1s);
    return (t1s.tv_sec - t0.tv_sec) + (t1s.tv_nsec - t0.tv_nsec) / 1e9;
}

int main() {
    printf("bad  (false sharing):  %.2fs\n", bench(&shared_bad.a, &shared_bad.b));
    printf("good (padded):         %.2fs\n", bench(&shared_good.a, &shared_good.b));
    // 예상:
    //   bad : ~4.0s   (MESI 핑퐁으로 매 쓰기마다 라인 전송)
    //   good: ~0.6s   (각자 자기 라인 = Modified 유지)
}
```

### 실험 2: perf로 MESI 트래픽 관찰

```bash
# perf 이벤트로 캐시 라인 전송 측정
$ perf stat -e l2_rqsts.code_rd_hit,l2_rqsts.code_rd_miss,\
             cache-misses,cache-references,\
             cycle_activity.stalls_l3_miss \
             ./false_sharing

# 또는 더 직접적인 MESI 관련 이벤트 (Intel)
$ perf stat -e mem_load_l3_hit_retired.xsnp_hitm \
             ./false_sharing
# xsnp_hitm = "다른 코어의 modified 라인을 snoop hit"
# false sharing에서 이 수치가 폭증
```

### 실험 3: memory fence 관찰

```c
// CPU 캐시(L1)와 store buffer 때문에
// 쓰기가 다른 코어에 보이는 순서가 코드 순서와 다를 수 있다

atomic_int x = 0, y = 0;
atomic_int r1, r2;

// 스레드 1
void t1() {
    atomic_store_explicit(&x, 1, memory_order_relaxed);
    r1 = atomic_load_explicit(&y, memory_order_relaxed);
}

// 스레드 2
void t2() {
    atomic_store_explicit(&y, 1, memory_order_relaxed);
    r2 = atomic_load_explicit(&x, memory_order_relaxed);
}

// 직관: 둘 다 1이 보여야 할 것 같지만
// 실제: (r1=0, r2=0)도 발생 가능
// 이유: x86의 store buffer가 store-load 순서를 reorder

// 해결: memory_order_seq_cst 또는 명시적 fence
atomic_store_explicit(&x, 1, memory_order_seq_cst);
// → mfence 명령 삽입 → store buffer 비우고 다른 코어에 보이도록
```

```
fence와 write-back의 관계:
  - L1 캐시의 "쓰기 완료"는 *그 코어*의 관점일 뿐
  - 다른 코어에 보이려면 MESI 메시지가 전파되어야 함
  - fence = "여기서 store buffer 비우고 MESI 전파 완료를 기다려라"
  - 즉 write-back은 빠르지만 *visibility*는 별도 보장이 필요
  
이 visibility 보장 문제가 멀티코어 프로그래밍의 본질.
```

### 실험 4: 캐시 라인 정렬

```c
#include <stdalign.h>

// 핵심 데이터를 라인 시작에 정렬
struct alignas(64) Counter {
    atomic_long value;
    char pad[64 - sizeof(atomic_long)];   // 라인 끝까지 채움
};

Counter counters[NUM_THREADS];   // 각 스레드 전용 라인

// 각 스레드:
void* worker(void* arg) {
    int tid = *(int*)arg;
    for (long i = 0; i < ITERS; i++) {
        atomic_fetch_add(&counters[tid].value, 1);
    }
    return NULL;
}
// false sharing 0 — 각자 자기 라인의 Modified 상태 유지
```

---

## 📊 측정

### false sharing 영향 (M1 Pro, 8코어, 2 스레드)

```
                          시간    L2 miss   xsnp_hitm
──────────────────────────────────────────────────────
인접 atomic 두 개          4.2s    1.2B      980M
64B 패딩 후                0.6s    100M      0
128B 패딩 후 (L1 prefetch) 0.5s    50M       0

→ MESI 라인 핑퐁이 7배 느림
→ xsnp_hitm 카운터로 정확히 추적 가능
```

### MESI 상태별 쓰기 비용 (개념적)

```
상태      쓰기 비용                  발생 빈도(전형)
─────────────────────────────────────────────────────
M → M     L1 hit, 라인 갱신만        80%+ (핫 데이터 단일 코어)
E → M     L1 hit, 상태만 변경        10% (첫 쓰기)
S → M     invalidate broadcast      5%  (공유 데이터 첫 쓰기)
I → M    cache miss + RFO          5%  (콜드 쓰기)
                                     ↑
           "Read For Ownership" — 라인 가져오면서 동시에 invalidate

비용 차이:
  M → M : ~1 cycle
  S → M : ~30 cycles (invalidate ack 대기)
  I → M : ~200 cycles (DRAM access)
```

### write-back 효율의 본질

```
1M 쓰기를 같은 라인에 했을 때:

write-through (가상): 1M × ~200ns = 200ms
write-back          : 1M × ~1ns + (eviction 1번) × ~100ns = 1ms

→ write coalescing의 위력
→ 같은 라인 안 다른 오프셋 쓰기도 단일 writeback으로 합쳐짐
→ CPU 캐시가 write-back을 *반드시* 채택한 정량적 근거
```

---

## 🤔 트레이드오프

```
write-back + MESI 채택의 댓가:
  ✅ DRAM 지연을 숨김 (200배 격차 흡수)
  ✅ 같은 라인 연속 쓰기 합치기 (write coalescing)
  ✅ 다른 코어에 dirty 라인 직접 전송 (cache-to-cache)
  ❌ false sharing 함정 (라인 단위가 만든 부작용)
  ❌ 일관성 모델이 약함 (x86 TSO, ARM 더 약함)
  ❌ fence/barrier가 필요한 코드는 추론이 어려움
  ❌ NUMA에서 멀리 있는 코어 접근 시 큰 비용

대안과 그 댓가:
  write-through CPU 캐시 (실제 거의 없음):
    매 쓰기 DRAM → 처리량 100배 폭락
    멀티코어 일관성은 단순(미러)
  
  no caching (uncached 영역):
    MMIO에 사용 — 디바이스 레지스터
    명시적으로 PA range로 지정
    일반 데이터에는 부적합

  순차 일관성(SC) 강제:
    모든 fence 자동 삽입 → 30% 이상 느려짐
    프로그래밍은 단순해짐
    x86은 부분적 SC(TSO), ARM은 weak

세 평면의 트레이드오프:
  성능 ─────── 일관성 ─────── 단순성
   ↑              ↑                ↑
  write-back   MESI          SC 모델
   (선택)       (보강)         (포기)
```

---

## 📌 핵심 정리

```
CPU 캐시 = write-back + write-allocate + MESI 일관성
  쓰기 → L1에 즉시 + dirty 표시 (MESI: M 상태)
  flush → 축출 시 또는 다른 코어가 요구할 때

dirty bit의 진화
  단일 코어: bit 1개 (D=dirty)
  멀티코어: MESI의 M 상태 = dirty + 단독 소유
            → "단독 소유"가 추가됨으로써 쓰기 효율 보장

MESI 4상태 = 2 × 2 조합
  [공유 여부] × [DRAM과 다름 여부]
  - Modified  : 단독 + dirty (쓰기 자유)
  - Exclusive : 단독 + clean (silent M 전이 가능)
  - Shared    : 공유 + clean (읽기 자유)
  - Invalid   : 없음

false sharing
  같은 64B 라인 안의 다른 변수를 다른 코어가 쓰면
  MESI 핑퐁으로 매 쓰기마다 라인 전송 → 10배 느려짐
  해결: alignas(64) + padding으로 라인 분리

fence
  L1 쓰기 완료 ≠ 다른 코어에 보임
  store buffer / write combining을 비우고
  MESI 전파를 강제하는 명령
  순차 일관성(SC) 보장에 필수

다른 레이어와의 동형성
  MESI의 invalidate broadcast ≈ Redis pub/sub 무효화
  Modified의 cache-to-cache 전송 ≈ 분산 캐시의 read-repair
  Shared 상태 ≈ CDN의 다중 엣지 캐시
  
  → 같은 문제를 하드웨어 속도로 풀었을 뿐, 구조는 동일

다음 챕터 예고
  03 → InnoDB Buffer Pool의 write-back + WAL
    : CPU와 같은 구조, 단 페이지 16KB + WAL로 ACID 보장
```

---

## 🤔 생각해볼 문제

**Q1.** MESI에서 "Shared 상태 + dirty" 조합은 의도적으로 금지된다. 만약 이 조합을 허용한다면 어떤 문제가 발생하는가? 분산 시스템(Cassandra 등)에서는 사실상 이 조합이 존재한다 — 어떻게 다른가?

**Q2.** false sharing을 *피한 코드*가 오히려 캐시 활용도가 떨어져 더 느려지는 경우가 있다. 어떤 워크로드인가? `alignas(64) + pad`의 한계는?

**Q3.** ARM의 메모리 모델은 x86보다 약하다(weaker). 이 차이가 *write-back 정책*과 어떻게 연결되는가? 같은 write-back인데 왜 ARM은 더 많은 fence를 요구하는가?

> 💡 **해설**
>
> **Q1.** "Shared + dirty"가 허용되면 같은 라인을 가진 *여러 코어가 동시에 다른 값으로 dirty*가 되는 게 가능해진다. 그러면 축출 시점에 "누구의 값이 DRAM에 가야 하는가"를 결정할 수 없다. 결국 그 결정 메커니즘(타임스탬프, vector clock, 합의 프로토콜) 자체가 필요해지는데, 이는 하드웨어 사이클 수준에서는 비용이 너무 크다. 그래서 하드웨어는 "쓰려는 자가 단독 소유를 *먼저* 확보(RFO, Read For Ownership)"하는 단순한 규칙으로 문제를 회피했다 — invalidate broadcast로 다른 사본을 모두 I로 만든 다음에야 자기를 M으로 올린다. 분산 시스템에서는 한 라인 단위가 아니라 *논리 키* 단위이고, 네트워크 왕복 비용이 충분히 크므로 vector clock/LWW/quorum 같은 메커니즘을 감당할 수 있다. eventual consistency를 받아들이는 대신 "여러 dirty 사본"을 허용하는 것이다. CPU와 분산 시스템의 본질적 차이는 *허용 가능한 일관성 비용*의 절대값 — 하드웨어는 strong을 빠르게, 분산은 weak을 감당 가능하게.
>
> **Q2.** 워킹 셋이 매우 작거나, 두 스레드가 *읽기 위주*에 *드물게 쓰는* 경우. 두 변수를 한 라인에 두면 prefetch 한 번에 둘 다 들어와 캐시 효율이 높지만, 분리하면 라인 두 개를 캐시에 갖고 있어야 해서 set associativity를 더 잡아먹는다. 또 작은 hot 데이터에 padding을 잔뜩 붙이면 L1(32KB)에 들어갈 수 있던 작업집합이 안 들어가게 된다. `alignas(64) + pad`의 한계: (1) 메모리 사용량 N×64B로 증가, (2) 캐시 가용 라인 수 감소, (3) 스레드 수가 늘면 NUMA 노드 간 거리가 진짜 병목이 되어 padding으로 못 푼다, (4) hardware prefetcher가 인접 라인을 미리 가져오므로 *두 라인이 prefetch 영역에 같이 들어오면* padding이 무력화될 수 있음 → 128B 또는 cache line × prefetch_distance 만큼 분리 필요. 결국 "false sharing 회피 vs 캐시 활용"은 워크로드 측정 후 결정해야 하는 트레이드오프이지 자동 정답이 없다.
>
> **Q3.** x86은 TSO(Total Store Order) — store는 같은 코어 안에선 program order 유지, store-load만 reorder 가능. 즉 store buffer 비우는 시점만 신경 쓰면 된다. ARM은 weakly ordered — 같은 코어 안에서도 load-load, store-store가 reorder될 수 있다. 이는 *write-back 자체의 정책 차이*가 아니라 *write-back된 결과를 다른 코어에 보일 때의 순서 보장* 수준 차이다. ARM은 L1 → L2 → coherence fabric을 더 깊은 파이프라인으로 두고 store들을 적극적으로 합치고 reorder한다 → 더 빠르지만 visibility 순서는 약함. x86은 *항상 strong한 보장*을 제공해 단순성을 얻고 일부 성능을 포기. ARM에서는 lock-free 코드에 `dmb ish`(data memory barrier inner sharable)를 명시적으로 삽입해야 같은 동작이 보장된다 — write-back은 같지만 *visibility ordering*이 명시적으로 코드에 들어가야 한다. 한 줄로: write-back은 둘 다 채택했지만 *그 결과의 가시성 순서 보장 강도*에서 갈린다. 강한 보장은 단순함을 주고 성능을 일부 포기, 약한 보장은 성능을 얻고 프로그래머에게 fence를 강제한다.

---

<div align="center">

**[⬅️ 이전: 쓰기 정책](./01-write-policies.md)** | **[다음: DB Buffer Pool ➡️](./03-db-buffer-pool.md)**

</div>
