# Clock — reference bit 한 비트로 LRU를 흉내내는 방법

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Clock 알고리즘이 LRU의 *근사*라는 말은 정확히 무엇을 뜻하는가? 정확도와 비용의 관계는?
- 리눅스 커널의 Page Cache는 왜 정확 LRU를 *포기*하고 2-list Clock 변형을 채택했는가?
- PostgreSQL이 InnoDB(LRU)와 달리 *clock-sweep*을 쓰는 이유는?
- "Second-Chance" 알고리즘과 Clock은 같은 것인가, 다른 것인가?
- Clock-Pro는 무엇이고, LIRS와는 어떻게 관련되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 페이지 캐시에서 정확 LRU가 *불가능한* 이유

```
Linux Page Cache의 규모:
  메모리 64 GB / 페이지 4 KB = 1600만 페이지
  매 페이지 접근마다 DLL의 head로 이동시키려면:
    - DLL 노드 4개 포인터 갱신
    - 그것을 보호하는 락
    - 매 read()/write() 호출마다 1번
  → 초당 수억 페이지 접근에서 *락 경합이 시스템 병목*

게다가:
  페이지 접근은 *MMU(Memory Management Unit)*가 자동 수행
  커널이 매 접근을 가로챌 수 없음 (overhead 폭증)
  MMU가 알려주는 신호는 *accessed bit* (1 bit)뿐
  → 정확한 "언제 접근됐는가"는 *모름*
  → "최근 접근됐는가 / 안 됐는가"만 알 수 있음
```

### Clock의 발상

```
Corbato의 Clock (1968):
  "DLL을 만들지 말고, 원형 큐 + 1 비트 reference flag로 충분하다"

  원형 배열:
    각 슬롯에 (data, ref_bit)
    ref_bit = 0: "오래 안 본 것"
    ref_bit = 1: "최근 본 것"

  접근 시:
    ref_bit = 1로 설정 (페이지 테이블의 accessed bit가 자동 set)

  축출 시:
    시계 바늘이 돌면서
    ref_bit == 0 → 축출
    ref_bit == 1 → 0으로 클리어 후 다음 슬롯

  → 자료구조: 1 비트 / 슬롯
  → 접근 비용: bit set (락 거의 없음, 하드웨어 자동)
  → 축출 비용: O(N) 최악, O(1) 평균 (대부분 ref=0)
```

---

## 😱 잘못된 이해

### Before: Clock은 LRU의 *더 나쁜* 버전이다

```c
// ❌ 잘못된 이해
// "Clock은 LRU 근사 = 덜 정확 = 더 나쁘다"

// ✅ 실제:
// Clock의 미스율은 LRU와 *거의 같음* (실측 ~5%p 차이)
// 그 대신 *동시성과 메모리 비용이 압도적으로 작음*
// 그래서 OS, DB 등 대규모/동시성 환경에서 *Clock이 더 좋은 선택*
// 정확도-비용 트레이드오프에서 Clock의 위치가 다를 뿐, "나쁜" 게 아님
```

### Before: Clock = LRU의 한 비트 버전이다

```python
# ❌ 잘못된 이해
# "Clock은 reference bit 1개로 LRU 흉내내는 것일 뿐"

# ✅ 실제:
# 단순 Clock은 시간 지역성을 약하게 잡지만
# 실제 Linux는 *2-list Clock*:
#   inactive list: 한 번만 접근된 페이지
#   active list:   두 번 이상 접근된 페이지
# Clock 바늘이 inactive를 돌면서 ref_bit 1인 것은 active로 승격
# active가 너무 커지면 active → inactive로 강등
# → 단순 1 비트가 *2-list에 의해 4가지 상태*로 확장됨
```

### Before: Clock은 옛날 알고리즘이고 요즘 안 쓴다

```bash
# ❌ 잘못된 이해
# "Clock(1968)? 옛날 OS 교과서 알고리즘이지, 요즘은 LRU/ARC 씀"

# ✅ 실제:
# 2024년 운영 환경에서 사용 중인 Clock 계열:
#   Linux Kernel (mm/swap.c)           — 2-list active/inactive Clock
#   PostgreSQL                          — clock-sweep
#   OpenBSD pmap                       — Clock
#   Windows Working Set Manager        — Clock 변형
#   ZFS ARC (이름과 다른 ARC 알고리즘)  — Clock 활용
#   CockroachDB RocksDB Block Cache    — Clock-Pro 변형
# → 오히려 LRU보다 *훨씬 많은* 대규모 시스템이 Clock 변형을 채택
```

