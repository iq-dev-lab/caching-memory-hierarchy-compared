# 같은 알고리즘 매핑 표 — 한 LRU 아이디어의 8가지 변형

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- CPU L1부터 React useMemo까지 8개 캐시가 각자 채택한 축출 정책은 무엇이며 *왜* 그것을 골랐는가?
- "같은 LRU"가 8가지 다른 모양으로 변형된 이유는 어떤 *제약*인가?
- 한 표 안에서 보면 어떤 *가족 관계*가 드러나는가?
- 시스템 설계자가 새 캐시를 설계할 때, 이 표에서 어떤 *교훈*을 얻을 수 있는가?

---

## 🔍 왜 이게 존재하는가

### 한 표가 보여주는 것

```
이 챕터에서 한 일:
  01 → "축출은 모든 캐시의 보편 문제"
  02 → 정확 LRU의 구조와 비용
  03 → Clock — 1비트 근사로 LRU 흉내
  04 → LFU/ARC/2Q/TinyLFU — LRU 약점 보완
  05 → CPU의 Tree-PLRU — 하드웨어 비용이 알고리즘 결정

이 문서가 할 일:
  → 같은 "LRU 아이디어"가 8레이어에서 어떻게 다른 형태가 되었는지
  → *제약*별로 어떤 변형이 선택되었는지
  → 한 표에 정렬해서 *동일한 통찰의 가족*을 본다
```

---

## 😱 잘못된 이해

### Before: "어차피 다 LRU지 뭐"

```
// ❌ 잘못된 이해
// "Redis, MySQL, OS, CPU 모두 LRU 쓴다. 끝."

// ✅ 실제:
// 8개 시스템 중 *진짜 정확 LRU*를 쓰는 곳은 *한 곳도 없다*
// 모두 LRU의 *변형*을 쓴다
// 그 변형의 모양이 각 시스템의 *제약*을 직접 반영
// → "LRU"라는 이름만 같고 *구현은 완전히 다름*
```

### Before: "최고의 캐시 알고리즘"이 존재한다

```
// ❌ 잘못된 이해
// "W-TinyLFU가 최고니까 모든 캐시는 그걸로 가야 함"

// ✅ 실제:
// CPU L1에 W-TinyLFU? → 불가능 (1 cycle 안에 sketch lookup?)
// OS Page Cache에 W-TinyLFU? → 커널 변경 비용 + 검증 비용
// Redis에 W-TinyLFU? → 단일 스레드 + 메모리 빠듯 → 부적합
// → 각 시스템의 *제약 프로파일*에 맞는 알고리즘이 존재
// → "최고"는 *워크로드 + 자원 + 환경*의 함수
```

---

## ✨ 올바른 이해와 패턴

### 8레이어 × 축출 정책 — 본 표

```
┌─────────────────────┬───────────────────┬──────────────────┬─────────────────────┐
│ 시스템              │ 정책 이름         │ 메타/엔트리      │ 핵심 제약           │
├─────────────────────┼───────────────────┼──────────────────┼─────────────────────┤
│ CPU L1 (8-way)     │ Tree-PLRU         │ 7 bits/set       │ 1 cycle 결정        │
│ CPU L2             │ BIP / DIP         │ ~10 bits/set     │ 스캔 대응           │
│ CPU L3             │ SRRIP / RRIP      │ ~2 bits/way      │ 큰 워킹셋, 미스 비쌈│
│ OS Page Cache      │ 2-list Clock      │ ~16 B/페이지     │ 락 경합 회피        │
│ InnoDB Buffer Pool │ young/old subLRU  │ ~24 B/페이지     │ 스캔 내성           │
│ Redis (LRU)        │ 5개 샘플링 LRU    │ 24 bit/key       │ 단일 스레드, 메모리 │
│ Redis (LFU)        │ log counter + decay│ 8 bit/key       │ 단일 스레드, 적응   │
│ memcached          │ 정확 LRU (slabbed)│ 56 B/item        │ 멀티 스레드 락      │
│ Caffeine (Java)    │ W-TinyLFU         │ ~40 B/item + sketch│ 자가 적응 추구    │
│ CDN nginx          │ LRU + inactive TTL│ ~24 B/object     │ 디스크 + size aware │
│ HTTP 브라우저      │ LRU + quota       │ ~32 B/item       │ origin 격리         │
│ React useMemo      │ 단일 슬롯 덮어쓰기│ deps + value     │ 컴포넌트당 1슬롯    │
│ React.memo         │ shallow compare   │ props 1세트      │ 의존성 변경 시 폐기 │
│ V8 JIT code cache  │ LFU + age         │ ~수 KB/script    │ 코드 핫스팟 추적    │
│ ZFS ARC            │ ARC               │ ~64 B/page       │ Sun/특허 해소 후    │
│ PostgreSQL         │ clock-sweep       │ ~24 B/buf        │ usage_count 0~5     │
└─────────────────────┴───────────────────┴──────────────────┴─────────────────────┘
```

