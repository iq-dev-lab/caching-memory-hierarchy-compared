# 쓰기 정책 — write-through, write-back, write-around의 세 갈래

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 캐시에 *쓰기*가 들어왔을 때 원본(원천 저장소)에는 *언제* 반영하는가? 그 선택지가 왜 정확히 세 개인가?
- write-through는 "안전한데 느리다"는 표현은 정확한가? 무엇이 안전하고 무엇이 느린가?
- write-back의 dirty bit / dirty page는 정확히 무엇을 추적하며, 왜 *손실 위험*과 짝지어 다니는가?
- write-around는 무엇으로부터 무엇을 보호하는 정책인가?
- CPU, OS Page Cache, InnoDB Buffer Pool, Redis, HTTP/CDN, React useMemo가 *왜 서로 다른 정책*을 택했는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 읽기는 캐시로 해결되는데, 쓰기는?

```
캐시의 정의 = "원본 앞에 놓인 빠른 작은 저장소"

읽기(read):
  → 캐시에 있으면 hit → 빠름
  → 없으면 miss → 원본에서 가져와 캐시에 채움
  → 끝. 단순함.

쓰기(write):
  → 캐시에 새 값을 쓴다? 좋다, 빠르다.
  → 그런데 원본은? 언제 갱신하지?
  → 즉시? 나중에? 아예 안 쓰고 우회?
  → 세 가지 답이 존재한다.
```

### 4문제 격자에서 쓰기의 자리

```
이 레포의 4문제 프레임:
  ① 무엇을 캐싱(locality)       — Chapter 3
  ② 가득 차면 누구를(eviction)   — Chapter 4
  ③ 쓰기는 어떻게(write policy) — ★ 이 챕터
  ④ 원본 바뀌면(invalidation)   — Chapter 6

③과 ④는 종이 한 장 차이다.
  ③ = "내가 캐시에 쓴 걸 원본에 어떻게 동기화하나" — *나의* 쓰기
  ④ = "다른 누가 원본을 바꿨을 때 캐시를 어떻게 버리나" — *남의* 쓰기

같은 일관성 문제의 두 방향.
```

### 결정해야 할 두 축

```
[축 1] 쓰기 *위치* — 캐시에 쓸까? 원본에 쓸까? 둘 다?
[축 2] 쓰기 *시점* — 동기로 즉시? 비동기로 나중에?

이 두 축이 만드는 격자 → 정확히 세 개의 의미 있는 점이 존재.
나머지 한 칸("캐시에만 쓰고 영원히 원본에 안 씀")은 캐시가 아니라 그냥 메모리.
```

---

## 😱 잘못된 이해

### Before: "write-through는 그냥 안전한 거"

```c
// ❌ 잘못된 이해
// "write-through는 매번 디스크에 쓰니까 안전하고
//  write-back은 메모리에만 쓰니까 위험하다.
//  그러니 데이터가 중요하면 write-through."

// ✅ 실제:
// write-through는 *캐시*와 *원본* 사이의 동기화 정책이지,
// 원본 자체의 영속성 보장이 아니다.
// 원본이 DRAM이면 write-through도 전원 끄면 다 날아간다.
// 또 "캐시 + 원본 둘 다에 쓴다"는 *지연*이 원본 쓰기 속도에 묶인다는 뜻.
// CPU에서 매번 DRAM에 쓰면 200ns × 모든 쓰기 → 수 GB/s 대역폭 봉인.
// "안전" 차원이 아니라 "동시성/대역폭" 차원의 비용.
```

### Before: "write-back은 쓰기를 미루는 게 전부"

```c
// ❌ 잘못된 이해
// "write-back은 일단 캐시에만 쓰고 나중에 원본에 쓰는 정책"

// ✅ 실제:
// "나중에"가 정확히 *언제*인지가 정책의 본체다.
//   [a] 축출될 때 (cache eviction) — CPU 캐시 라인
//   [b] 주기적 (체크포인트) — InnoDB, Redis RDB
//   [c] threshold (dirty ratio 초과 시) — Linux Page Cache
//   [d] 명시적 fsync — 애플리케이션의 강제 플러시
// 또 *순서 보장* 문제가 추가됨 — WAL이 그래서 생긴다.
// 단순히 "미루기"가 아니라 "미루는 동안 일관성 어떻게 지키나"의 설계.
```