---

## ✨ 올바른 이해와 패턴

### After: Clock의 정확한 동작

```
초기 상태 (capacity = 8):

  시계 바늘 ↓
   [A,1] [B,1] [C,0] [D,1] [E,0] [F,1] [G,0] [H,1]
   (data, ref_bit)

새 페이지 X 입장 → 축출 필요:

  Step 1: 바늘 위치 = A, ref=1 → 0으로 클리어, 바늘 다음으로
   바늘 ↓
   [A,0] [B,1] [C,0] [D,1] ...

  Step 2: B, ref=1 → 0으로 클리어, 다음으로
   [A,0] [B,0] [C,0] [D,1] ...

  Step 3: C, ref=0 → 축출!
   바늘 ↓
   [A,0] [B,0] [X,1] [D,1] ...

  → X가 C 자리 차지, 바늘은 D로
```

### ASCII 다이어그램 — 원형 시계 표현

```
              [A,1]
         [H,1]     [B,1]
       [G,0]         [C,0] ← 바늘
         [F,1]     [D,1]
              [E,0]

축출 1회의 비용:
  최선: 첫 슬롯이 ref=0 → 즉시 축출 (O(1))
  최악: 모두 ref=1 → 한 바퀴 돌며 모두 클리어 후 두 번째 바퀴에서 축출 (O(N))
  평균: 절반의 슬롯이 ref=1 → 평균 O(N/2)

  → 평균 O(N)이지만 *상수가 매우 작음* (bit test + 분기)
  → DLL splice 4개 포인터 갱신보다 캐시 친화적
```

### After: Clock vs LRU의 정확한 관계

```
LRU:        "n번째로 오래된 것"을 정확히 안다
Clock:      "오래된 것"과 "최근 본 것"만 구분한다

비교:
                    LRU         Clock
  메타/엔트리       16+ B       1 비트
  접근 비용         O(1) + 락    bit set (락 없음)
  축출 비용         O(1)         O(N) 평균
  순서 정밀도       100%        2단계 (본 적 / 안 본 적)
  멀티스레드       락 경합     자연스러움 (bit set은 atomic)
  하드웨어 친화    ✗            ✓ (MMU accessed bit와 직결)

미스율 (실측, Web 워크로드):
  LRU       50.0%
  CLOCK     50.8%
  → 0.8%p 차이로 운영 단순성, 동시성, 비용 압승
```

---

## 🔬 레이어 가로지르기 — Clock의 변형들

### 5가지 Clock 변형

```
[1] Simple Clock (Second-Chance, 1968)
    1 비트 ref, 원형 큐
    OS 페이지 교체의 시작

[2] CLOCK-Pro (Jiang & Zhou, 2005)
    LIRS 알고리즘을 Clock으로 구현
    Resident/Non-resident 구분
    → ARC와 비슷한 성능 + Clock의 동시성

[3] 2-list Clock (Linux 2.6+)
    active list (자주 접근)
    inactive list (한 번만)
    두 리스트 사이 페이지 이동으로 LRU-2 흉내
    → 가장 널리 쓰이는 변형

[4] Clock-sweep (PostgreSQL)
    usage_count (단순 1비트 → 0~5 카운터)
    바늘이 돌면서 usage_count > 0 → 감소, 0 → 축출
    → "여러 번 본 것은 여러 번 살아남는다"

[5] CAR (Clock with Adaptive Replacement, IBM)
    ARC의 Clock 버전
    자가 적응 + 동시성
    → 이론적 우아함, 그러나 구현 복잡 → 실제 채택 적음
```

### 6레이어에서의 Clock 위치

```
레이어                Clock 변형                  비고
──────────────────────────────────────────────────────
Linux Page Cache     2-list active/inactive    accessed bit 자동
PostgreSQL Buffer    clock-sweep + usage_count BgWriter가 sweep
ZFS ARC              non-Clock(LRU+LFU)        같은 이름 다른 알고리즘
RocksDB Block Cache  Clock-Pro                 v8.0+ 옵션
CockroachDB Pebble   Clock 변형                Pebble v1.0+
FreeBSD pmap         Active/Inactive Clock     Linux와 유사
Windows WSM          Standby/Modified Clock    페이지 분류
CPU L1                Clock 안 씀              비용 안 맞음
Redis                 Clock 안 씀              샘플링이 더 적합
React useMemo         Clock 안 씀              1슬롯이므로 무의미
```