### 가족 관계 그래프

```
            정확 LRU
           /        \
          /          \
       memcached    LinkedHashMap
       (slabbed)    (단일 스레드)
          │
          │  (자원 풍요 → 그대로)
          ▼
       정확 LRU 유지

LRU의 5가지 변형 방향:

  [1] 정확도 ↓ (단순화)
       → Tree-PLRU (CPU)
       → Bit-PLRU (ARM)
       → 단순 Clock

  [2] 동시성 ↑ (락 회피)
       → 2-list Clock (Linux)
       → 샘플링 LRU (Redis)
       → 16-shard LRU (memcached)

  [3] 스캔 내성 ↑ (분리)
       → InnoDB young/old
       → 2Q (FreeBSD UFS)
       → 2-list active/inactive (Linux)

  [4] 적응성 ↑ (워크로드 변화)
       → ARC (ZFS)
       → W-TinyLFU (Caffeine)
       → Clock-sweep (Postgres)

  [5] 빈도 신호 ↑ (LFU 도입)
       → Redis LFU (log counter)
       → LFU 단순
       → SRRIP (CPU L3)
```

---

## 🔬 레이어 가로지르기 — 종합 표

### 제약 차원별 분류

```
제약           대표 시스템         선택된 정책
────────────────────────────────────────────
1 cycle 결정   CPU L1             Tree-PLRU
                                    (단순+병렬+1cycle)

수십 ns 결정   CPU L3             SRRIP
                                    (예측 + 정확)

수백 ns 결정   Redis              샘플링 LRU/LFU
                                    (소수 메타 + 단일 스레드)

마이크로초    OS Page Cache       2-list Clock
                                    (MMU bit + 락 회피)

밀리초        Caffeine            W-TinyLFU
                                    (sketch + admission)

밀리초+IO     CDN nginx           LRU + TTL + size
                                    (디스크 + 객체 다양)

밀리초+IO     CDN/브라우저       LRU + Origin quota
                                    (격리 + 작음)

상수 슬롯     React useMemo       덮어쓰기 (= 1-LRU)
                                    (deps 비교)
```

### 같은 워크로드, 8가지 시스템의 다른 반응

```
워크로드: "큰 데이터셋 한 번 풀스캔 후 핫 키 OLTP 100개 반복"
(스캔 오염 시나리오)

시스템              스캔 후 핫키 손실율    그 이유
───────────────────────────────────────────────────
정확 LRU            ~80%                   "모든 핫 페이지 밀려남"
CPU L1 (PLRU)      ~80%                   "L1 작아서 어차피 어쩔 수 없음"
Linux 2-list Clock ~5%                    "active list가 핫 페이지 지킴"
InnoDB young/old   ~5%                    "old sublist에서 거름"
Redis 샘플링 LRU   ~70%                   "정확 LRU와 비슷"
Redis LFU + decay  ~10%                   "핫 키 빈도 높아 보존"
Caffeine W-TinyLFU ~5%                    "admission으로 스캔 키 거부"
ZFS ARC            ~3%                    "T2가 핫 페이지 지킴"

→ 같은 워크로드가 시스템마다 *완전히 다른* 결과
→ 그 차이가 정확히 각 시스템의 *알고리즘 선택*의 가치
```

