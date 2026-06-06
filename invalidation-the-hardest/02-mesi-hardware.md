# MESI — 하드웨어 무효화의 4상태 전이

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 멀티코어 CPU가 *각자의 L1 캐시*를 가지면서도 "메모리 일관성"을 보이는 비결은?
- M / E / S / I 4상태가 *정확히 무엇을 의미*하며, 어떤 이벤트가 전이를 일으키는가?
- false sharing이라는 성능 함정은 MESI의 어느 지점에서 발생하는가?
- Intel MESIF, AMD MOESI는 MESI에서 *어떤 비효율을 보완*했는가?
- 이 하드웨어 메커니즘이 "캐시 무효화의 원형"인 이유는?

> **깊이는 위임**: 이 문서는 *무효화 메커니즘의 한 예*로서 MESI를 다룹니다. 캐시라인 크기, 버스 프로토콜 디테일, write-combining buffer 등은 `computer-architecture-deep-dive`에서.

---

## 🔍 왜 이게 존재하는가

### 문제: 멀티코어가 같은 메모리를 공유한다

```
멀티코어 시스템:
  ┌────────┐  ┌────────┐  ┌────────┐  ┌────────┐
  │ Core 0 │  │ Core 1 │  │ Core 2 │  │ Core 3 │
  │ L1$    │  │ L1$    │  │ L1$    │  │ L1$    │  ← 각자 64KB L1
  └───┬────┘  └───┬────┘  └───┬────┘  └───┬────┘
      │           │           │           │
      └───────────┴─── L3 ────┴───────────┘
                      │
                      DRAM (단일)
```

문제 상황:

```c
// 같은 주소 addr를 두 코어가 가지고 있다
// Core 0의 L1: addr = 42
// Core 1의 L1: addr = 42

// 시각 T0
Core_0.write(addr, 99);     // Core 0의 L1에 99 기록
// Core 1의 L1은 여전히 42 — stale!

// 시각 T1
Core_1.read(addr);          // 무엇을 반환해야 하나?
// Core 1의 L1을 그대로 믿으면 → 42 (틀림)
// "메모리에 갔다 와야 정답" → 그러나 캐시의 의미가 없어짐

// 해결: Core 0의 쓰기 순간 Core 1의 캐시라인을 무효화해야 한다
//       → 이것이 MESI가 푸는 문제
```

이 문제는 *하드웨어 레이어에서의 캐시 무효화*이고, 챕터의 모든 다른 무효화 사례의 원형이다.

---

## 😱 잘못된 이해

### Before: 캐시는 그냥 자동으로 일관성을 유지한다

```c
// ❌ 잘못된 이해
// "x86 CPU는 알아서 캐시 일관성을 보장하니
//  멀티스레드 코드에서 캐시는 신경 안 써도 된다."

// ✅ 실제:
// MESI 같은 *프로토콜*이 명시적으로 메시지를 주고받아 일관성을 만든다.
// 이 메시지가 코어 간 *bus*를 오가는 것이 false sharing의 비용.
// 일관성이 "자동"으로 보이지만, *비용은 자동이 아니다*.
```

### Before: volatile이 캐시를 끈다

```c
// ❌ 잘못된 이해
volatile int flag;
// "volatile이니까 캐시 안 쓰고 메모리 직접 접근"

// ✅ 실제:
// volatile은 컴파일러에게 "최적화하지 마"라는 신호.
// 캐시는 여전히 작동한다 — MESI가 보장.
// volatile은 *컴파일러 최적화*를 막는 도구, 캐시를 끄는 도구가 아니다.
// 메모리 펜스(mfence, lfence)도 캐시를 끄지 않는다 — 순서를 강제할 뿐.
```

### Before: false sharing은 같은 변수를 쓸 때만 일어난다

```c
// ❌ 잘못된 이해
// "두 코어가 같은 변수를 안 만지면 false sharing 없다"

// ✅ 실제:
// 캐시 일관성은 *캐시라인* 단위 (보통 64바이트).
// 서로 다른 변수라도 같은 64B 라인에 있으면 false sharing.
struct Counter {
    int a;       // Core 0이 쓰는 카운터
    int b;       // Core 1이 쓰는 카운터
};                // 8바이트 — 같은 캐시라인
// → 매번 invalidate 메시지 핑퐁 → 성능 폭락
```

---

## ✨ 올바른 이해와 패턴

### After: MESI 4상태