### Before: "write-around는 그냥 캐시 우회"

```c
// ❌ 잘못된 이해
// "write-around는 캐시를 안 쓰는 정책. 별로 흥미롭지 않음."

// ✅ 실제:
// write-around는 "쓰기 작업을 캐시에 *오염*시키지 않는" 정책.
// 한 번 쓰고 한참 안 읽힐 데이터(콜드 쓰기)가 캐시를 차지하면
// 정작 핫한 데이터가 축출된다.
// 예: 로그 적재, 백업 복원, ETL — 1회성 쓰기는 캐시 통과를 막아야 함.
// CDN의 PUT/POST 응답, Linux의 O_DIRECT, DB의 bulk insert 옵션이 같은 아이디어.
// 캐시의 *적정 워킹 셋*을 보호하는 정책.
```

---

## ✨ 올바른 이해와 패턴

### 세 정책의 정의와 한 줄 비교

```
┌──────────────┬──────────────────────────────────────┬───────────────────────┐
│ 정책          │ 동작                                   │ 한 줄 정체              │
├──────────────┼──────────────────────────────────────┼───────────────────────┤
│ write-through│ 캐시에 쓰고, *동시에* 원본에도 쓴다     │ "즉시 동기화 — 안전 우선" │
│              │ 둘 다 끝나야 쓰기 완료 응답              │                       │
├──────────────┼──────────────────────────────────────┼───────────────────────┤
│ write-back   │ 캐시에만 쓰고 dirty 표시               │ "나중에 — 성능 우선"     │
│              │ 원본 반영은 축출/체크포인트/threshold 때│                       │
├──────────────┼──────────────────────────────────────┼───────────────────────┤
│ write-around │ 캐시를 거치지 않고 원본에 직접 쓴다     │ "캐시 보호 — 콜드 우회"  │
│              │ 캐시는 그대로 (있으면 무효화하기도)       │                       │
└──────────────┴──────────────────────────────────────┴───────────────────────┘
```

### 쓰기 흐름 ASCII 다이어그램

```
[write-through]
  app ──write──▶ ┌───────┐ ──sync──▶ ┌────────┐
                 │ cache │            │ origin │
                 └───────┘ ◀────ack───┘────────┘
                     │
                     ▼ 둘 다 끝나면 응답
                   client


[write-back]
  app ──write──▶ ┌───────┐
                 │ cache │ (dirty=1)
                 └───────┘ ──async/lazy──▶ ┌────────┐
                     │                       │ origin │
                     ▼ 즉시 응답              └────────┘
                   client                         ▲
                                                  │
                          (eviction/checkpoint/flush 때 반영)


[write-around]
  app ──write──▶  ┌───────┐
                  │ cache │ (touched, optionally invalidated)
                  └───────┘
                  ┌────────┐
                  │ origin │ ◀── write
                  └────────┘
                     │
                     ▼
                   client
```

### 쓰기 시 추가 결정: write-allocate vs no-write-allocate

```
"쓰기 대상 라인이 캐시에 없을 때" 추가로 결정해야 함:

  write-allocate     : 캐시에 라인을 가져와서 쓴다 (다음 읽기에 hit)
  no-write-allocate  : 캐시는 건드리지 않고 원본에만 쓴다

조합:
  write-back + write-allocate     → CPU 캐시 표준
  write-through + no-write-allocate → 임베디드, 단순 캐시
  
  write-around는 본질적으로 no-write-allocate.
```

---

## 🔬 레이어 가로지르기

### 각 레이어의 채택 정책 매핑

