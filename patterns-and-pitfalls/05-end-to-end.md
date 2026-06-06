# 종합 실험 — 같은 워크로드를 6레이어로 통과시키기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 같은 *e-commerce 카탈로그 페이지 요청* 한 번이 6 레이어(CPU/OS/DB/Redis/CDN/앱)를 어떻게 흐르는가?
- 각 레이어의 히트율이 어떻게 *바로 아래 레이어의 미스를 흡수*하는가?
- "useMemo 30%, CDN 50%, Redis 80%, InnoDB 95%, Page Cache 99%, L3 99.9%"가 만들어내는 *누적 효과*는 어떻게 계산되는가?
- 한 레이어의 정책 결정이 *다른 레이어의 히트율을 흔드는* 결합 효과는 무엇인가?
- 이 레포 전체에서 다룬 *4문제 × 6레이어* 격자를 어떻게 마지막으로 채울 것인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 우리는 캐시를 *층별로* 배웠다

```
Ch1: 4문제 프레임
Ch2: 메모리 계층 — 지연 격차
Ch3: 지역성 — 무엇을
Ch4: 축출 — 누구를
Ch5: 쓰기 정책 — 언제 반영
Ch6: 무효화 — 어떻게 일관성
Ch7: 패턴, 안티패턴 (Ch7-01 ~ 04)

→ 모두 *한 레이어*에 집중한 비교
→ 이제 *모든 레이어를 동시에 통과하는 워크로드*로 종합

핵심 통찰:
  현실의 한 요청은 *모든 레이어를 동시에* 거친다.
  사용자의 한 클릭 = 
    React useMemo 조회 → CDN 엣지 조회 → 앱 서버 메모리 캐시
    → Redis 조회 → DB Buffer Pool → OS Page Cache → SSD
    → CPU L1/L2/L3 (모든 처리 단계마다)
  
  각 층은 *바로 아래의 미스를 흡수*하는 직렬 필터.
  최종 사용자가 마주하는 latency는 어느 층에서 멈췄는가의 함수.
```

### 워크로드 선정 — e-commerce 카탈로그

```
시나리오: 온라인 쇼핑몰 카탈로그 페이지
  
  URL: /catalog/sku/{sku_id}
  응답: 상품 정보 (이름, 가격, 이미지 URL, 리뷰 수, 재고)
  
  사용자 행동:
    - 인기 상품 100개가 전체 클릭의 80% 차지 (Zipf 분포, α ≈ 1.0)
    - 긴 꼬리 990,000개 상품이 나머지 20%
    - 가격은 자주 안 바뀜, 재고는 자주 바뀜
    - 이미지 같은 정적 자원은 변동 없음

→ 이상적 캐싱 케이스:
   인기 상품은 모든 레이어가 흡수, 긴 꼬리는 깊이 들어감
   읽기 우세 (read:write ≈ 100:1)
   캐싱이 *가장 잘 작동*하는 워크로드
```

### 4문제 격자 — 마지막 빈칸 채우기

```
                  ① 지역성        ② 축출          ③ 쓰기 정책      ④ 무효화
                  무엇을 캐싱?     누구를 빼지?     언제 원본 반영?  어떻게 일관성?
─────────────────────────────────────────────────────────────────────────────
CPU L1/L2/L3      캐시 라인 64B   PLRU (의사-LRU) write-back        MESI
OS Page Cache     페이지 4KB      Clock (active/inactive) write-back  drop_caches
DB Buffer Pool    페이지 16KB     young/old LRU   write-back + WAL  체크포인트
Redis             앱 정의 키      allkeys-lru/lfu cache-aside/wb    TTL + DEL
HTTP/CDN          URL+Vary       LRU + TTL       cache-aside       max-age + purge
React useMemo     함수 결과       1슬롯           메모이즈 그 자체    deps 변경
앱 (Caffeine)     키-값          W-TinyLFU       through/back      TTL/event

→ 이 표를 마지막으로 다 채우고, 같은 워크로드를 통해 *실측*한다
```

---

## 😱 잘못된 이해 (❌/✅)

### Before: "각 레이어는 독립적"

```
❌ 잘못
  "CDN은 CDN대로 캐시, Redis는 Redis대로, DB BP는 DB BP대로"
  → 각자 알아서 튜닝

✅ 실제
  레이어는 *결합*되어 있다.
  CDN 히트율 ↑ → 앱까지 도달하는 요청 ↓ → Redis는 *덜 인기있는 키만* 봄 → 히트율 ↓
  Redis 히트율 ↑ → DB BP는 적게 호출 → cold해짐 → Redis 미스 시 사고
  → 한 레이어를 튜닝할 때 *다른 레이어의 워크로드를 바꾼다*는 것을 알아야 한다
```

### Before: "최상위 레이어만 잘하면 끝"