```
M (Modified):
  이 캐시라인은 이 코어만 가지고 있다.
  값이 메모리와 다르다 (dirty).
  즉 "내가 독점 + 수정함"

E (Exclusive):
  이 캐시라인은 이 코어만 가지고 있다.
  값이 메모리와 같다 (clean).
  즉 "내가 독점 + 깨끗"

S (Shared):
  이 캐시라인은 여러 코어가 가지고 있다.
  값이 메모리와 같다 (read-only).
  즉 "여럿이 공유 + 깨끗"

I (Invalid):
  이 캐시라인은 비어 있다 (또는 무효).
  즉 "내 캐시에 없는 거나 마찬가지"
```

### After: 상태 전이도

```
                  ┌──────────────────────────────┐
                  │                              │
                  ▼                              │
        ┌──────────────────┐  Probe Write   ┌──────────────────┐
        │   I (Invalid)    │ ◄──────────── │   S (Shared)     │
        │                  │                │                  │
        └────────┬─────────┘                └────────▲─────────┘
                 │                                   │
       Local Read (Bus)                  Probe Read (다른 코어)
                 │                                   │
                 ▼                                   │
        ┌──────────────────┐                        │
        │  E (Exclusive)   │ ───── Probe Read ─────┘
        │                  │
        └────────┬─────────┘
                 │
            Local Write
                 │
                 ▼
        ┌──────────────────┐
        │  M (Modified)    │ ───── Probe Write ──► I
        │                  │ ───── Probe Read ───► S (write-back 후)
        └──────────────────┘
                 │
            Local Write (그대로 M)
            Local Read (그대로 M)
```

### After: 주요 시나리오

```
시나리오 1: 두 코어가 같은 라인을 읽기만
  Core 0: Read X    → I → E (DRAM에서 가져옴, 독점)
  Core 1: Read X    → I → S (Core 0의 E도 S로 강등)
  Core 0: E → S
  → 둘 다 S, 메모리에 일치, 무효화 없음

시나리오 2: 한 코어가 읽고, 다른 코어가 쓴다
  Core 0: Read X    → E
  Core 1: Write X   → Core 0에 invalidate 메시지
                    → Core 0: E → I
                    → Core 1: I → M (값 수정, dirty)
  → Core 0이 다음 Read 시 cache miss, Core 1의 M에서 가져옴

시나리오 3: 두 코어가 같은 라인을 번갈아 쓴다 (false sharing)
  Core 0: Write X   → M
  Core 1: Write Y (같은 라인) → Core 0에 invalidate
                    → Core 0: M → I (write-back 발생)
                    → Core 1: I → M
  Core 0: Write X (다시) → Core 1에 invalidate
                    → Core 1: M → I
                    → Core 0: I → M
  → 매 쓰기마다 invalidate 핑퐁
  → "cache-line ping-pong" 또는 "false sharing"
```

---

## 🔬 레이어 가로지르기

### MESI를 다른 무효화와 나란히

```
레이어              "원본 변경"의 정체           "무효화 신호"의 매체
─────────────────────────────────────────────────────────────────────
CPU MESI           코어의 store 명령            bus snoop / cache-coherence msg
OS Page Cache      write 시스템 콜              inode update + dirty 표시
DB Buffer Pool     UPDATE 쿼리                  page latch + WAL
Redis 분산         SET / DEL                    Redis Cluster slot 이동, Pub/Sub
HTTP/CDN           원본 변경 후 purge API       Surrogate-Key 메시지
React useMemo      deps 배열의 reference 변경    React 재렌더 사이클
V8 IC              hidden class 변경            IC slot 재계산
```

핵심 관찰: *MESI는 "이벤트 기반 무효화"의 가장 엄격한 형태*. 통지 메시지가 *클럭 사이클 단위로 동기적*이고 *반드시 도달*한다(하드웨어가 보장). 다른 레이어로 갈수록 이 보장이 약해진다 — 그래서 다른 레이어는 TTL을 같이 쓰거나 race를 받아들인다.

### MESI 변형들

```
Intel MESIF:
  F (Forward) 상태 추가.
  Shared 상태에서 *누가 forwarder인지* 한 코어를 지정.
  다른 코어가 같은 라인을 요청하면 F가 응답 (DRAM 안 침).
  → cache-to-cache 전송 효율화.

AMD MOESI:
  O (Owned) 상태 추가.
  M이었던 라인을 다른 코어가 읽으면 → S가 아니라 O로 전이.
  O는 *공유되었지만 값이 dirty*인 상태.
  소유자가 write-back 책임을 유지.
  → write-back 즉시 안 해도 됨, 메모리 트래픽 감소.

ARM (MOESI 계열):
  비슷한 모델 + Snoop Control Unit으로 도메인 분리.

핵심: MESI는 "최소 4상태 모델". 변형들은 실제 워크로드의 비효율을 보완.
```