```
┌─────────────────┬──────────────────┬─────────────────────────────────────────┐
│ 레이어            │ 채택 정책          │ 이유                                       │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ CPU L1/L2       │ write-back       │ DRAM 200ns vs L1 1ns — 200배 격차.         │
│ (캐시 라인 64B)   │ + write-allocate │ 매 쓰기마다 동기화하면 대역폭 폭사.            │
│                 │ + MESI 일관성     │ MESI로 다른 코어 캐시 무효화.                  │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ OS Page Cache   │ write-back       │ vm.dirty_ratio 초과 시 flush.              │
│ (페이지 4KB)     │ (default)        │ fsync() 또는 sync() 호출로 강제 플러시.       │
│                 │ + write-through  │ O_SYNC 플래그 시 write-through으로 변환.    │
│                 │ (O_SYNC 옵션)     │ O_DIRECT는 write-around.                  │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ InnoDB Buffer   │ write-back       │ 더티 페이지 + redo log(WAL).               │
│ Pool (페이지     │ + WAL            │ 체크포인트로 디스크 반영.                     │
│  16KB)          │                  │ ACID = WAL 덕분 (Ch5-03 참조).             │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ Redis           │ 메모리에 직접 쓰기 │ Redis는 *그 자체가 원본*인 경우가 많음.         │
│                 │ + AOF (WAL)      │ AOF appendfsync로 fsync 시점 선택.        │
│                 │ + RDB (체크포인트)│ RDB는 비동기 스냅샷 = 체크포인트 변형.         │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ HTTP/CDN        │ write-around이   │ HTTP 의미상 PUT/POST는 origin에 직접.       │
│                 │ 기본              │ CDN은 응답을 캐시(읽기), 쓰기는 origin 통과. │
│                 │ + SWR (read-side)│ stale-while-revalidate = read-side write-│
│                 │                  │ back과 동등한 비동기 갱신.                    │
├─────────────────┼──────────────────┼─────────────────────────────────────────┤
│ React useMemo   │ N/A (read-only)   │ useMemo는 *계산 결과* 캐시 — 쓰기 정책 없음. │
│                 │                  │ 의존성 변경 시 재계산 = invalidation만 존재.  │
└─────────────────┴──────────────────┴─────────────────────────────────────────┘
```

### 같은 패턴, 다른 이름

```
write-back의 변형들이 같은 레이어 가로 다른 이름으로 등장한다:

  CPU                : "dirty bit + writeback on eviction"
  Linux Page Cache   : "dirty page + flush on threshold"
  InnoDB Buffer Pool : "dirty page + checkpoint + redo log"
  Redis              : "memory + AOF + RDB"
  HTTP/CDN SWR       : "stale response + async revalidate"

전부 같은 구조:
  [1] 빠른 저장소에 즉시 반영하고 dirty 표시
  [2] 늦은 저장소에는 *나중에* 반영
  [3] 그 사이에 일관성을 유지할 메커니즘 추가
      (MESI / fsync / WAL / appendfsync / Cache-Control 헤더)
```

---

## 💻 실험으로 확인하기

### 실험 1: write-through vs write-back의 대역폭 차이 (개념 코드)

```c
// 의사 코드 — 두 정책의 쓰기 비용 비교
#include <stdint.h>
#include <stdatomic.h>

typedef struct {
    uint64_t data;
    int dirty;
} CacheLine;

CacheLine cache[1024];
uint64_t origin[1024];   // 가정: DRAM (느림)

// write-through: 매번 origin에 동기 쓰기
void write_through(int idx, uint64_t val) {
    cache[idx].data = val;
    origin[idx] = val;        // ← 항상 발생
    // 모든 쓰기에 DRAM latency × N
}

// write-back: dirty bit만 세움
void write_back(int idx, uint64_t val) {
    cache[idx].data = val;
    cache[idx].dirty = 1;
    // origin은 안 건드림
}

// eviction 시 dirty면 flush
void evict(int idx) {
    if (cache[idx].dirty) {
        origin[idx] = cache[idx].data;
        cache[idx].dirty = 0;
    }
}
```

```
가상 벤치 (1M write):
  write-through  : 1M × 200ns (DRAM) = 200ms
  write-back     : 1M × 4ns (L1) + (~10% eviction) × 200ns = 24ms
  → 약 8배 차이.
실측값은 워크로드/캐시 크기/지역성에 따라 다름.
```

### 실험 2: Linux Page Cache의 dirty 관찰

```bash
# Linux에서 dirty page 모니터링
$ cat /proc/meminfo | grep -i dirty
Dirty:               42312 kB
Writeback:               0 kB

# dirty 비율 조정 (write-back 시점 제어)
$ sysctl vm.dirty_ratio          # 백그라운드 flush 시작 임계치 (%)
vm.dirty_ratio = 20
$ sysctl vm.dirty_background_ratio
vm.dirty_background_ratio = 10
$ sysctl vm.dirty_expire_centisecs   # dirty page 최대 보관 시간
vm.dirty_expire_centisecs = 3000     # 30초

# 쓰기 → cat /proc/meminfo로 Dirty: 증가 확인 → 시간 지나면 0으로
$ dd if=/dev/zero of=/tmp/test bs=1M count=100
$ cat /proc/meminfo | grep Dirty
Dirty:              102400 kB         # 100MB가 dirty
$ sync                                # 강제 flush
$ cat /proc/meminfo | grep Dirty
Dirty:                   0 kB
```