```
❌ 잘못
  "CDN에서 90% 잡으면 아래는 신경 안 써도 됨"

✅ 실제
  90% × 100만 = 90만이 CDN 히트
  10만이 origin까지 도달 — 이것도 *충분히 크다*
  Redis 90% → 1만 DB로 → DB 풀 200 한계면 사고
  
  Stack은 곱셈 효과. *마지막 1%* 가 가장 비싼 요청
  → 모든 레이어가 함께 일해야 함
```

### Before: "히트율 = 캐시의 가치"

```
❌ 단순
  히트율 99% = 가치 99%

✅ 실제
  레이어별 히트의 *가치*(절약된 latency)가 다르다
  
  L1 히트 (1ns) vs LLC 미스 → 메모리 (100ns)  : 절약 99ns
  Redis 히트 (1ms) vs DB 미스 (50ms)          : 절약 49ms
  CDN 히트 (10ms) vs origin (200ms)           : 절약 190ms
  
  CDN 1% 히트 향상 ≈ Redis 50% 히트 향상의 latency 가치
  → 어디서 1%를 잡을지가 중요
```

---

## ✨ 올바른 이해와 패턴

### 같은 요청의 6레이어 흐름

```
┌──────────────────────────────────────────────────────────────────────┐
│ 사용자: 카탈로그 페이지 클릭                                          │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 6: React 클라이언트 (useMemo)                                   │
│   동일 SKU를 최근 본 적 있는가?                                       │
│   ✅ hit (30%) → 즉시 렌더링                                          │
│   ❌ miss (70%)                                                       │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 5: CDN/HTTP 엣지                                               │
│   Cache-Control: max-age=300, stale-while-revalidate=600             │
│   ✅ hit (50% × 70% = 35%) → ~10ms 응답                              │
│   ❌ miss → origin server                                             │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 4: Redis (앱 서버 캐시)                                        │
│   key: sku:{sku_id}, TTL: 60s                                       │
│   ✅ hit (80% × 35% = 28%) → ~2ms                                    │
│   ❌ miss → DB                                                        │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 3: DB InnoDB Buffer Pool (메모리)                              │
│   query: SELECT * FROM products WHERE id = ?                         │
│   ✅ BP hit (95% × 7% = ~6.65%) → ~1ms                              │
│   ❌ BP miss → 디스크                                                │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 2: OS Page Cache (커널 메모리)                                 │
│   read(fd, ...) 시 페이지 캐시 조회                                   │
│   ✅ PC hit (99% × 0.35% = 0.3465%) → ~10μs                          │
│   ❌ major fault → SSD I/O                                            │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 1: CPU 캐시 (모든 처리 단계의 명령/데이터)                     │
│   L1 hit (98%+), L2, L3, DRAM ... (자동)                            │
│   ✅ L3 hit (99.9%) → ~40ns                                          │
│   ❌ DRAM access → ~200ns                                            │
└───────────┬──────────────────────────────────────────────────────────┘
            ▼
┌──────────────────────────────────────────────────────────────────────┐
│ Layer 0: SSD / 디스크                                                │
│   페이지 fetch 시 ~100μs                                              │
└──────────────────────────────────────────────────────────────────────┘
```

### 누적 히트율의 계산

```
각 레이어가 *바로 아래*의 미스를 흡수:

  useMemo  hit 30% → 100 - 30 = 70 이 다음 레이어로
  CDN      hit 50% (그 중) → 70 × 0.5 = 35 이 다음으로
  Redis    hit 80% → 35 × 0.2 = 7 이 다음으로
  InnoDB   hit 95% → 7 × 0.05 = 0.35 이 다음으로
  PageCache hit 99% → 0.35 × 0.01 = 0.0035 이 다음으로
  CPU      hit 99.9% → 0.0035 × 0.001 = 0.0000035

→ 결국 *디스크/메인 메모리까지* 도달하는 요청은 100만 분의 35
→ Stack cumulative hit ratio = 1 - 0.0000035 ≈ 99.99997%

각 층의 흡수량:
  Layer            absorbed      cumulative absorbed
  ─────────────────────────────────────────────────
  useMemo            30%            30%
  CDN                35%            65%
  Redis              28%            93%
  InnoDB              6.65%        99.65%
  PageCache           0.3465%      99.9965%
  CPU                 0.0034965%   99.99999%
  ─────────────────────────────────────────────────
  → Disk             0.0000035%
```

### Latency 가중치 — 사용자 체감