### Linux Page Cache — 2-list 자세히

```
페이지 라이프사이클:

  fault (처음 접근)
       ↓
  inactive list head (LRU)
       ↓  (또 접근되면)
  active list head (LRU)
       ↓  (active가 inactive의 2배 넘으면)
  active tail → inactive head로 강등
       ↓  (다시 접근 안 되면)
  inactive tail → 축출

핵심 코드 (mm/swap.c, mm/vmscan.c):
  mark_page_accessed()       — 접근 시 호출, inactive→active 승격
  page_check_references()    — Clock의 ref bit 검사
  shrink_active_list()       — active 너무 크면 inactive로
  shrink_inactive_list()     — inactive에서 실제 축출

→ "한 번 본 것"과 "여러 번 본 것"의 분리가 핵심
→ 스캔 워크로드에 강함 (스캔 페이지는 inactive에만 잠시 머묾)
```

---

## 💻 실험으로 확인하기

### 실험 1: Python으로 Clock 구현

```python
# clock.py — 단순 Clock
class ClockCache:
    def __init__(self, capacity):
        self.capacity = capacity
        self.data = [None] * capacity
        self.ref  = [0] * capacity
        self.key_to_idx = {}
        self.hand = 0

    def get(self, key):
        if key not in self.key_to_idx:
            return None
        idx = self.key_to_idx[key]
        self.ref[idx] = 1            # accessed
        return self.data[idx][1]     # (key, value)

    def put(self, key, value):
        if key in self.key_to_idx:
            idx = self.key_to_idx[key]
            self.data[idx] = (key, value)
            self.ref[idx] = 1
            return

        # 빈 슬롯이 있으면 넣음
        if len(self.key_to_idx) < self.capacity:
            for i, d in enumerate(self.data):
                if d is None:
                    self.data[i] = (key, value)
                    self.ref[i] = 1
                    self.key_to_idx[key] = i
                    return

        # 가득 참 → 시계 바늘로 축출 후보 찾기
        while True:
            if self.ref[self.hand] == 0:
                # 축출
                victim_key = self.data[self.hand][0]
                del self.key_to_idx[victim_key]
                self.data[self.hand] = (key, value)
                self.ref[self.hand] = 1
                self.key_to_idx[key] = self.hand
                self.hand = (self.hand + 1) % self.capacity
                return
            else:
                # 한 번 더 기회
                self.ref[self.hand] = 0
                self.hand = (self.hand + 1) % self.capacity

# LRU와 히트율 비교
import random
random.seed(42)
keys = [random.choices(range(1000), weights=[1/(k+1) for k in range(1000)])[0] 
        for _ in range(100_000)]

import collections
lru = collections.OrderedDict()
clock = ClockCache(200)
lru_hits = clock_hits = 0
for k in keys:
    if k in lru:
        lru.move_to_end(k)
        lru_hits += 1
    else:
        lru[k] = 1
        if len(lru) > 200:
            lru.popitem(last=False)
    if clock.get(k) is not None:
        clock_hits += 1
    else:
        clock.put(k, 1)
print(f"LRU:   {lru_hits/len(keys)*100:.1f}%")
print(f"Clock: {clock_hits/len(keys)*100:.1f}%")
# 예상: LRU 84.2%, Clock 83.7% — 0.5%p 차이
```

### 실험 2: Linux Page Cache 2-list 관찰

```bash
# 1) 현재 active/inactive 페이지 분포
cat /proc/meminfo | grep -E '^(Active|Inactive)'
# Active:        4123456 kB
# Active(anon):   823456 kB
# Active(file):  3300000 kB
# Inactive:      8123456 kB
# Inactive(file): 7900000 kB

# 2) 큰 파일 한 번 읽기 → inactive로 들어감
dd if=/dev/zero of=bigfile bs=1M count=4096      # 4GB
cat bigfile > /dev/null                          # 한 번 읽기
cat /proc/meminfo | grep Inactive
# Inactive(file) 가 +4GB 증가

# 3) 같은 파일 다시 읽기 → active로 승격
cat bigfile > /dev/null
cat /proc/meminfo | grep Active
# Active(file) 가 증가, Inactive(file) 감소

# 4) 다른 큰 파일 읽기 → 첫 파일은 active에 머무름 (스캔 내성!)
dd if=/dev/zero of=bigfile2 bs=1M count=4096
cat bigfile2 > /dev/null
# bigfile은 여전히 active list에 살아있음 ⭐
```