### 실험 3: O_SYNC(write-through) vs 일반(write-back) vs O_DIRECT(write-around)

```c
#include <fcntl.h>
#include <unistd.h>
#include <time.h>

void bench(const char* path, int flags, const char* label) {
    int fd = open(path, O_WRONLY | O_CREAT | flags, 0644);
    char buf[4096] = {0};
    
    struct timespec t0, t1;
    clock_gettime(CLOCK_MONOTONIC, &t0);
    for (int i = 0; i < 10000; i++) {
        write(fd, buf, 4096);
    }
    clock_gettime(CLOCK_MONOTONIC, &t1);
    
    double elapsed = (t1.tv_sec - t0.tv_sec) + (t1.tv_nsec - t0.tv_nsec) / 1e9;
    printf("%s: %.3fs (%d writes/sec)\n", label, elapsed, (int)(10000/elapsed));
    close(fd);
}

int main() {
    bench("/tmp/wb.dat",   0,         "write-back   (page cache)");
    bench("/tmp/wt.dat",   O_SYNC,    "write-through (O_SYNC)");
    bench("/tmp/wa.dat",   O_DIRECT,  "write-around  (O_DIRECT)");
    // 예상:
    //   write-back   : 100,000+ writes/sec  (DRAM)
    //   write-through:    300 writes/sec    (SSD fsync)
    //   write-around :  10,000 writes/sec   (SSD direct)
}
```

### 실험 4: HTTP에서 write-around 의미 확인

```bash
# GET은 캐시될 수 있음 (CDN/브라우저)
$ curl -I https://example.com/api/items/1
HTTP/2 200
cache-control: max-age=60

# POST/PUT은 캐시되지 않음 — write-around
$ curl -X POST -d '{"x":1}' -I https://example.com/api/items
HTTP/2 201
# Cache-Control 없거나 no-store, 캐시는 건드리지 않음
# CDN은 그대로 통과시켜 origin이 처리

# 응답에 캐시 무효화 힌트
$ curl -I https://example.com/api/items/1
HTTP/2 200
cache-control: no-cache, must-revalidate
# 또는 응답 헤더로 Cache-Tag-Purge 등 (Fastly 확장)
```

---

## 📊 측정

### 같은 워크로드에서 세 정책의 비교

```
환경: 100MB 데이터, 100K 랜덤 쓰기, 워킹 셋 50MB, 캐시 64MB

                       처리량          평균 지연      안전성              
─────────────────────────────────────────────────────────────────────
write-through           ~1K ops/s      ~1ms          전원 끊겨도 데이터 OK
write-back              ~500K ops/s    ~2μs          전원 끊기면 dirty 손실
write-around            ~5K ops/s      ~200μs        캐시 오염 없음, 원본만

격차의 정체:
  write-through : 모든 쓰기 × 원본 지연
  write-back    : 쓰기 × 캐시 지연 + (eviction 비율) × 원본 지연
  write-around  : 쓰기 × 원본 지연 (그러나 캐시 보호)
```

### 6레이어 채택 정책 × 4문제 격자

```
┌─────────────┬──────────────┬────────────┬──────────────┬─────────────┐
│ 레이어       │ ① locality   │ ② eviction │ ③ write       │ ④ invalid.   │
├─────────────┼──────────────┼────────────┼──────────────┼─────────────┤
│ CPU L1      │ 64B 라인     │ pseudo-LRU │ write-back    │ MESI        │
│ Page Cache  │ 4KB page    │ Clock      │ write-back    │ inode mtime │
│ InnoDB BP   │ 16KB page   │ young/old   │ write-back+WAL│ 트랜잭션    │
│ Redis       │ key        │ allkeys-lru│ memory+AOF    │ TTL+DEL     │
│ HTTP/CDN    │ URL        │ LRU+TTL    │ write-around  │ purge/SWR   │
│ useMemo     │ deps       │ 1슬롯       │ N/A           │ deps 비교   │
└─────────────┴──────────────┴────────────┴──────────────┴─────────────┘

★ Column ③(write policy)가 이 챕터의 본체.
```