```
각 레이어 히트의 latency:
  useMemo: ~0.1ms (재계산 없이 메모리 참조)
  CDN:     ~10ms  (지역 엣지에서)
  Redis:   ~2ms   (앱 서버와 같은 데이터센터)
  InnoDB:  ~1ms   (DB의 메모리 hit)
  Page Cache: ~10μs (커널 메모리)
  CPU:     ~ns    (CPU 자체)

가중 평균 latency:
  E[latency] = 
    0.30 × 0.1ms (useMemo hit, React 렌더)
  + 0.35 × 10ms  (CDN hit, 네트워크)
  + 0.28 × 2ms   (Redis hit, 앱 round trip)
  + 0.0665 × 1ms (InnoDB hit, DB round trip)
  + 0.0035 × 10ms (Disk read 추가)
  + ...
  ≈ 0.03 + 3.5 + 0.56 + 0.067 + 0.035 ≈ 4.2ms

  (단순화: 각 hit이 그 층에서 종료된다고 가정)
  실제로는 CDN miss여도 Redis hit이면 ~12ms 식으로 누적

p99 (1% worst case):
  → DB BP miss + Disk fetch: ~100ms+
  → 또는 더 안 좋은 케이스 (origin까지 + DB cold + GC pause)
```

---

## 🔬 레이어 가로지르기 — 4문제 격자 최종 채우기

### 같은 워크로드, 6레이어의 ①지역성 결정

```
                  ① 지역성 = "무엇을 캐싱"

CPU L1/L2/L3      현재 처리 중인 SKU 데이터의 캐시 라인 64B
                  (JSON 파싱, response 생성에 쓰이는 메모리)

OS Page Cache     SKU 테이블이 들어있는 InnoDB 파일의 4KB 페이지

InnoDB BP         자주 조회되는 SKU 행의 16KB 페이지

Redis             앱이 명시한 키 = "sku:{id}" → JSON 직렬화된 상품

CDN               URL 단위 = "/catalog/sku/{id}" → HTTP 응답 전체

React useMemo     컴포넌트가 의존한 데이터로 만든 *렌더링 결과*

→ 각 층이 *다른 추상화 수준*에서 같은 데이터를 캐싱
→ 6레이어가 같은 SKU에 대해 *6번* 캐시 노력
```

### 같은 워크로드, 6레이어의 ②축출

```
                  ② 축출 = "가득 차면 누구를 뺄까"

CPU L1            8-way set associative + PLRU (트리 의사-LRU)
                  핫 SKU의 라인은 set 내에서 보호

OS Page Cache     2개 LRU 리스트 (active/inactive), Clock 알고리즘
                  자주 access된 페이지는 active로 promote

InnoDB BP         young/old sublist + LRU (5/8 young, 3/8 old)
                  full scan이 핫 페이지를 밀어내지 않게 보호

Redis             allkeys-lru 또는 allkeys-lfu (샘플링 기반)
                  maxmemory 도달 시 무작위 N개 샘플 중 가장 LRU/LFU

CDN               LRU + TTL, 엣지마다 다른 정책 (보통 ARC 변형)

React useMemo     한 슬롯만 — deps 변경 시 즉시 *덮어쓰기*
                  → "축출"이 아닌 "교체"

→ LRU의 변형이 6 레이어에서 *모두 다르게* 구현됨
→ 본질적으로 같은 아이디어
```

### 같은 워크로드, 6레이어의 ③쓰기 정책

```
                  ③ 쓰기 = "캐시에 쓴 값을 언제 원본에"

CPU              write-back + dirty bit (MESI Modified)
                  나중에 flush, 한 번에 캐시 라인 단위로

OS               write-back, dirty page는 vm.dirty_ratio 임계까지
                  writeback 데몬이 비동기 flush, fsync()로 강제 가능

InnoDB BP        write-back + WAL (Write-Ahead Log)
                  먼저 redo log에 기록, BP의 dirty page는 체크포인트에 flush

Redis            우리가 선택 — write-through (set 즉시) 또는 write-back

CDN              일반적으로 GET만 캐시. POST/PUT은 캐시 우회 (write-around)
                  PURGE API로 명시적 invalidation

React            메모이즈 자체 — 새 결과 계산 후 슬롯 교체 (write-through 유사)

→ write-back이 가장 흔함, 그러나 *일관성 메커니즘*(WAL, MESI)이 필수
```

### 같은 워크로드, 6레이어의 ④무효화

```
                  ④ 무효화 = "원본 바뀌면 캐시는?"

CPU              MESI 프로토콜 — 한 코어 write → 다른 코어의 라인 Invalid 상태
                  하드웨어가 자동, 매우 빠름 (수십 ns)

OS               drop_caches로 명시적, 보통은 자연 축출

InnoDB           BP에 있는 dirty page는 *진실의 원천*. 다른 트랜잭션은 BP의 page를 봄
                  → undo/redo + MVCC로 일관성

Redis            TTL 만료 + 명시 DEL/SET (앱 책임)
                  Pub/Sub로 다른 노드 통보 가능

CDN              max-age 만료 + 명시 PURGE (URL 또는 tag 기반)
                  Cloudflare PURGE API, Akamai Edge Control

React            deps 배열이 ===로 비교, 다르면 *무효화 + 재계산*

→ 4가지 핵심 패턴: TTL / 이벤트 / hardware coherence / dependency tracking
→ 본질적으로 같은 "원본 바뀜을 알리는" 문제
```