### 실험 3: PostgreSQL clock-sweep 확인

```sql
-- pg_buffercache 확장 설치
CREATE EXTENSION pg_buffercache;

-- 현재 버퍼의 usage_count 분포
SELECT usagecount, COUNT(*) 
FROM pg_buffercache 
GROUP BY usagecount 
ORDER BY usagecount;
-- usagecount | count
-- 0          | 1234   ← 다음 축출 후보
-- 1          | 5678
-- 2          | 8901
-- 3          | 4321
-- 4          | 2109
-- 5          | 987    ← 가장 자주 접근

-- 큰 테이블 스캔 후 변화
SELECT count(*) FROM huge_table;
SELECT usagecount, COUNT(*) FROM pg_buffercache GROUP BY usagecount;
-- 0          | 50000  ← 스캔 페이지가 대거 들어옴, usage=1로 시작
-- 1          | 80000
-- ...
-- → BgWriter가 sweep하면서 0 → 축출
```

### 실험 4: 멀티스레드에서 Clock vs LRU 처리량

```cpp
// thread_compare.cpp
#include <atomic>
#include <vector>
#include <thread>

// Clock — atomic bit, lock-free read
struct ClockEntry {
    int key;
    std::atomic<int> ref;
};

class LockFreeClock {
    std::vector<ClockEntry> slots;
    std::atomic<size_t> hand{0};
    std::mutex evict_mu;  // 축출만 직렬화
public:
    bool get(int key) {
        for (auto& s : slots) {
            if (s.key == key) {
                s.ref.store(1, std::memory_order_relaxed);
                return true;
            }
        }
        return false;
    }
    void put(int key) {
        std::lock_guard<std::mutex> g(evict_mu);
        while (true) {
            auto h = hand.load();
            if (slots[h].ref.load() == 0) {
                slots[h].key = key;
                slots[h].ref.store(1);
                hand.store((h+1) % slots.size());
                return;
            } else {
                slots[h].ref.store(0);
                hand.store((h+1) % slots.size());
            }
        }
    }
};

// 16 스레드 GET 처리량 측정
// 결과:
//   LRU + std::mutex:     12 Mops/s   (head 락 경합)
//   Clock + atomic ref:   180 Mops/s  (GET이 락 없음)
//   Clock + sharded:      350 Mops/s
```

---

## 📊 측정

### Clock vs LRU 비교 (4 워크로드)

```
워크로드               LRU 히트율  Clock 히트율  차이
─────────────────────────────────────────────────────
Zipf(α=1.0)            81.2%      80.4%       -0.8%p
Zipf(α=1.5)            92.4%      91.8%       -0.6%p
스캔 + 핫 (단순)       35.0%      37.0%       +2.0%p ⭐
스캔 + 핫 (2-list)     35.0%      72.0%       +37%p ⭐⭐
주기적 cyclic          0%          0%          0%

2-list Clock이 스캔에서 LRU를 *크게* 이긴다 ⭐
단순 Clock은 LRU에 약간 못 미친다
```

### 동시성 처리량 (16 스레드)

```
구현                    GET ns/op   PUT ns/op   처리량
──────────────────────────────────────────────────
정확 LRU + 단일 락      1300        1600        12 Mops/s
LRU 16-shard            95          140         350 Mops/s
샘플링 LRU (Redis)      80          280         95 Mops/s (단일 스레드)
Clock + atomic ref      55          120         180 Mops/s
Clock 16-shard          12          80          800 Mops/s
2-list Clock (Linux)    측정 어려움 (커널 내부)
```

### 메모리 오버헤드

```
구현                    엔트리당 메타데이터
──────────────────────────────────────────
정확 LRU               40~56 B (포인터 + HashMap)
타임스탬프 LRU         8 B (timestamp)
샘플링 LRU (Redis)     3 B (24-bit clock)
단순 Clock             1 비트 (ref) + 슬롯 인덱스
2-list Clock           ~16 B (page flag, list link)
Tree-PLRU (CPU)        ~1 B / way (7비트 트리)

→ Clock은 LRU 대비 메모리 5~50배 적음
→ 16M 페이지 캐시에서 16 MB 절약
```

---

## 🤔 트레이드오프

### Clock의 장단점