---

## 🤔 트레이드오프

```
write-through 채택:
  ✅ 캐시와 원본이 항상 동기 — 일관성 단순
  ✅ 캐시가 날아가도 데이터 손실 없음
  ✅ 다른 노드/CPU의 캐시 일관성 단순 (캐시 = 원본 미러)
  ❌ 모든 쓰기가 원본 지연에 묶임 → 처리량 폭락
  ❌ 원본의 IOPS/대역폭이 직접 병목
  ❌ 원본이 떨어지면 쓰기 불가능

write-back 채택:
  ✅ 쓰기 처리량 폭발적 (캐시 속도)
  ✅ 같은 라인에 연속 쓰기 합치기 (write coalescing)
  ✅ 원본 IO를 큰 블록으로 묶어 효율화
  ❌ dirty 추적 메타데이터 필요
  ❌ 손실 위험 (전원 끊김, 크래시, 노드 다운)
  ❌ 일관성 더 복잡 (MESI, WAL, fsync 같은 보조 메커니즘 필요)
  ❌ "언제 flush" 정책 자체가 한 챕터 분량

write-around 채택:
  ✅ 캐시 오염 방지 (콜드 데이터로 워킹 셋 밀어내지 않음)
  ✅ 큰 1회성 쓰기에 적합 (ETL, 백업)
  ✅ 캐시 메타데이터 변경 없음
  ❌ 직후 다시 읽으면 무조건 miss
  ❌ "이 데이터가 콜드인지" 사전 판단 필요
  ❌ 캐시에 이미 있던 같은 키는 stale (invalidate 필요)
```

### 선택의 결정 트리

```
다음 질문에 답하라:

Q1. 쓴 데이터를 *곧 다시* 읽을 확률이 높은가?
  YES → write-through 또는 write-back
  NO  → write-around 고려

Q2. 원본 쓰기 지연 × 쓰기 빈도가 감당 가능한가?
  YES → write-through (단순함의 가치)
  NO  → write-back

Q3. 캐시 데이터 손실이 치명적인가?
  YES → write-through, 또는 write-back + 동기 WAL (DB 모델)
  NO  → write-back

Q4. 멀티 노드/멀티 코어 일관성이 필요한가?
  YES → write-back이면 MESI 류 프로토콜 추가
  NO  → 단순 write-back

실제 시스템은 보통 다음 조합:
  write-back + WAL + 주기적 체크포인트 + 명시적 flush API
  (= InnoDB, PostgreSQL, Redis AOF, 모던 파일시스템)
```

---

## 📌 핵심 정리

```
세 가지 쓰기 정책
  write-through : 캐시 + 원본 동시 쓰기 (안전, 느림)
  write-back    : 캐시만 쓰고 dirty 표시, 나중에 flush (빠름, 손실 위험)
  write-around  : 캐시 우회, 원본 직접 (캐시 보호)

쓰기 정책은 항상 *두 가지 추가 메커니즘*과 함께 다닌다
  [a] dirty 추적 (bit/flag/page)
  [b] 일관성 보조 (MESI / WAL / fsync / TTL)

레이어별 채택은 "원본 지연 / 데이터 손실 비용 / 일관성 요구"의 트레이드오프
  CPU L1     : write-back + MESI       (DRAM 너무 느림)
  Page Cache : write-back + fsync      (디스크 너무 느림)
  InnoDB BP  : write-back + WAL        (페이지 너무 큼, 트랜잭션)
  Redis      : memory + AOF/RDB        (자기 자신이 원본)
  HTTP/CDN   : write-around + SWR      (의미상 쓰기는 origin)
  useMemo    : N/A                     (계산 결과 캐시)

write-back ≈ 모든 고성능 캐시의 *공통 선택*
  단 그것이 "안전한가"가 문제 → WAL/MESI/fsync로 보강

다음 챕터 예고
  02 → CPU 캐시의 write-back 구현 (MESI 4상태, dirty line)
  03 → DB Buffer Pool의 write-back + WAL
  04 → HTTP/CDN의 SWR — DB write-back과 같은 패턴
  05 → Redis 영속성 — 메모리 캐시의 write-back 변형
```

---

## 🤔 생각해볼 문제