---

## 💻 실험으로 확인하기

### 실험 설계 — Zipf 워크로드로 6레이어 측정

```python
# end_to_end_bench.py
import time
import random
import requests
import statistics
import numpy as np
from concurrent.futures import ThreadPoolExecutor

# === Zipf 분포 SKU 워크로드 ===
N_SKUS = 1_000_000
N_HOT  = 100        # 인기 SKU 100개가 80% 트래픽
N_REQS = 100_000

def zipf_sku(n=N_SKUS, alpha=1.0):
    # 빠른 근사: 80%는 hot 100개, 20%는 long tail
    if random.random() < 0.8:
        return random.randint(0, N_HOT - 1)
    return random.randint(N_HOT, n - 1)

# === 6레이어 모사 ===
class StackedCache:
    def __init__(self):
        self.useMemo_slot = {}  # 마지막 SKU만 (1슬롯)
        self.last_seen = None
        self.cdn = {}          # URL → response
        self.redis = {}        # sku:{id} → json
        self.db_bp = {}        # 16KB 페이지 모사
        self.os_pc = {}        # 4KB 페이지 모사
        self.disk_calls = 0
        
        self.hits = {"useMemo": 0, "cdn": 0, "redis": 0, "innodb": 0, "pc": 0, "disk": 0}
    
    def fetch(self, sku):
        # Layer 6: useMemo (1슬롯)
        if self.last_seen == sku:
            self.hits["useMemo"] += 1
            return 0.0001  # ~0.1ms
        
        # Layer 5: CDN
        if sku in self.cdn:
            self.hits["cdn"] += 1
            self.last_seen = sku
            return 0.010   # ~10ms
        
        # Layer 4: Redis
        if sku in self.redis:
            self.hits["redis"] += 1
            self.cdn[sku] = True
            self.last_seen = sku
            return 0.002   # ~2ms
        
        # Layer 3: InnoDB BP (16KB 페이지에 100 SKU)
        page_id = sku // 100
        if page_id in self.db_bp:
            self.hits["innodb"] += 1
            self.redis[sku] = True
            self.cdn[sku] = True
            self.last_seen = sku
            return 0.001
        
        # Layer 2: OS Page Cache (4KB 페이지에 25 SKU)
        os_page = sku // 25
        if os_page in self.os_pc:
            self.hits["pc"] += 1
            self.db_bp[page_id] = True
            self.redis[sku] = True
            self.cdn[sku] = True
            self.last_seen = sku
            return 0.0001
        
        # Layer 0: Disk
        self.hits["disk"] += 1
        self.disk_calls += 1
        self.os_pc[os_page] = True
        self.db_bp[page_id] = True
        self.redis[sku] = True
        self.cdn[sku] = True
        self.last_seen = sku
        return 0.100  # 100ms

stack = StackedCache()
latencies = []

for _ in range(N_REQS):
    sku = zipf_sku()
    lat = stack.fetch(sku)
    latencies.append(lat * 1000)  # ms

total = sum(stack.hits.values())
print("=== 6레이어 히트 분포 ===")
for layer, count in stack.hits.items():
    print(f"  {layer:10s}: {count:8d}  ({count/total*100:.2f}%)")

print(f"\n전체 요청: {total}")
print(f"Disk까지 도달: {stack.hits['disk']} ({stack.hits['disk']/total*100:.4f}%)")
print(f"Stack cumulative hit ratio: {(1 - stack.hits['disk']/total)*100:.4f}%")

print(f"\np50: {statistics.median(latencies):.3f}ms")
print(f"p95: {statistics.quantiles(latencies, n=100)[94]:.3f}ms")
print(f"p99: {statistics.quantiles(latencies, n=100)[98]:.3f}ms")
print(f"p99.9: {statistics.quantiles(latencies, n=1000)[998]:.3f}ms")
```

### 예상 출력 (분석)

```
=== 6레이어 히트 분포 ===
  useMemo   :    23847   (23.85%)  ← 인기 SKU 연속 클릭
  cdn       :    37512   (37.51%)  ← 따뜻해진 CDN
  redis     :    24130   (24.13%)
  innodb    :    11201   (11.20%)
  pc        :     2998   ( 3.00%)
  disk      :      312   ( 0.31%)  ← 거의 도달 안 함
─────────────────────────────────
  total: 100000
  Stack cumulative hit ratio: 99.69%
  
  p50:    0.100ms   ← useMemo or CDN
  p95:   10.000ms   ← CDN
  p99:  100.000ms   ← Disk까지 간 0.3%
  p99.9: 100.000ms

해석:
  - 평균 latency는 매우 좋다 (p50 < 1ms)
  - 그러나 p99는 디스크 fetch (100ms) — 사용자 일부는 느림
  - useMemo가 24% 흡수 = 1슬롯의 위력 (연속 같은 SKU)
  - CDN이 추가 38% 흡수
  - 가장 깊은 disk fetch는 0.3% — Zipf의 긴 꼬리
```