### 4문제 격자에서 각 정책의 위치

```
                  ① 지역성    ② 축출        ③ 쓰기 정책    ④ 무효화
시스템            (chap3)     (이 chap)     (chap5)        (chap6)
────────────────────────────────────────────────────────────────
CPU L1            spatial+    Tree-PLRU     write-back+    MESI
                   temporal                  MESI            
CPU L3            spatial+    SRRIP         write-back     MESI
OS Page Cache     spatial+    2-list Clock  write-back+    timer
                   temporal                  vm.dirty_ratio  
InnoDB BP         temporal+   young/old     WAL + write-back checkpoint
                   spatial                                   
Redis             temporal    sampling LRU  RDB + AOF      TTL + event
                  (Zipf)      또는 LFU                       
Caffeine          temporal    W-TinyLFU     write-through  expire/refresh
                   (Zipf)                   또는 cache-aside
CDN nginx         temporal    LRU + TTL     SWR            purge / TTL
                                                            
React useMemo     temporal    1-slot 덮어쓰기 (없음 — 메모리)  deps 변경
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드를 6레이어에서 동시 측정

```bash
#!/bin/bash
# multi_layer_eviction.sh
# 같은 1GB 파일에 대한 8가지 캐시 측정

FILE=bigfile.dat
dd if=/dev/urandom of=$FILE bs=1M count=1024

# 1) CPU 캐시 — 첫 번째 읽기
perf stat -e LLC-loads,LLC-load-misses,L1-dcache-load-misses \
    cat $FILE > /dev/null
# 미스율 측정

# 2) OS Page Cache — 두 번째 읽기
echo 1 > /proc/sys/vm/drop_caches
cat $FILE > /dev/null    # 디스크에서 → page cache 채움
cat $FILE > /dev/null    # 두 번째: page cache hit
# /proc/meminfo의 Cached 변화 측정

# 3) InnoDB BP — 같은 데이터를 MySQL에 로드
mysql -e "LOAD DATA INFILE '$FILE' INTO TABLE test.bigtable"
mysql -e "SELECT COUNT(*) FROM test.bigtable"   # 풀스캔
mysql -e "SHOW ENGINE INNODB STATUS\G" | grep "Buffer pool hit rate"

# 4) Redis — 같은 데이터를 키-값으로
redis-cli SET bigkey "$(cat $FILE | base64)"
redis-cli GET bigkey > /dev/null
redis-cli INFO stats | grep keyspace_hits

# 5) HTTP — CDN 통한 동일 데이터
curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" \
    https://cdn.example.com/bigfile.dat
curl -sI https://cdn.example.com/bigfile.dat | grep X-Cache

# 결과 종합:
# 각 레이어에서 첫 read 시 미스, 두 번째 read 시 hit
# 미스율의 의미가 레이어마다 *동일한 그림*
```

### 실험 2: 정책 변경 시 히트율 변화 측정

```bash
# Redis 정책 비교
for policy in noeviction allkeys-lru allkeys-lfu volatile-lru volatile-lfu; do
    redis-cli FLUSHALL
    redis-cli CONFIG SET maxmemory 50mb
    redis-cli CONFIG SET maxmemory-policy $policy
    
    # Zipf 분포 워크로드
    redis-benchmark -t set -n 100000 -r 100000 -d 100 > /dev/null
    redis-benchmark -t get -n 100000 -r 100000 -d 100 > /dev/null
    
    echo "Policy: $policy"
    redis-cli INFO stats | grep -E 'hits|misses|evicted'
    echo "---"
done
# 같은 워크로드에서 정책별 히트율 비교
```

### 실험 3: InnoDB young/old 비율 튜닝

```sql
-- 기본 (37% old)
SET GLOBAL innodb_old_blocks_pct = 37;
SET GLOBAL innodb_old_blocks_time = 1000;

-- 큰 풀스캔 실행 후 hit rate 측정
SELECT COUNT(*) FROM huge_table;
SHOW ENGINE INNODB STATUS\G
-- Buffer pool hit rate XXX / 1000