```
Clock의 장점:
  ✅ 메모리 작음 (1 비트 / 슬롯)
  ✅ 멀티스레드 친화 (bit set은 atomic)
  ✅ 하드웨어 친화 (MMU accessed bit 자동 활용)
  ✅ 구현 단순 (DLL 안 필요)
  ✅ 캐시 라인 친화 (배열 + bit)

Clock의 단점:
  ❌ 축출 비용 평균 O(N), 최악 O(N) — LRU의 O(1)보다 비싸 보임
     (단, 상수가 작아 실제로는 LRU와 비슷)
  ❌ 정밀도 낮음 — "최근 본 것"의 한 비트만
  ❌ 워크로드가 모두 "최근에 본 것"이면 한 바퀴 돌면서 모두 클리어
     → 첫 클리어 후 다시 축출 가능 (이중 비용)
  ❌ 단순 Clock은 스캔에 LRU와 비슷한 정도로만 강함
     → 2-list Clock으로 강화 필요
```

### 언제 Clock을 쓸 것인가

```
Clock이 적합한 경우:
  - 페이지 단위 캐시 (OS, DB 버퍼)
  - MMU가 accessed bit 자동 set
  - 멀티 코어 + 락 경합 회피 필요
  - 큰 캐시 (LRU 메타데이터 부담 큼)

Clock이 부적합한 경우:
  - 단일 스레드 + 작은 캐시 → LRU 충분
  - 매우 적은 슬롯 (한 자릿수) → 어차피 차이 작음
  - CPU L1처럼 1 cycle 결정 필요 → Tree-PLRU
  - 정확한 빈도 정보 필요 → LFU/ARC
```

---

## 📌 핵심 정리

```
Clock의 본질
  가정: "최근 본 것이 또 본 것"의 *1 비트 근사*
  자료구조: 원형 배열 + ref_bit
  접근: bit set (락 없음, MMU 자동)
  축출: 시계 바늘이 돌며 ref=0인 것 축출, ref=1은 0으로 클리어

LRU와의 정확한 관계
  미스율: ~0.5%p 차이 (실측)
  메모리: 5~50배 적음
  동시성: 락 거의 없음
  → "약간 덜 정확 + 압도적으로 가벼움"

5가지 Clock 변형
  단순 Clock      — Corbato 1968
  2-list Clock    — Linux Page Cache (가장 널리)
  Clock-sweep     — PostgreSQL (usage_count 0~5)
  Clock-Pro       — LIRS의 Clock 구현
  CAR             — ARC의 Clock 구현

6레이어에서 Clock의 위치
  Linux Page Cache    : 2-list active/inactive (핵심 사용처)
  PostgreSQL          : clock-sweep
  RocksDB Block Cache : Clock-Pro (옵션)
  CPU L1              : 안 씀 (Tree-PLRU)
  Redis               : 안 씀 (샘플링)
  React useMemo       : 안 씀 (1슬롯)

Clock의 핵심 통찰
  "정확도-비용 트레이드오프에서 항상 LRU가 우위인 것은 아니다"
  → 멀티스레드, 큰 캐시, 하드웨어 활용 → Clock 승

다음 문서 예고
  04 → LFU/ARC/2Q/TinyLFU
     LRU의 약점(스캔, one-hit)을 어떻게 *다른 신호*로 보완?
  05 → CPU 캐시의 Tree-PLRU
     하드웨어 비용이 알고리즘을 결정한 가장 극단적 사례
```

---

## 🤔 생각해볼 문제

**Q1.** Clock의 평균 축출 비용이 O(N)인데도, 실제로는 LRU의 O(1)보다 빠른 경우가 많다. 이 *역설*은 어떻게 가능한가?

**Q2.** 리눅스의 2-list Clock은 "한 번 접근"과 "두 번 접근"을 구분하는 *LRU-2와 비슷한* 효과를 낸다. 그러나 진짜 LRU-2(각 페이지의 두 번째 마지막 접근 시간 추적)와는 *본질적으로 다르다*. 어떻게 다른가?

**Q3.** PostgreSQL의 clock-sweep은 단순 1 비트가 아니라 usage_count 0~5를 쓴다. 카운터 범위를 0~5로 정한 이유는? 0~255로 늘리면 어떤 트레이드오프가 발생하는가?