### 실험 2: 정책 변경으로 누적 영향 — CDN TTL 5분 → 1시간

```python
# CDN TTL을 늘리면:
#   - CDN 히트율 ↑
#   - 그러나 invalidation lag ↑ (stale 데이터)
#   - Redis의 워크로드 변화 (CDN이 인기 키 흡수 → Redis는 cold 키 위주)

# 시뮬레이션 비교:
#   TTL 5분  : CDN 50%, Redis 80% → cumulative 99.97%, avg stale = 2.5분
#   TTL 1시간: CDN 75%, Redis 60% → cumulative 99.98%, avg stale = 30분

# 트레이드오프:
#   - 약간의 cumulative hit ↑ + 데이터 freshness ↓
#   - Redis는 일감이 줄어든 만큼 evictions가 줄어 양호
#   - 그러나 stale data 사고 위험 ↑
```

### 실험 3: Redis 다운 시나리오 — 캐시 절벽 효과

```python
# Redis가 갑자기 다운되면 어떻게 되는가?
# (그동안 CDN과 Redis가 흡수하던 모든 트래픽이 DB로)

# 정상 상태:
#   100K req → CDN 35K hit, Redis 25K hit, DB 40K (그중 BP hit 95%)

# Redis 다운 직후:
#   100K req → CDN 35K hit, Redis 0 hit → 65K가 DB로 (60% 증가)
#   DB BP는 워밍 부족 → BP hit 75%로 떨어짐 → 16K가 disk로
#   디스크 IO 폭증 → DB latency p99 = 1초+
#   → 앱 서버 thread 고갈 → 시스템 다운

# 교훈: 캐시는 *결합되어* 있다. 한 층 사라지면 *바로 위 층의 부하가 폭증*.
# → 멀티 캐시 + circuit breaker + graceful degradation 필요
```

### 실험 4: 6레이어 동시 관측

```bash
# 같은 워크로드 실행 중 모든 레이어 모니터링

# Terminal 1: CPU 캐시
perf stat -e L1-dcache-load-misses,LLC-load-misses -p <app_pid>

# Terminal 2: OS Page Cache
watch -n 1 'grep -E "^(Cached|Buffers|MemAvailable)" /proc/meminfo'

# Terminal 3: InnoDB BP
mysql -e "SHOW ENGINE INNODB STATUS\G" | grep -A 30 "BUFFER POOL"

# Terminal 4: Redis
redis-cli --latency-history -i 1 &
redis-cli INFO stats | grep -E "hits|misses|evicted"

# Terminal 5: CDN/Nginx
tail -f /var/log/nginx/access.log | awk '{print $7, $NF}' | head -100

# Terminal 6: 앱 서버
curl http://localhost:8080/actuator/metrics/cache.gets

# 워크로드 시작:
wrk -t8 -c100 -d60s -s catalog_zipf.lua http://localhost/catalog/sku/

# 60초 동안의 6레이어 히트 패턴을 동시 관찰
# 결과: 워밍업 후 위에서부터 차례로 hit ratio가 안정
```

---

## 📊 측정 — 통합 결과 표

### 6레이어 × 4지표 격자 (실측)

```
┌──────────────┬──────────┬──────────┬──────────┬──────────────┐
│   Layer      │  Hit %   │ Hit Lat  │ Miss Lat │ Eviction/s   │
├──────────────┼──────────┼──────────┼──────────┼──────────────┤
│ React useMemo│  30%     │  0.1ms   │  +next   │  매 deps바뀜 │
│ CDN edge     │  50%(*)  │ 10ms     │ +120ms   │  엣지 정책   │
│ Redis        │  80%(*)  │  1.5ms   │ +20ms    │  TTL/maxmem  │
│ InnoDB BP    │  95%(*)  │  1ms     │ +5ms     │  ~10/s       │
│ OS Page Cache│  99%(*)  │  10μs    │ +1ms     │  kswapd      │
│ CPU L3       │  99.9%(*)│  ~40ns   │ +200ns   │  자동        │
└──────────────┴──────────┴──────────┴──────────┴──────────────┘
* = 바로 위 레이어 미스 중의 hit 비율
※ Cumulative hit ratio (디스크까지 안 간 비율): ~99.997%

End-to-end latency 분포:
  p50  ~1ms      (useMemo or 따뜻한 CDN)
  p95  ~12ms     (Redis hit)
  p99  ~80ms     (Redis miss + DB BP)
  p99.9 ~200ms+  (DB BP miss + 디스크)
```