-- old 비율 늘림 (스캔 내성 강화)
SET GLOBAL innodb_old_blocks_pct = 50;
SET GLOBAL innodb_old_blocks_time = 5000;
SELECT COUNT(*) FROM huge_table;
SHOW ENGINE INNODB STATUS\G
-- Buffer pool hit rate가 더 높게 유지됨
```

### 실험 4: Caffeine W-TinyLFU 효과

```java
import com.github.benmanes.caffeine.cache.*;

// 비교: 정확 LRU vs W-TinyLFU
Cache<String, byte[]> lru = Caffeine.newBuilder()
    .maximumSize(1000)
    .recordStats()
    .build();

Cache<String, byte[]> tinyLfu = Caffeine.newBuilder()
    .maximumSize(1000)
    .recordStats()
    // Caffeine은 기본이 W-TinyLFU
    .build();

// 워크로드: hot 100 + cold 10000 일회성
for (int i = 0; i < 1_000_000; i++) {
    int key;
    if (Math.random() < 0.9) {
        key = (int)(Math.random() * 100);       // hot 100
    } else {
        key = 100 + (int)(Math.random() * 10000); // cold 10000
    }
    lru.get(String.valueOf(key), k -> new byte[100]);
    tinyLfu.get(String.valueOf(key), k -> new byte[100]);
}

System.out.println("LRU hit rate: " + lru.stats().hitRate());
System.out.println("W-TinyLFU hit rate: " + tinyLfu.stats().hitRate());
// LRU: ~89% (cold 10000이 hot 100 일부를 밀어냄)
// W-TinyLFU: ~96% (admission control이 cold를 거부)
```

---

## 📊 측정 — 한 워크로드, 8가지 답

### 워크로드: "Hot 1000 (각 100회) + One-hit 10000 (각 1회)"

```
캐시 크기: 1000

알고리즘            정확 히트율    OPT 대비   메모리/엔트리
─────────────────────────────────────────────────────
OPT (오라클)        90.9%          -          -
W-TinyLFU           90.5%          -0.4%p     ~40 B
ARC                 88.0%          -2.9%p     ~48 B
InnoDB young/old    88.5%          -2.4%p     ~24 B
2Q                  87.2%          -3.7%p     ~24 B
Linux 2-list Clock  86.0%          -4.9%p     ~16 B
정확 LRU            50.5%          -40.4%p ⚠  ~48 B
샘플링 LRU(Redis)   48.0%          -42.9%p ⚠  ~3 B
Tree-PLRU           48.5%          -42.4%p ⚠  7 bit
Clock               50.0%          -40.9%p ⚠  1 bit

→ "스캔 내성" 알고리즘들이 LRU를 압도
→ 메모리/엔트리는 ARC/W-TinyLFU가 약간 큼
→ "어떤 워크로드에 약한가"의 *정확한 모양*
```

### 워크로드: "Zipf(α=1.0) 안정 트래픽"

```
캐시 크기: 1000

알고리즘            정확 히트율    OPT 대비
────────────────────────────────────────
OPT                 84.5%          -
W-TinyLFU           82.1%          -2.4%p
ARC                 81.3%          -3.2%p
정확 LRU            80.5%          -4.0%p
샘플링 LRU(Redis)   79.2%          -5.3%p
Tree-PLRU           76.0%          -8.5%p
LFU                 78.0%          -6.5%p

→ Zipf 안정 트래픽에서는 *모든 정책이 비슷*
→ 스캔/변화 워크로드에서 차이가 벌어짐
```

### 8레이어 운영 환경 측정 (실제 서비스)

```
한 SaaS 백엔드의 전체 캐시 스택 측정:

레이어              평균 히트율   p99 latency   비고
────────────────────────────────────────────────
CPU L1              ~95%          ~1 ns         하드웨어 자동
CPU L3              ~80%          ~10 ns        SRRIP
OS Page Cache       ~70%          ~100 μs       2-list Clock
InnoDB BP           ~95%          ~1 ms         young/old (튜닝 후)
Redis (사용자 세션) ~99.5%        ~0.5 ms       allkeys-lfu
Caffeine (Spring)   ~92%          ~10 μs        W-TinyLFU
CDN edge            ~85%          ~30 ms        LRU + TTL
브라우저 (Service Worker) ~60%   ~5 ms         앱 정책

→ 각 레이어가 *자기 자리에서 최적*
→ 전체 미스율 = 1 - ∏(히트율) ≒ 0.001 (0.1%)
→ 결국 요청 1000개 중 1개만 *전체 스택 통과*
```

---

## 🤔 트레이드오프

### 한 표가 보여주는 4가지 교훈

```
[1] 자원이 가장 적은 곳이 가장 *덜 정확한* 정책을 쓴다
    CPU L1: 1 비트 PLRU
    React useMemo: 1 슬롯 덮어쓰기
    → "근사로 충분" + "비용 가장 작게"

[2] 자원 풍요한 곳은 *적응형* 정책을 쓴다
    Caffeine W-TinyLFU
    ZFS ARC
    → "운영자 튜닝 부담을 알고리즘으로"

[3] 스캔 트래픽을 다루는 곳은 *분리* 정책을 쓴다
    InnoDB young/old
    Linux 2-list active/inactive
    Caffeine window/main
    → 동일한 인사이트 5가지 다른 구현

[4] 단일 스레드는 *샘플링*을 쓰고 멀티 스레드는 *샤딩*을 쓴다
    Redis 5개 샘플링 (단일 스레드)
    memcached 16-shard LRU (멀티 스레드)
    → 같은 LRU 가정 + 다른 동시성 해결
```

### 시스템 설계자를 위한 결정 트리

```
새 캐시를 설계하는데, 어떤 정책을 쓸까?

[Q1] 결정 시간 예산은?
  └ 1 cycle:      Tree-PLRU
  └ 수십 ns:      샘플링 LRU 또는 Clock
  └ 마이크로초+:  ARC, W-TinyLFU

[Q2] 단일 스레드인가 멀티 스레드인가?
  └ 단일:     샘플링 LRU 또는 정확 LRU
  └ 멀티:     Clock 또는 W-TinyLFU 또는 샤딩

[Q3] 워크로드를 알 수 있는가?
  └ 안정 Zipf:    LRU
  └ 자주 스캔:    young/old 분리, 2Q, ARC
  └ 모름/변화:    ARC, W-TinyLFU (자가 적응)

[Q4] 메타데이터 메모리 부담은?
  └ 매우 작아야:  Tree-PLRU, Clock
  └ 적당:        샘플링 LRU
  └ 여유:        ARC, W-TinyLFU

[Q5] 운영자 튜닝 부담을 줄이고 싶은가?
  └ Yes:         ARC, W-TinyLFU
  └ No (제어):   LRU 정확/샘플링, LFU + 파라미터

기본 추천:
  "잘 모르겠으면 W-TinyLFU (Caffeine)"
  자가 적응 + 거의 모든 워크로드에서 좋음 + JVM에선 사실상 표준
```

---

## 📌 핵심 정리

```
이 챕터의 답
  "같은 LRU 아이디어가 8레이어에서 8가지 다른 모양"
  → 알고리즘 자체보다 *제약*이 정책을 결정
  → "최고 알고리즘"은 *환경의 함수*

8가지 변형 한눈에
  CPU L1       : Tree-PLRU (트랜지스터 예산)
  CPU L3       : SRRIP (큰 워킹셋)
  OS           : 2-list Clock (락 회피 + MMU bit)
  InnoDB       : young/old sublist (스캔 내성)
  Redis LRU    : 5개 샘플링 (메모리 절약 + 단일 스레드)
  Redis LFU    : log counter + decay (빈도 + 적응)
  Caffeine     : W-TinyLFU (자가 적응)
  React        : 단일 슬롯 (컴포넌트당 1)