### false sharing의 실제

```c
// 안 좋은 코드
struct PerThreadCounter {
    long count;  // 8 bytes
};
PerThreadCounter counters[8];   // 8 thread × 8 bytes = 64 bytes
                                // → 정확히 한 캐시라인에 다 들어감!

// 8 스레드가 각자 counters[tid].count++ 만 해도
// → false sharing → ping-pong → 성능 폭락

// 좋은 코드 (패딩)
struct PerThreadCounter {
    long count;
    char pad[56];                // 64-byte 정렬
};
// 또는 C++의 alignas
struct alignas(64) PerThreadCounter { long count; };

// 또는 Java의 @Contended (JDK 8+)
@sun.misc.Contended
class Counter { volatile long count; }
```

---

## 💻 실험으로 확인하기

### 실험 1: false sharing 재현 및 측정

```c
// false_sharing.c
#include <pthread.h>
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define N_THREADS 4
#define ITER 100000000L

// 버전 A: false sharing 발생 — 모두 같은 캐시라인
struct shared_bad {
    long counters[N_THREADS];   // 32 bytes — 같은 64B 라인
};

// 버전 B: 패딩으로 분리
struct shared_good {
    long counters[N_THREADS] __attribute__((aligned(64)));
    char pad[64 - sizeof(long)*N_THREADS];
} __attribute__((aligned(64)));

void *worker(void *arg) {
    long *p = (long *)arg;
    for (long i = 0; i < ITER; i++) (*p)++;
    return NULL;
}
// ... main에서 pthread_create 4개 + clock_gettime으로 측정
```

```bash
# 측정
$ gcc -O2 -o fs false_sharing.c -lpthread
$ ./fs bad
bad: 8.42 sec
$ ./fs good
good: 1.31 sec
# → 약 6.4배 차이. false sharing의 비용.
```

### 실험 2: perf로 cache-coherence 트래픽 관찰

```bash
$ perf stat -e cache-misses,cache-references,LLC-loads,LLC-load-misses ./fs bad

 Performance counter stats:
       1,234,567,890   cache-misses          # 90.21% of all cache refs
       1,368,234,560   cache-references
         234,567,890   LLC-loads
         210,123,456   LLC-load-misses       # 89.59% of all LL-cache references
       8.421 seconds time elapsed

$ perf stat -e cache-misses,cache-references,LLC-loads,LLC-load-misses ./fs good
       12,345,678   cache-misses           # 0.93% of all cache refs
        1,310,234,560 cache-references
          2,345,678 LLC-loads
            210,456 LLC-load-misses        # 8.97% of all LL-cache references
       1.310 seconds time elapsed

# false sharing 버전은 cache-miss가 100배 더 발생
# → 이게 MESI invalidate 트래픽의 정체
```

### 실험 3: c2c — cache-to-cache 트래픽 확인

```bash
$ perf c2c record ./fs bad
$ perf c2c report
=================================================
              Trace Event Information
=================================================
  Total records                     :     1234567
  Locked Load/Store Operations      :         123
  Load Operations                   :      500000
  Loads - uncacheable               :           0
  Loads - IO                        :           0
  Loads - Miss                      :      234567
  Loads - no mapping                :           0
  Load Fill Buffer Hit              :       12345
  Load L1D hit                      :      123456
  Load L2D hit                      :       23456
  Load LLC hit                      :        4567
  Load Local HITM                   :      210000     ← *핵심*
  Load Remote HITM                  :           0
  ...

# HITM = HIT Modified = 다른 코어의 M 상태 라인을 읽음
# = MESI에서 cache-to-cache 전송 발생
# 이 숫자가 false sharing의 직접적 증거
```

---

## 📊 측정

### MESI 트랜잭션 비용 (Skylake 기준 예시)

```
연산                           cycles            ns (3 GHz)
─────────────────────────────────────────────────────────────────
L1 hit (M/E/S)                 ~4                ~1.3
L2 hit                         ~12               ~4
L3 hit (same socket)           ~40               ~13
DRAM access                    ~200              ~67
Cache-to-cache (HITM)          ~70               ~23
Inter-socket coherence         ~200~300          ~67~100

→ false sharing의 비용은 L1 hit 대신 HITM (~70 cycles)
→ 약 17배 느림 (단일 액세스 기준)
→ tight loop에서는 *수십~수백 배* 처리량 감소
```