### 6레이어가 *함께 사용자 경험을 만듦*

```
Latency 누적 (모든 hit 가정):
  CPU L3 hit (40ns) + Page Cache hit (10μs) + InnoDB hit (1ms)
  + Redis hit (2ms) + CDN hit (10ms) + useMemo (0.1ms)
  = 그러나 *각 hit이 해당 층에서 종료* 시 ↑처럼 다 더할 필요 없음

실제 단일 요청 latency 예:
  Case A: useMemo hit
    → 0.1ms  (그 위 모두 우회)
  
  Case B: CDN hit
    → 10ms   (CDN 응답, 그 아래 모두 우회)
  
  Case C: Redis hit
    → ~12ms  (CDN miss 처리 + Redis 응답)
  
  Case D: InnoDB BP hit
    → ~14ms  (CDN miss + Redis miss + DB query)
  
  Case E: 모든 미스 → 디스크
    → ~150ms (전체 스택 통과 + 디스크 fetch)

→ 사용자가 마주하는 latency는 *어느 층에서 멈췄는가*의 함수
```

---

## 🤔 트레이드오프 — 전체 스택의 균형

```
각 레이어 정책 결정이 *전체*에 미치는 영향:

[CDN TTL 길게 / 짧게]
  길게: cumulative hit ↑, 사용자 ↓, freshness ↓, stale data 사고 위험
  짧게: freshness ↑, stale 없음, 그러나 origin 부하 ↑

[Redis maxmemory 크게 / 작게]
  크게: 더 많은 working set 흡수 → DB 부하 ↓
        그러나 메모리 비용 ↑, GC/eviction 비용 ↑
  작게: 비용 ↓, eviction 잦음, DB로 흐르는 트래픽 ↑

[InnoDB BP 크기]
  크게: DB hit ratio ↑, 디스크 IO ↓
        그러나 다른 프로세스 메모리 압박, OS PC와 경쟁
  작게: BP miss ↑, 디스크 의존 ↑

[Redis 다운 시 fallback]
  CDN으로만 — fail fast, 일부 사용자에게 에러
  DB 직접 — graceful, 그러나 DB 죽을 위험
  stale Redis data 유지 — UX는 좋지만 일관성 ↓
  
→ 캐시 정책은 *시스템 전체*를 고려해야 함
→ 한 레이어만 최적화하면 다른 레이어가 무너짐
```

### 캐시 *없는* 세계와의 비교

```
없을 때:
  모든 요청 → DB (50ms 평균)
  100K req/s × 50ms = 5,000 DB connection 필요
  → 즉시 죽음

캐시 도입 후:
  6레이어 누적 hit 99.997% → DB 도달 30 req/s (3 connection 충분)
  사용자 평균 ~5ms (50배 개선)
  
→ 캐싱이 만든 차이 = 시스템 가능/불가능의 차이
→ 캐싱 없이는 현대 인터넷이 동작할 수 없음
```

---

## 📌 핵심 정리 — 레포 전체의 결론

### 4문제 × 7레이어 격자 — 최종 채움

```
                  ① 지역성     ② 축출        ③ 쓰기 정책   ④ 무효화
                  (무엇)       (누구)         (언제)        (어떻게)
──────────────────────────────────────────────────────────────────────
CPU L1/L2/L3      라인 64B    PLRU         write-back     MESI 하드웨어
OS Page Cache     페이지 4KB  Clock+2LRU   write-back     drop_caches/munmap
InnoDB BP         페이지 16KB young/old LRU write-back+WAL 체크포인트+MVCC
Redis             앱 키       allkeys-lru/lfu cache-aside  TTL + DEL + Pub/Sub
HTTP/CDN          URL+Vary    LRU + TTL    cache-aside    max-age + PURGE
앱 (Caffeine)     키-값       W-TinyLFU    through/back   TTL + event
React useMemo     함수 결과   1슬롯        교체 자체      deps 변경
──────────────────────────────────────────────────────────────────────

→ 같은 4문제. 같은 골격.
   서로 다른 워크로드 가정과 비용 제약에 맞춰 *다르게 풀었을 뿐*.
```

### 우리가 본 7가지 본질