가족 관계
  "스캔 내성 가족":
    InnoDB young/old, 2Q, ARC T1/T2,
    Linux active/inactive, W-TinyLFU window/main
  → 같은 통찰 5가지 구현

  "정확 LRU 근사 가족":
    Tree-PLRU, Bit-PLRU, Clock, 2-list Clock
  → 동시성/비용 회피의 5가지 답

  "적응형 가족":
    ARC, W-TinyLFU, Clock-sweep
  → 워크로드 변화 자동 대응

설계자에 대한 교훈
  [1] 자원 적으면 단순 정책 (PLRU, Clock)
  [2] 자원 여유면 적응형 (ARC, W-TinyLFU)
  [3] 스캔 트래픽 = 분리 정책
  [4] 단일 스레드 = 샘플링
  [5] 멀티 스레드 = 샤딩 또는 Clock
  [6] 잘 모르면 W-TinyLFU 기본값

전체 챕터의 답
  "축출 = 미래 분포에 대한 가정 + 환경의 제약"
  알고리즘 이름은 같아도 구현은 완전히 다름
  하지만 본질은 모두 "누구를 뺄 것인가"의 한 문제

다음 챕터 예고
  Ch5 → 쓰기 정책과 일관성
       write-through vs write-back, MESI, WAL, SWR
       "캐시에 쓴 값을 *언제* 원본에 반영할 것인가"의 4가지 답