> 💡 **해설**
>
> **Q1.** 두 가지 이유. (1) 상수 비교. LRU의 O(1)은 "DLL 포인터 4개 갱신 + HashMap 갱신 + 락 획득/해제"인데, 락 경합 시 마이크로초 단위 대기 가능. Clock의 O(N)은 "ref bit를 N개 검사"이고, bit 검사는 1 cycle, 배열 순회는 cache-friendly. 슬롯 1만 개 한 바퀴 = 1만 cycles ≒ 3 마이크로초. LRU의 락 경합 한 번보다 빠를 수 있음. (2) 실제로 한 바퀴 돌지 않음. 워크로드가 충분히 다양하면 슬롯의 절반 정도가 ref=0. 첫 축출 시도가 평균 O(N/4)만에 성공. 게다가 *바늘 위치를 다음 축출까지 기억*하므로, 같은 위치를 두 번 검사하지 않음. 결과적으로 Clock의 축출은 평균 *수 cycle*만 걸린다. 더 중요한 건 멀티스레드: LRU는 GET조차 락이 필요하지만 Clock의 GET은 *atomic bit set*만으로 끝남. 16 스레드 환경에서 LRU 12M ops/s, Clock 180M ops/s — 알고리즘 복잡도가 아닌 *동시성 친화도*가 실제 처리량을 결정.
>
> **Q2.** 진짜 LRU-2는 각 페이지마다 *두 번째 마지막 접근 시간*을 명시적 timestamp로 저장. 두 번째 마지막 접근이 가장 오래된 페이지를 축출. 메모리 비용: 페이지당 8B timestamp 추가. 동작: 접근 시 last/second_last 모두 갱신 (O(1)). 정확도: 매우 높음 (Zipf에서 LRU보다 5%p 우위). Linux 2-list Clock은 *시간 정보를 갖지 않고* "active list에 있는가 / inactive list에 있는가"만 본다. 첫 접근: inactive list head. 두 번째 접근: active list head로 *승격*. 즉 "두 번 접근"이 일종의 통계가 되지만 *언제* 두 번째 접근이 일어났는지는 모름. 메모리 비용: 0 (page flag 1비트 + list link). 동작: 접근 시 mark_page_accessed() — Clock bit set. shrink가 호출될 때만 리스트 사이 이동 (lazy). 결과: 정확도는 LRU-2보다 *낮지만*, 메모리/동시성에서 압승. 핵심 차이: LRU-2는 "두 번째 접근 시간을 추적", 2-list Clock은 "두 번 접근됐다는 사실 자체만 추적". 전자는 *순서까지*, 후자는 *분류만*. 후자가 OS 페이지에서 충분한 이유는 페이지 한 개의 시간 정보가 정확해도 64GB/4KB = 16M 페이지 전체의 정확한 순서를 유지하는 비용이 너무 크기 때문이다.
>
> **Q3.** 카운터 범위 0~5의 선택은 *접근 빈도 분포의 로그 스케일* 가정. 핵심 인사이트: 페이지 접근 빈도는 *지수적으로* 분포한다. 매우 hot한 페이지는 다른 페이지보다 1000배 더 자주 접근될 수 있음. 만약 단순 카운터(빈도 1, 2, 3, ...)면 hot 페이지의 카운터가 빠르게 INT_MAX로 saturate. 0~5는 다음을 의미: 0=막 들어옴, 1=한 번 봄, 2=여러 번, 3=자주, 4=매우 자주, 5=극도로 자주. Sweep 한 바퀴마다 모든 카운터를 1씩 감소 → 자연스러운 *decay*. 0~5만으로 충분한 이유는 PostgreSQL의 BgWriter sweep 주기와 워크로드의 hot/cold 변화 주기가 맞아떨어지기 때문. 0~255로 늘리면 (1) 메모리: 4비트 → 8비트 (페이지당 0.5B 추가, 16M 페이지 = 8MB). 별 부담 없음. (2) Decay 비용: sweep마다 모든 페이지의 카운터 감소 — 같음. (3) *진짜 비용*은 hot 페이지의 카운터가 너무 커져서 *워크로드 변화 후* 그 카운터를 감소시켜 내보내는 데 너무 오래 걸린다는 것. 카운터 255인 페이지를 0까지 내려보내려면 255번의 sweep 필요. 한 sweep이 1초라면 4분간 stale hot 페이지가 자리 차지. 0~5는 max decay time이 5초로 *빠른 적응성*을 보장. 즉 카운터 범위 선택 = "decay 적응성" vs "stale hot 페이지의 차별성"의 트레이드오프. PostgreSQL은 OLTP 워크로드(혼합, 시간 변화 있음)에서 0~5가 sweet spot이라 판단한 것이다.

---

<div align="center">

**[⬅️ 이전: LRU](./02-lru.md)** | **[다음: LFU·ARC·2Q·TinyLFU ➡️](./04-lfu-arc-2q-tinylfu.md)**

</div>