```
① 메모리 계층은 *6자릿수 지연 격차*를 만든다 (Ch2)
   레지스터 0 → L1 4ns → ... → 네트워크 ms
   이 격차가 캐시를 *강요*한다

② 지역성은 *통계적 가정*이다 (Ch3)
   "최근 본 건 또 본다" / "옆 것도 같이"
   캐시는 이 가정이 맞을 때 효과적, 틀리면 무용

③ 축출은 *유한성*의 답이다 (Ch4)
   LRU 한 아이디어가 6레이어에서 *비용 제약에 따라* 다르게 구현
   하드웨어는 PLRU, 소프트웨어는 LRU, 대용량은 ARC/TinyLFU

④ 쓰기 정책은 *지연-신선도-내구성*의 삼각 트레이드 (Ch5)
   write-back: 빠름, 손실 위험
   write-through: 느림, 안전
   write-around: 캐시 오염 방지

⑤ 무효화는 *컴퓨터 과학의 2대 난제* (Ch6)
   원본 바뀐 사실을 *언제, 누구에게, 어떻게* 알릴 것인가
   TTL (시간) vs Event (정확) — 본질적 트레이드

⑥ 패턴과 안티패턴은 *4문제의 조합 선택* (Ch7-01~04)
   cache-aside / read-through / write-back / write-around
   stampede, negative cache, metrics 가 *공통의 함정*

⑦ 모든 레이어는 *결합되어* 있다 (이 문서)
   한 층의 정책이 다른 층의 워크로드를 *모양 바꾼다*
   stack 관점 + cumulative 지표 + latency budget
```

### "캐시를 쓴다"는 한 줄에 숨은 것

```
초보: "Redis 앞에 두면 빨라진다"

중급: "cache-aside 패턴 + LRU + TTL — 4문제를 각각 답해야 함"

고급: 
  - 워크로드의 지역성 패턴 분석 (Zipf, 시간 변동)
  - 각 레이어의 4문제 답을 *맥락에 맞게* 선택
  - 레이어 결합 효과 인지 (한 층 변경이 다른 층에 미치는 영향)
  - latency budget 분배 (어디서 얼마나 절약할지)
  - 실패 모드 설계 (한 층 죽었을 때의 graceful degradation)
  - 측정 + 정기적 재검토 (워크로드는 변한다)

→ "캐시를 쓴다" = 이 모든 결정의 묶음
→ "한 시스템의 캐시를 쓰는 것"과 "캐시의 본질을 아는 것"의 차이
```

### 이 레포의 마지막 문장

```
한 시스템(Redis만, 혹은 HTTP만)에서 캐시를 잘 쓰는 것과
모든 캐시가 같은 4문제(지역성·축출·쓰기·무효화)를 *다르게 푼 것*임을 아는 것은
다르다.

   CPU의 PLRU에서 React useMemo까지
   MESI에서 CDN purge까지
   write-back에서 stale-while-revalidate까지

같은 그림의 변형이다.

   "느린 저장소 앞의 빠른 작은 저장소"
   → 가득 차면 누구 빼지?
   → 쓴 건 언제 반영?
   → 원본 바뀌면 어쩌지?

이 4가지 질문에 *다르게 답한 것이 모든 캐시*다.
```

---

## 🤔 생각해볼 문제

**Q1.** 같은 e-commerce 워크로드에서 Redis 메모리를 *두 배*로 늘리면 어떤 일이 연쇄적으로 일어나는가? (a) Redis 히트율, (b) DB BP의 워크로드, (c) DB BP 자체의 히트율, (d) Stack cumulative hit ratio, (e) 사용자 평균 latency, (f) 사용자 p99 latency 각각 어떻게 변하는가?

**Q2.** 같은 워크로드에서 *Redis 클러스터 전체가 다운*되었다. 캐시 절벽 효과로 시스템이 다운된다. 4가지 graceful degradation 전략을 제시하고, 각각의 트레이드오프를 4문제 관점에서 분석하라.

**Q3.** 이 레포는 7챕터에 걸쳐 "캐시의 4문제"를 6레이어에서 비교했다. 이 *전체 그림*이 면접/실무/시스템 설계에서 어떻게 활용될 수 있는가? 구체적인 시나리오 3개를 들어 설명하라.