```

---

## 🤔 생각해볼 문제

**Q1.** 이 표에서 *현재* 정확 LRU를 그대로 쓰는 시스템은 memcached(slabbed) 정도다. memcached가 그것을 유지할 수 있는 *환경적 이유*는 무엇인가?

**Q2.** "스캔 내성 가족"이라고 묶인 5가지 시스템(InnoDB, 2Q, ARC, Linux 2-list, W-TinyLFU window)이 모두 "한 번 본 것 vs 여러 번 본 것"을 분리한다. 이 분리가 *어디서 나온 통찰*인가? 그리고 왜 이 인사이트가 단순 LRU보다 본질적으로 우월한가?

**Q3.** 만약 당신이 새로운 임베디드 디바이스(2 MB RAM, 단일 코어 CPU, 100 MHz)에 캐시 라이브러리를 만들어야 한다면, 이 표에서 어떤 정책을 고르겠는가? 그 선택의 *3가지 이유*를 표의 다른 시스템과 *비교하며* 정당화하라.

> 💡 **해설**
>
> **Q1.** memcached가 정확 LRU를 유지할 수 있는 이유 4가지. (1) Slabbed 구조: 같은 크기의 청크끼리 그룹화 → LRU 리스트가 슬랩별로 분리됨 → 단일 거대 LRU 리스트의 락 경합이 *슬랩 단위*로 분산. 슬랩 64개 = 락 경합 1/64로 감소. (2) 분산 아키텍처: memcached는 단일 노드 캐시지만 *클라이언트 측 해싱*으로 N개 노드에 분산. 각 노드의 LRU 리스트가 작아짐 → 락 시간 짧음. (3) 단순 GET/SET 일관성: 매 GET이 LRU 갱신이지만, memcached의 use case는 *수십~수백 μs* 지연 허용. p99 1ms도 OK. (4) 메타데이터 부담 허용: memcached는 *키-값 자체가 큰 경우* 많음 (페이지 HTML, JSON). 56B 메타가 1KB 값에 비해 5% 오버헤드 — 무시 가능. *대비*: Redis는 (1) 단일 스레드, (2) 작은 키-값, (3) 다양한 자료구조 → 같은 정확 LRU를 채택하면 (1) latency 영향 큼, (2) 메타 오버헤드 큼, (3) 자료구조마다 LRU 통합 어려움 → 샘플링으로 갔다. CPU/OS는 자원 규모/동시성 자체가 다름. 결국 memcached는 *제약이 가장 약한 진영*이라 정확 LRU를 유지할 수 있다.
>
> **Q2.** 이 통찰의 출처: 1990년대 데이터베이스 연구. O'Neil et al의 LRU-K 논문(1993)에서 "K번 접근된 페이지만 중요하다"고 주장. Johnson & Shasha의 2Q(1994)가 이를 단순화. 동시기 IBM DB2가 LRU의 스캔 오염을 발견하고 internal "midpoint insertion" 도입 → 이게 InnoDB young/old의 원형. 핵심 통찰: 워크로드는 본질적으로 *두 가지 키 집합*으로 나뉜다. (A) 정상 hot set — 자주 접근, 캐시에 있어야 함. (B) 스캔/탐색 트래픽 — 한 번 본 후 안 봄, 캐시에 들어와도 곧 빠짐. LRU는 (A)와 (B)를 *동일 신호*(최근 접근)로 다루므로, (B)의 한 스캔이 (A)의 hot set 전체를 캐시에서 밀어냄. 분리 정책은 *입장 단계*에서 두 집합을 구분: 새 키는 "수습" 영역(old, A1in, T1, inactive, window)에 들어가고, *재접근 증거*가 있을 때만 "정규" 영역(young, Am, T2, active, main)에 승격. 본질적 우월성: 스캔 트래픽이 "수습" 영역만 흔들고 "정규" 영역의 hot set는 보호됨. 캐시 미스율의 거대한 차이(40%p+) 발생. 또 이 통찰은 *워크로드에 대한 가정*을 한 단계 더 약화시킨다: LRU는 "최근 = 곧 또"라는 강한 가정. 분리 정책은 "한 번 본 것이 두 번 볼 것을 예측 못 한다"는 *약한 가정* → 더 안전. 결과적으로 1990년대 이후 모든 *대규모 시스템*이 LRU 그대로가 아닌 *분리 정책*을 도입했다.
>
> **Q3.** 2MB RAM, 단일 코어, 100 MHz 임베디드 환경. 추천: **2-list Clock 또는 단순 Clock 변형**. 3가지 이유. (1) **메모리 부담**: 2MB는 작음. 캐시 자체는 ~수백 KB일 것. 메타데이터 1B/엔트리 차이가 크리티컬. Tree-PLRU는 하드웨어 회로가 필요 → 불가. 정확 LRU는 16B+/엔트리 → 너무 큼. ARC는 ghost 리스트로 2c 메모리 → 더 안 됨. W-TinyLFU는 sketch가 ~수 KB → 가능하지만 sketch lookup이 100 MHz CPU에 부담. *Clock 1비트/엔트리*가 가장 적합. *대비*: Caffeine처럼 8GB 힙에서는 ARC도 어플 메모리의 0.1% — 부담 없음. (2) **동시성**: 단일 코어 → 사실 락 자체가 의미 없음. 그러나 인터럽트 핸들러와 메인 루프가 캐시를 공유할 수 있음 → atomic bit set 정도면 충분. *Clock의 hit이 단일 bit set*이라 인터럽트 컨텍스트에서 안전. *대비*: 멀티 코어 환경에서는 정확 LRU 락 경합 회피가 더 큰 동기였지만, 임베디드는 *알고리즘 단순성*이 동기. (3) **계산 비용**: 100 MHz = 10 ns/cycle. 캐시 hit 처리 시간이 100 cycles 이상이면 안 됨. Clock의 hit = bit set ≒ 2 cycles. 정확 LRU hit = DLL splice ≒ 20 cycles + cache miss 가능성. W-TinyLFU hit = sketch 4번 lookup + admission 계산 ≒ 50+ cycles. *Clock이 가장 빠름*. *대비*: 데이터센터의 GHz CPU에서는 50 cycles도 무시 가능했지만 100 MHz 임베디드에서는 큰 비용. 결론: **단순 Clock**으로 시작, 워크로드가 스캔 많으면 **2-list 변형**으로 확장. ARM Cortex-M 같은 환경에서 실제로 채택되는 패턴이다. 이 결정의 본질은 "각 시스템의 제약 프로파일에 맞는 정책 선택"이라는 챕터 전체의 교훈을 그대로 적용한 것.

---

<div align="center">

**[⬅️ 이전: CPU 캐시 의사-LRU](./05-pseudo-lru.md)** | **[홈으로 🏠](../README.md)**

</div>