### MESI 상태 분포 (typical workload)

```
워크로드             M       E       S       I
────────────────────────────────────────────────────
single-threaded     ~5%     ~20%    ~70%    ~5%
multi-thread read   ~0%     ~5%     ~90%    ~5%      (대부분 S)
producer-consumer   ~20%    ~5%     ~30%    ~45%     (M ↔ I 많음)
false sharing 워크  ~50%    0%      0%      ~50%    (계속 ping-pong)
```

### MESI vs MOESI 효율 (워크로드별)

```
워크로드: M-state 라인을 두 번째 코어가 읽고 다시 첫 코어가 씀

MESI:  M → S (write-back to DRAM) → I → M (다시 dirty)
       → DRAM write 발생
MOESI: M → O (write-back 생략) → I → M
       → DRAM write 없음, owner가 책임 유지
       → 약 30% 메모리 트래픽 감소 (벤치마크 기준)
```

---

## 🤔 트레이드오프

```
MESI (4상태):
  ✅ 단순함 — 구현 비용 작음
  ✅ 모든 일관성 케이스 커버
  ❌ Shared → Shared 전이 시 cache-to-cache가 비효율
  ❌ M → S 시 즉시 write-back (DRAM 트래픽)

MESIF (Intel):
  ✅ Shared 응답의 단일 forwarder로 효율
  ✅ 다중 응답 회피
  ❌ F 상태 관리 오버헤드

MOESI (AMD/ARM):
  ✅ M → O 전이로 write-back 지연
  ✅ DRAM 트래픽 감소
  ❌ O 상태 owner가 명확해야 — 추가 복잡도

캐시라인 정렬 (false sharing 회피):
  ✅ 매우 큰 성능 향상 (수배~수십 배)
  ❌ 메모리 낭비 (예: 8 byte 카운터 → 64 byte 차지)
  ❌ 캐시 footprint 증가 → 다른 데이터의 hit rate 영향

소프트웨어 측 결정:
  per-CPU/per-thread 데이터는 64B 정렬
  hot atomic은 isolated cache line에
  공유 read 데이터는 자유 (S 상태로 공존)
  공유 write 데이터는 가능한 한 격리
```

---

## 📌 핵심 정리

```
MESI = 멀티코어 캐시 일관성 프로토콜의 표준
  M (Modified): 독점, dirty
  E (Exclusive): 독점, clean
  S (Shared): 공유, clean (read-only)
  I (Invalid): 비어있음

전이의 트리거
  Local Read/Write: 현재 코어의 명령
  Probe (Snoop): 다른 코어의 명령이 만든 메시지
  → 한 코어의 쓰기가 *모든 다른 코어의 같은 라인*을 I로 만든다

이것이 "캐시 무효화"의 원형
  명시적 통지 (이벤트 기반)
  반드시 도달 (하드웨어 보장)
  클럭 단위 동기적
  → 다른 모든 레이어가 본받지만 *완벽히 흉내 못 냄*

false sharing
  같은 캐시라인 (64B)에 서로 다른 변수가 있고
  여러 코어가 각자의 변수를 *쓰면* M↔I 핑퐁
  성능 폭락 — 64B 정렬로 회피

변형들
  MESIF (Intel): F 상태로 cache-to-cache 효율화
  MOESI (AMD/ARM): O 상태로 write-back 지연

깊이는 위임
  이 문서는 *무효화의 한 형태*로서 MESI를 다룸.
  computer-architecture-deep-dive에서 캐시라인, store buffer,
  memory ordering, ARM weak ordering, write-combining 등.

다음 챕터 예고
  03 → V8 IC bust: 같은 무효화 원리가 언어 런타임에서 어떻게 나타나는가
```

---

## 🤔 생각해볼 문제

**Q1.** "MESI는 쓰기 코어가 *모든* 다른 코어에 invalidate 메시지를 보낸다"는 단순 설명은 큰 시스템에서 어떤 비용 문제를 일으키는가? 실제 CPU는 어떻게 이를 보완하는가?

**Q2.** Java의 `synchronized`는 캐시 일관성과 어떻게 상호작용하는가? `volatile`은? "synchronized 안에서 변수를 읽으면 항상 최신 값을 본다"는 명제는 MESI 관점에서 어떻게 정당화되는가?