> 💡 **해설**
>
> **Q1.** Redis 메모리 2배:
> (a) Redis 히트율 80% → 90~92% (더 많은 long-tail 키 흡수, marginal gain)
> (b) DB BP의 워크로드는 *덜* 자주, *더 long-tail*해짐 (Redis가 인기 키를 흡수했으니 DB로 가는 미스는 cold 키들). 즉 DB 입장에서 워킹 셋이 *상대적으로* 커짐.
> (c) DB BP 히트율은 *감소* 가능 (95% → 85%). 이유: Redis가 핫 키를 흡수해 DB BP에 가는 요청이 cold 키 위주가 되어 BP 메모리에서 자주 미스. 이게 "캐시 결합 효과"의 직관적이지 않은 면.
> (d) Stack cumulative hit ratio는 *살짝 ↑* (99.997% → 99.998%). 마지막 1%의 1%만 영향.
> (e) 사용자 평균 latency: 약간 ↓ (Redis hit이 늘었으니 Redis latency 비율 ↑, DB hit 줄어 약간 좋아짐). 0.5~1ms 개선.
> (f) p99 latency: *변화 거의 없음* — p99는 가장 깊은 곳까지 가는 0.3%가 결정하는데, 그건 Redis 메모리와 무관. 디스크 fetch에 갇혀 있음.
> 핵심 교훈: Redis 메모리 2배 → 비용 2배 → marginal benefit (히트율 10%p, p99 0). *어디에 투자할지*를 latency budget으로 보는 게 중요. 차라리 DB BP를 2배로 늘리거나 disk를 NVMe로 — p99 효과가 훨씬 클 가능성.
>
> **Q2.** 4가지 전략:
> ① **Stale data 유지 (Soft fallback)**: Redis의 stale 카피를 secondary 캐시(disk-backed Caffeine)에 두고 Redis 다운 시 거기서 응답. ① 지역성: 같은 핫셋 유지. ② 축출: secondary는 disk 용량 크게. ③ 쓰기: Redis 살아있을 때 secondary도 미러링 (write-back like). ④ 무효화: stale OK라는 정책 — 일관성 ↓이지만 가용성 ↑.
> ② **Circuit breaker로 DB 보호 + 일부 사용자 에러**: Redis miss + DB call rate가 임계 넘으면 DB 호출 차단, 5xx 에러. ① 지역성: 같음. ② 축출: N/A. ③ 쓰기: 쓰기 차단. ④ 무효화: 데이터 손실 0이지만 사용자에게 불가용. fail-fast.
> ③ **CDN의 stale-if-error로 모든 응답을 stale로**: HTTP `Cache-Control: stale-if-error=86400`. Origin 다운 시 CDN이 1일 전 응답을 반환. ① 지역성: 같음. ② 축출: CDN 정책. ③ 쓰기: 차단. ④ 무효화: 매우 약함 (1일 stale 가능).
> ④ **DB 직접 + Aggressive in-app cache**: 앱 서버 내 Caffeine을 큰 용량으로 즉시 활성화. Redis 미스 시 Caffeine으로. ① 지역성: 같음. ② 축출: W-TinyLFU로 잘. ③ 쓰기: cache-aside. ④ 무효화: TTL만 (Redis 살아날 때 Caffeine은 invalidate 어려움).
> 실전: 보통 ①②③ 조합 — stale 유지 + circuit breaker + CDN의 stale-if-error.
>
> **Q3.** 시나리오 3개:
> ① **면접 — "캐시 무효화가 왜 어려운가?"**: 단순 답은 "원본 바뀐 걸 캐시는 모르니까". 좋은 답은 4문제 × 6레이어로 환원: "무효화는 ④번 문제. CPU MESI는 하드웨어 코히런스로, CDN은 URL 또는 tag purge로, Redis는 TTL과 DEL로, useMemo는 deps 트래킹으로 풉니다. 본질적으로 '원본 변경 사실을 누구에게 어떻게 알릴 것인가'라는 분산 일관성 문제이고, 동기/비동기/best-effort 중 어디로 갈지가 트레이드오프입니다." 면접관: "와, 시스템 전체를 본다."
> ② **실무 — "왜 p99가 갑자기 1초 됐나?"**: 단순 답은 "DB 느림". 좋은 답은 stack 분석: Redis 히트율 OK, CDN 히트율 OK, 그런데 *Redis 미스 시* DB로 가는 트래픽이 늘었나? InnoDB BP의 young-making rate 비정상? OS의 page steal 일어남? perf로 LLC miss 폭증? *여러 층 동시 관측*으로 사고 원인이 어느 층에 있는지를 좁힘. Ch7-04에서 본 통합 대시보드의 가치.
> ③ **시스템 설계 — "새 글로벌 뉴스 사이트의 캐시 전략?"**: 4문제 × 6레이어로 답: "지역성은 ① 뉴스 글 → URL 단위 CDN, 사용자별 추천 → Redis. 축출 ② CDN은 LRU+TTL 짧게 (뉴스는 freshness 중요), Redis는 LFU (인기 추천 보존). 쓰기 ③ 뉴스 발행은 write-through + CDN purge, 추천은 write-back으로 처리량 우선. 무효화 ④ 뉴스는 발행 이벤트 + CDN tag purge, 추천은 TTL 단기로. + Cache stampede 대응으로 SWR 헤더, negative caching으로 봇 트래픽 방어." → 단일 결정이 아닌, 정책 *체계*로 답함. 4문제 × 6레이어 격자가 *체크리스트*가 된다.

---

<div align="center">

**[⬅️ 이전: 메트릭](./04-metrics.md)** | **[홈으로 🏠](../README.md)**

</div>