**Q1.** "write-back은 무조건 빠르고, write-through는 무조건 안전하다"는 이분법이 깨지는 시나리오를 두 개 만들어보라. 어떤 워크로드에서 write-through가 *더 빠르고*, 어떤 워크로드에서 write-back이 *덜 안전하지 않은가*?

**Q2.** HTTP의 PUT/POST를 "write-around"라고 부르는 것이 정확한가? CDN의 동작과 본문에서 정의한 write-around의 정의를 정확히 비교해 보라.

**Q3.** Redis는 "메모리에 직접 쓰기"인데 왜 본문 표에서 *write 정책*을 가진다고 분류했는가? Redis가 *캐시*로 쓰일 때와 *원본 데이터 저장소*로 쓰일 때 쓰기 정책의 의미가 어떻게 다른가?

> 💡 **해설**
>
> **Q1.** (a) write-through가 더 빠른 경우: 쓰기 빈도가 극히 낮고 캐시 hit ratio가 거의 100%인 *읽기 위주* 워크로드. dirty 추적 메타데이터 갱신 비용과 eviction 시점의 burst flush가 오히려 더 비싸다. 또 원본이 NVMe + DRAM-backed write cache를 가진 환경에서는 write-through의 "원본 쓰기"가 실은 원본의 또 다른 캐시에 떨어져 ~수μs로 끝난다 — 이러면 write-back의 메타데이터 비용이 상대적으로 커진다. (b) write-back이 덜 안전하지 않은 경우: write-back + WAL 조합이면 "캐시 손실이 데이터 손실"이 아니다. WAL에 commit된 시점에 *논리적으로* 데이터는 영속화된 것이고, dirty page는 그 시점부터 "복원 가능한 일시 상태"가 된다. InnoDB가 정확히 이 구조이며, ACID는 write-back임에도 D(urability)를 보장한다. 즉 "write-back = 위험"은 *추가 메커니즘 없이* 쓸 때만 성립.
>
> **Q2.** 본문 정의: "캐시를 거치지 않고 원본에 직접 쓴다, 캐시는 그대로 둔다(있으면 무효화)". HTTP PUT/POST는 정확히 이 정의에 부합한다 — CDN/브라우저 캐시를 거치지 않고 origin server에 도달하며, 캐시 라인업은 변경되지 않는다. 다만 미묘한 차이가 있다. (1) CDN에 *해당 URL이 캐시되어 있던 경우*, PUT 응답에 따라 자동 invalidate는 일어나지 않는다 — 별도 purge API 호출이 필요하다. (2) HTTP의 POST 응답 자체는 `Cache-Control`에 따라 캐시될 수 있다(드물지만). 이는 본문 정의의 "캐시는 그대로 둔다"와 약간 다르다. (3) write-around의 본래 의도는 "콜드 쓰기 보호"인데, HTTP의 PUT/POST는 의미론적 분리(GET=safe, PUT=modify)에서 기인한다 — 의도는 다르나 *결과적 동작*은 같다. 따라서 "구조적으로 동등하나 의도는 다른" 쌍이다.
>
> **Q3.** Redis가 *캐시*로 쓰일 때(예: DB 앞단의 cache-aside): 쓰기 정책은 *애플리케이션 코드*가 결정한다. `db.write(); redis.set();`은 write-through, `db.write(); redis.del();`은 write-around에 가까운 *명시적 invalidation*, `redis.set(); enqueue(db_write);`은 write-back이다. 즉 Redis 자체에는 쓰기 정책이 없고, 그것을 *사용하는 패턴*이 정책을 만든다. Redis가 *원본 데이터 저장소*로 쓰일 때(예: 세션, 카운터, 큐): Redis 자체가 origin이므로 "캐시 → 원본" 쓰기 정책은 무의미하다. 대신 "메모리 → 디스크(영속화)" 쓰기 정책이 의미를 가지며, 이게 AOF/RDB다. AOF appendfsync=always는 write-through, appendfsync=everysec은 1초 단위 write-back, no는 OS가 결정하는 write-back. RDB는 비동기 체크포인트로 *체크포인트형 write-back*. 따라서 본문 표의 분류는 "Redis가 자기 자신을 원본 취급할 때 메모리→디스크 정책"으로 읽어야 정확하다. 이는 Ch5-05에서 상세히 다룬다.

---

<div align="center">

**[다음: CPU 캐시 쓰기 ➡️](./02-cpu-write-back.md)**

</div>