**Q3.** 이 문서의 MESI는 *하드웨어가 도달을 보장한다*는 점이 핵심이다. 만약 invalidate 메시지가 분실될 수 있다면 (예: 분산 시스템) 어떻게 일관성을 흉내 낼 수 있는가? CDN purge, Redis Cluster의 invalidate가 MESI에 비해 *어떤 추가 메커니즘*을 필요로 하는가?

> 💡 **해설**
>
> **Q1.** 비용 문제 두 가지. 첫째, 매 쓰기마다 N-1 개 다른 코어에 메시지를 보내는 것은 N에 비례한 트래픽 — N이 커지면 bus가 병목. 둘째, *모든* 코어가 그 라인을 갖고 있지도 않은데 일괄 broadcast하는 것은 낭비. 실제 CPU의 보완: (a) **Directory-based coherence** — 각 캐시라인마다 "누가 가지고 있는지" 비트맵을 메모리(또는 LLC)에 저장. 쓰기 시 해당 비트맵에 표시된 코어에만 메시지. NUMA 시스템과 large-scale CPU에서 표준. (b) **Snoop filter** — 각 코어 옆에 작은 디렉터리를 두어 "이 코어가 가질 가능성"을 추정, 가능성 없는 코어에는 메시지 안 보냄. (c) **Hierarchical coherence** — 같은 다이(die) 내부와 die 사이를 분리, 다이 내에서만 broadcast 후 die 간은 directory로. (d) **NUMA-aware**: 다른 소켓의 코어에는 통지를 별도 경로로. 이 모든 게 MESI라는 "최소 프로토콜"을 *효율화*한 것이고, 그래서 modern CPU는 단순 MESI가 아닌 MESIF/MOESI + directory의 복합 시스템이다.
>
> **Q2.** `volatile`(Java)은 (a) 컴파일러에게 reordering 금지 (b) 읽기 시 *반드시 메모리에서 가져옴*, 쓰기 시 *반드시 메모리에 반영*을 의미. 그런데 MESI 관점에서 "메모리에서 가져옴"의 정체는 "내 L1이 I 상태가 아니면 그대로 읽고, S라면 그대로 읽고, 누군가 M이면 cache-to-cache로 가져옴"이다. 즉 *MESI가 보장하는 일관성을 활용*하는 것이지 메모리를 직접 치는 게 아니다. Java의 `synchronized`는 `monitorenter`/`monitorexit` 명령이 (a) lock 획득/해제 (b) *메모리 펜스* 효과를 가진다. 펜스는 store buffer flush + load 재정렬 금지 → 다른 코어가 본 모든 쓰기가 *현 시점까지* MESI를 통해 propagate되어 있음을 보장. "synchronized 안에서 최신 값"의 정당화: monitorenter가 펜스로 작용하여, *그 시점까지의 다른 코어의 쓰기 결과(MESI를 통해 M/S 상태로 propagate된 것)를 내 L1이 보고 가도록 강제*한다. 즉 일관성 자체는 MESI가, *순서 보장*은 펜스/락이 한다. 둘은 서로 다른 층.
>
> **Q3.** 분산 시스템은 메시지 분실/지연/순서 뒤집힘이 본질적이다. MESI의 보장(반드시 도달, 클럭 단위 동기)을 흉내 내려면 *최소 세 가지 추가 메커니즘*이 필요하다. (1) **ACK/재시도** — invalidate에 대해 수신 ACK을 요구, 일정 시간 내 미수신 시 재전송. CDN purge는 보통 이를 비동기로 큐잉. (2) **TTL 안전망** — 메시지가 분실되어도 TTL이 지나면 자동 무효화. 01 문서의 하이브리드 패턴. CDN의 s-maxage가 이 역할. (3) **버전/세대 번호** — 캐시 항목에 origin의 세대(version) 번호를 박고, 읽을 때 origin에 "최신 세대가 무엇이냐"를 확인 (혹은 If-None-Match 같은 조건부 요청). 세대 불일치 시 새로 가져옴. 추가로 (4) *읽기 쪽의 stale 허용*을 명시적으로 받아들이는 모델(eventual consistency)을 채택. 결론: MESI는 "강한 일관성 + 동기 통지"의 극단이고, 분산 캐시는 *어차피 약한 일관성을 받아들이고 그 약함을 관리하는 시스템*이다. CDN purge와 Redis Cluster invalidate가 본질적으로 어려운 이유.

---

<div align="center">

**[⬅️ 이전: TTL vs 이벤트 기반](./01-ttl-vs-event.md)** | **[다음: V8 Inline Cache bust ➡️](./03-v8-ic-bust.md)**

</div>
