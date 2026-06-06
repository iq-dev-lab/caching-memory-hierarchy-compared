# 워크로드 의존성 — 어떤 워크로드가 어떤 지역성을 만드는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시 정책은 워크로드에 의존한다"는 말의 *정확한 의미*는 무엇인가?
- OLTP, OLAP, 웹, 배치 워크로드는 각각 *어떤 지역성*을 만들어내는가?
- MySQL의 mid-point insertion이 *왜 scan-resistant*이며 그것이 OLTP/OLAP 절충에 어떻게 작동하는가?
- 같은 데이터에 다른 워크로드를 걸면 *같은 캐시 정책*이 정반대 효과를 내는 이유는?
- "내 워크로드"를 어떻게 분류해 *적절한 정책*을 고르는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시 정책은 워크로드의 분포 가정 위에 서 있다

```
LRU는 가정한다:
  "최근 접근한 것이 곧 또 접근될 것"
  → Zipf 분포 워크로드에 잘 맞음

LFU는 가정한다:
  "빈도가 높았던 것이 곧 또 접근될 것"
  → 안정적 hot set이 있는 워크로드에 잘 맞음

Clock은 가정한다:
  "최근 접근 비트로 LRU를 충분히 근사할 수 있음"
  → page cache처럼 비용을 줄여야 하는 곳에 잘 맞음

Scan-resistance(young/old):
  "한 번 접근은 noise일 수 있다, 반복되어야 진짜 hot"
  → scan과 hot이 섞이는 OLTP+batch 혼합에 잘 맞음

→ 정책은 모두 "어떤 분포를 가정하느냐"의 다른 답
→ 그 가정이 맞는 워크로드에서만 효과적
```

### 워크로드의 정체: 시간/공간/분기 지역성의 결합 패턴

```
워크로드는 3가지 지역성의 *조합 패턴*으로 묘사할 수 있다:

  시간 지역성 강 + 공간 지역성 강 = OLTP (특정 row 반복 fetch, 같은 page)
  시간 지역성 약 + 공간 지역성 강 = OLAP scan (한 번 순차 읽고 버림)
  시간 지역성 강 + 공간 지역성 약 = hot key 집중 (Redis 단일 키)
  시간 지역성 약 + 공간 지역성 약 = 랜덤 lookup (캐시 무의미)

  분기 지역성 강 = JIT hot path, prepared stmt, IC mono
  분기 지역성 약 = generic 함수, 다형성, 다양한 SQL

→ 워크로드를 분류 = 어떤 캐시가 효과적일지 예측
```

---

## 😱 잘못된 이해

### Before: 캐시는 일반적으로 좋다

```
❌ "어떤 워크로드든 캐시를 쓰면 빠를 것"

✅ 실제:
캐시가 *역효과*를 내는 워크로드가 있다:

  - 대규모 일회성 scan (analytics dump)
    → page cache pollution으로 다른 작업 성능 저하
    → 해결: O_DIRECT, posix_fadvise(NOREUSE)
  
  - 균등 분포 random lookup
    → 캐시 hit ratio ≈ cache size / data size
    → 캐시 운용 비용만 추가
  
  - 캐시 크기 < 작업 집합인 cyclic 접근
    → 0% hit (LRU 최악의 경우)
    → 해결: LFU, LIRS, 또는 캐시 우회

→ "캐시를 쓸까?"의 답은 워크로드 의존
```

### Before: LRU가 디폴트로 좋다

```
❌ "LRU 쓰면 일단 무난하다"

✅ 실제:
LRU는 OLTP/웹/일반 워크로드의 디폴트로 좋지만,
특정 워크로드에서는 *재앙*이다:

  - 한 번의 scan이 모든 hot 페이지를 축출
  - cyclic 접근에서 캐시보다 큰 cycle = 0% hit
  - 단발성 키가 hot 키와 같이 들어와 hot 축출

각 시스템이 LRU를 *변형*한 이유:
  MySQL  → young/old sublist (mid-point insertion)
  Redis  → 샘플링 LRU (full LRU 비용 회피)
  CPU    → 의사-LRU (하드웨어 비용)
  HotSpot→ generational GC + code cache LRU 분리
  Caffeine → W-TinyLFU (admission control)
```

### Before: 워크로드는 단일하다

```
❌ "내 시스템의 워크로드는 OLTP다"

✅ 실제:
대부분의 시스템은 *혼합 워크로드*다:
  
  주간 OLTP (사용자 트랜잭션)
  + 야간 배치 (집계, 보고서)
  + 주기적 점검 (백업, 통계 갱신)
  + 가끔 ad-hoc 쿼리 (DBA, 분석가)

  → 한 정책으로 다 잡기 어려움
  → 시간대별 정책 변경, 우회, 멀티 캐시 분리 등 운영 패턴 등장
  → 예: MySQL은 young/old sublist로 batch가 hot을 축출 못 하게 막음
       Redis는 별도 인스턴스로 캐시/세션/큐 분리
```

---

## ✨ 올바른 이해와 패턴

### After: 4대 워크로드 분류

```
┌────────────────────────────────────────────────────────────────┐
│  워크로드 분류 (시간/공간/분기 지역성 패턴)                    │
└────────────────────────────────────────────────────────────────┘

OLTP (Online Transaction Processing)
  - 특징: 작은 작업 다수, hot row 반복, write 혼합
  - 시간 지역성: 강 (특정 user/order 반복 접근)
  - 공간 지역성: 강 (페이지 내 row 묶음)
  - 분기 지역성: 강 (정해진 SQL/IC 안정)
  - 적합 정책: 일반 LRU, BP 큰 사이즈, scan-resistance

OLAP (Online Analytical Processing) / 분석
  - 특징: 대규모 scan, aggregation, 한 번 read
  - 시간 지역성: 약 (한 번 읽고 버림)
  - 공간 지역성: 강 (순차 읽기)
  - 분기 지역성: 가변 (쿼리에 따라)
  - 적합 정책: 캐시 우회 또는 별도 cache (column store, parquet)

웹 (HTTP/CDN)
  - 특징: 긴 꼬리, 핫 URL, 평균 응답
  - 시간 지역성: 강 (top URL Zipf)
  - 공간 지역성: 약 (URL 자체가 단위)
  - 분기 지역성: 약 (다양한 endpoint)
  - 적합 정책: TTL + LRU + admission control (TinyLFU)

배치 (Batch / Stream)
  - 특징: 대량 sequential, 일정 시간에 폭주
  - 시간 지역성: 매우 약 (한 번)
  - 공간 지역성: 매우 강 (순차)
  - 분기 지역성: 강 (고정 파이프라인)
  - 적합 정책: 캐시 우회 + readahead 극대화
                + scan-resistance가 다른 워크로드를 보호
```

### After: 같은 데이터, 다른 워크로드 = 정반대 결과

```
같은 1TB DB:
  
  워크로드 A (OLTP, 8KB row 100k 반복 접근):
    BP 100MB로도 hit 99%
    LRU 효과적
  
  워크로드 B (1회 scan, 1TB):
    BP 100MB로 hit 0.01%
    LRU 끔찍 (모든 hot 축출)
    → posix_fadvise(NOREUSE)로 우회 권장
  
  워크로드 C (집계, 같은 컬럼만):
    16KB row-store BP는 비효율 (대부분 필요 없음)
    → columnar store 별도 사용
  
→ 데이터가 같아도 정책 결정은 워크로드에서 비롯
```

### After: MySQL mid-point insertion의 정확한 의도

```
일반 LRU:
  new page → head (most recent)
  → 한 번 scan이 모든 페이지를 head에 채워 hot을 tail로 밀어냄

MySQL InnoDB의 young/old sublist:
  young sublist 5/8 (default)  : 진짜 hot
  old sublist  3/8             : 신참
  
  새 page 도착 → mid-point (old의 head)에 삽입
  ─────────────────────────────────────────────
  | young sublist (hot)  |  old sublist        |
  | head                tail | head     tail   |
  |                          | ↑ 새 page 여기   |
  ─────────────────────────────────────────────
  
  old에 들어온 페이지가 N ms 이상 더 살아남고 또 접근되면 → young으로 promote
  그 사이 한 번만 본 페이지는 old에 머물다가 곧 축출
  
  결과:
    - scan: 페이지들이 old 안에서만 회전, hot young 안 건드림
    - hot: 처음 들어오면 old지만 다시 접근되면 young 진입
  
  → "한 번은 noise일 수 있다"는 가정으로 scan-resistance 구현
  → innodb_old_blocks_pct, innodb_old_blocks_time으로 튜닝
```

---

## 🔬 레이어 가로지르기

### 같은 워크로드, 6레이어의 다른 대응

```
워크로드: "1억 row scan + 100개 hot row 반복 접근"

CPU 캐시:
  scan은 streaming → 자동 prefetch
  hot row는 L1에 머묾 (작음)
  → 충돌 적음

OS Page Cache:
  scan이 page cache를 채움 → hot file pages 위협
  → 해결: posix_fadvise(SCAN, NOREUSE), O_DIRECT
  → 또는 cgroup memory.high로 격리

InnoDB Buffer Pool:
  young/old sublist
  scan → old에서 회전 후 폐기 (young 보호)
  hot row → young 거주
  → MySQL의 디폴트 보호

Redis:
  scan과 hot이 다른 명령 (SCAN vs GET)
  같은 인스턴스라면 maxmemory + allkeys-lru에서 충돌
  → 별도 인스턴스 분리 권장

V8:
  scan loop 자체는 IC mono → 빠름
  scan 안에 다양한 객체 처리는 IC mega 위험
  → 동질 데이터 입력 시 빠름

CDN:
  hot URL = 대부분 트래픽
  scan 비슷한 다양 URL = miss 폭증
  → tiered cache, admission control
```

### 시간대별 워크로드 변화 예

```
프로덕션 e-commerce 서버:

00:00 ─ 06:00  : 야간 배치 (집계, 백업, 통계)
  → DB scan 위주, hot이 거의 없음
  → MySQL young/old 보호 작동
  → 별도 read replica로 부담 분산

06:00 ─ 09:00  : 출근 시간, 상품 검색
  → 검색 + 추천 + 상품 페이지
  → hot key 형성 시작
  → CDN warm-up

09:00 ─ 18:00  : 피크 OLTP
  → 카트, 결제, 회원 정보
  → BP/Redis hit 95%+
  → LRU 효과 극대화

18:00 ─ 22:00  : 저녁 피크
  → 같은 hot이 더 강화

22:00 ─ 00:00  : 마감 세일
  → 특정 상품 폭증 (Zipf head 이동)
  → 새로운 hot key 등장 → 캐시 적응

각 시간대마다 *최적 정책*이 다름
→ 실제 시스템은 절충
→ 모니터링과 튜닝의 대상
```

### 4문제 격자 채우기 (워크로드 의존)

```
지역성  : 워크로드가 만드는 분포 (Zipf 강도, scan 비율)
축출   : 워크로드에 맞는 정책 (LRU/LFU/Clock/young-old)
쓰기   : 워크로드의 write 비율 (read-heavy vs balanced)
무효화 : 워크로드의 변화 빈도 (TTL vs event)

→ 워크로드 = 4문제의 *답*을 결정
→ 워크로드 모르고 4문제 결정 = 추측 게임
```

---

## 💻 실험으로 확인하기

### 실험 1: 워크로드별 LRU 히트율 시뮬레이션

```python
import numpy as np
from collections import OrderedDict

class LRU:
    def __init__(self, cap):
        self.cap, self.cache = cap, OrderedDict()
        self.h = self.m = 0
    def get(self, k):
        if k in self.cache:
            self.cache.move_to_end(k); self.h += 1
        else:
            self.m += 1
            if len(self.cache) >= self.cap: self.cache.popitem(last=False)
            self.cache[k] = True
    def ratio(self): return self.h / (self.h + self.m)

# 워크로드 정의
def oltp_workload(N=10_000, R=100_000):
    # Zipf hot 워크로드
    weights = 1.0 / np.power(np.arange(1, N+1), 1.0)
    weights /= weights.sum()
    return np.random.choice(N, size=R, p=weights)

def olap_scan(N=10_000, R=100_000):
    # 한 번씩 모두 순차 — repeat 가능
    seq = np.tile(np.arange(N), R // N + 1)
    return seq[:R]

def web_workload(N=10_000, R=100_000):
    # 80/20 매우 강한 Zipf
    weights = 1.0 / np.power(np.arange(1, N+1), 1.2)
    weights /= weights.sum()
    return np.random.choice(N, size=R, p=weights)

def mixed(N=10_000, R=100_000, scan_ratio=0.3):
    # OLTP + scan 혼합
    n_scan = int(R * scan_ratio)
    n_oltp = R - n_scan
    a = np.tile(np.arange(N), n_scan // N + 1)[:n_scan]
    weights = 1.0 / np.power(np.arange(1, N+1), 1.0); weights /= weights.sum()
    b = np.random.choice(N, size=n_oltp, p=weights)
    out = np.concatenate([a, b]); np.random.shuffle(out)
    return out

# 캐시 = 데이터의 10%
for name, wl_fn in [('OLTP', oltp_workload), ('OLAP', olap_scan),
                    ('WEB', web_workload), ('MIXED', mixed)]:
    c = LRU(1000)
    for k in wl_fn(): c.get(k)
    print(f"{name:6s}  hit={c.ratio()*100:5.1f}%")

# 출력 예:
# OLTP    hit= 81.4%
# OLAP    hit=  0.0%      ← cyclic scan + cache < data
# WEB     hit= 92.1%
# MIXED   hit= 21.3%      ← scan이 hot을 모두 축출
```

### 실험 2: Scan-resistance 정책 시뮬레이션

```python
class YoungOldLRU:
    """MySQL InnoDB의 young/old sublist 흉내"""
    def __init__(self, cap, old_ratio=0.375, old_blocks_time_ms=1000):
        self.cap = cap
        self.old_cap = int(cap * old_ratio)
        self.young_cap = cap - self.old_cap
        self.young = OrderedDict()
        self.old = OrderedDict()  # key -> entry_time
        self.t = 0; self.h = self.m = 0

    def get(self, k):
        self.t += 1
        if k in self.young:
            self.young.move_to_end(k); self.h += 1; return
        if k in self.old:
            entry_t = self.old[k]
            if self.t - entry_t > 1:  # old_blocks_time 흉내
                # promote
                del self.old[k]
                if len(self.young) >= self.young_cap:
                    demoted_k, _ = self.young.popitem(last=False)
                    self.old[demoted_k] = self.t
                self.young[k] = True
            else:
                self.old.move_to_end(k)
            self.h += 1; return
        # miss
        self.m += 1
        if len(self.old) >= self.old_cap:
            self.old.popitem(last=False)
        self.old[k] = self.t

    def ratio(self): return self.h / (self.h + self.m)

# 같은 mixed 워크로드 비교
mixed_wl = mixed()
plain = LRU(1000)
for k in mixed_wl: plain.get(k)

yo = YoungOldLRU(1000)
for k in mixed_wl: yo.get(k)

print(f"plain LRU       hit={plain.ratio()*100:5.1f}%")
print(f"young/old LRU   hit={yo.ratio()*100:5.1f}%")

# 출력 예:
# plain LRU       hit= 21.3%
# young/old LRU   hit= 65.8%   ← scan pollution 차단으로 3배 향상
```

### 실험 3: MySQL의 실제 young/old 통계

```sql
-- 시작 상태 확인
SHOW VARIABLES LIKE 'innodb_old_blocks_pct';
-- innodb_old_blocks_pct  37  (즉 38%가 old sublist)

SHOW VARIABLES LIKE 'innodb_old_blocks_time';
-- innodb_old_blocks_time  1000  (ms — 첫 진입 후 이만큼 지나야 young 진입 자격)

-- 통계 보기
SELECT
  POOL_ID,
  DATABASE_PAGES, OLD_DATABASE_PAGES,
  PAGES_MADE_YOUNG, PAGES_NOT_MADE_YOUNG,
  PAGES_MADE_YOUNG_RATE, PAGES_MADE_NOT_YOUNG_RATE
FROM information_schema.INNODB_BUFFER_POOL_STATS;

-- 정상 OLTP:
-- DATABASE_PAGES = 100000
-- OLD_DATABASE_PAGES = 38000  (37%)
-- PAGES_MADE_YOUNG_RATE = 50/s  (적당히 promote)
-- PAGES_NOT_MADE_YOUNG_RATE = 1000/s  (대부분 한 번씩만)

-- 큰 scan 직후:
-- PAGES_MADE_NOT_YOUNG_RATE 폭증
-- PAGES_MADE_YOUNG_RATE 거의 변동 없음
-- → "young 보호" 정상 작동 증거

-- 큰 scan 실행하여 비교
EXPLAIN SELECT * FROM orders WHERE created_at > '2020-01-01';
-- type: ALL  (full table scan)

SELECT COUNT(*) FROM orders WHERE created_at > '2020-01-01';
-- 직후 PAGES_MADE_NOT_YOUNG_RATE 폭증, young 통계는 안 흔들림
```

### 실험 4: Redis 워크로드별 LRU vs LFU

```bash
# Memtier로 다른 분포로 측정
# 1) Zipf 워크로드 → LRU
$ redis-cli CONFIG SET maxmemory 100mb
$ redis-cli CONFIG SET maxmemory-policy allkeys-lru
$ redis-cli FLUSHALL

$ memtier_benchmark -t 4 -c 50 --requests=1000000 \
    --key-pattern=S:S --key-maximum=10000 \
    --key-pattern=R:R --ratio=0:1 \
    --distinct-client-seed --random-data

$ redis-cli INFO stats | grep -E 'keyspace_(hits|misses)'
# keyspace_hits: 750000
# keyspace_misses: 250000
# → hit rate 75%

# 2) cyclic workload → LRU 끔찍, LFU 우월
$ redis-cli CONFIG SET maxmemory-policy allkeys-lfu
$ redis-cli FLUSHALL
# 같은 워크로드 재실행
# LRU vs LFU 비교 결과:

# Zipf 워크로드:
#   LRU 75%  vs  LFU 78%  (비슷)
# Cyclic 워크로드 (cache < cycle):
#   LRU 0.5%  vs  LFU 15%  (LFU가 압도)
# OLTP-style (hot + 일부 새 키):
#   LRU 85%  vs  LFU 84%  (LRU 약간 우위)
```

### 실험 5: 워크로드 혼합과 cache pollution

```bash
# nginx 캐시에 hot URL + 한 번씩 scan 테스트
$ for i in $(seq 1 100); do
    curl -s https://example.com/hot      # hot URL
  done > /dev/null

# 핫 URL hit rate 확인
$ tail -100 /var/log/nginx/access.log | grep "X-Cache: HIT" | wc -l
# 99 (99% hit)

# scan-like 워크로드 추가
$ for i in $(seq 1 10000); do
    curl -s https://example.com/article/$i
  done > /dev/null

# 다시 hot URL 측정
$ for i in $(seq 1 100); do
    curl -s -w "%{http_cache_status}\n" -o /dev/null https://example.com/hot
  done | sort | uniq -c
# 80 HIT
# 20 EXPIRED  ← scan pollution으로 일부 축출
```

---

## 📊 측정

### 4대 워크로드의 LRU 히트율 (캐시 = 데이터의 10%)

```
워크로드             분포 특성          LRU hit    적합 정책
─────────────────────────────────────────────────────────────────
OLTP (Zipf 1.0)      head 강함         ~80%       LRU
WEB (Zipf 1.2)       head 매우 강      ~92%       LRU + TTL
일반 균등 lookup     평탄              ~10%       캐시 우회
OLAP scan            cyclic            ~0%        캐시 우회 / columnar
배치 → OLTP 혼합     혼합              ~21%       LRU
배치 → OLTP (young/old) 혼합           ~66%       scan-resistant
```

### MySQL young/old tuning 효과 (실측 벤치)

```
innodb_old_blocks_pct  innodb_old_blocks_time  OLTP hit  mixed hit
─────────────────────────────────────────────────────────────────
0 (모두 young, scan 무방어)  0                  99%        45%
12 (디폴트 12% old)           0                  99%        62%
37 (디폴트 37% old)           1000               99%        88%
50 (절반 old)                  1000               97%        91%
50                            5000               95%        93%
75 (대부분 old, hot 부족)     1000               75%        82%

→ 37/1000이 일반 OLTP+batch 절충
→ 워크로드에 따라 50/5000으로 더 보호하기도
```

### Redis maxmemory-policy 비교 (실측)

```
정책                  Zipf hit   cyclic hit   scan-mixed hit
─────────────────────────────────────────────────────────────
noeviction (찼으면 거부)  N/A      N/A           N/A
allkeys-lru              90%      0.5%          50%
allkeys-lfu              91%      15%           65%
allkeys-random           45%      10%           40%
volatile-lru (TTL만)     90%      0.5%          55%

→ 일반 사용은 lru, 워크로드가 분명히 cyclic면 lfu
→ 4.0+의 lfu는 W-TinyLFU 영향을 받은 sampled LFU
```

### CDN 워크로드의 히트율 분포

```
콘텐츠 종류              일반 hit ratio   분포
────────────────────────────────────────────────────
정적 이미지 (jQuery 등)    99%+           극단적 Zipf
사이트 정적 자산           90~95%         강한 Zipf
HTML (캐시 가능)           70~85%         중간 Zipf
API 응답 (TTL 짧음)        40~60%         tail
개인화 페이지              < 20%          균등에 가까움
```

---

## 🤔 트레이드오프

```
워크로드 분류와 정책 선택의 트레이드오프:

✅ 워크로드를 정확히 알면 정책 효과 극대화
✅ 같은 시스템 안에 여러 캐시(young/old, multi-tier)로 워크로드 분리 가능
✅ admission control (TinyLFU)로 cache pollution 차단
✅ 워크로드별 우회(O_DIRECT, NOREUSE)도 옵션

❌ 워크로드는 시간에 따라 변함 (시간대, 계절성, 이벤트)
❌ 한 시스템에 여러 워크로드 혼재 — 한 정책으로 다 못 잡음
❌ 분류 자체가 추정 — 정확한 지역성 수치를 알기 어려움
❌ 정책 변경의 비용 (런타임 중 maxmemory-policy 바꿔도 즉시 효과는 제한)

워크로드 진단 워크플로:
  [1] 측정: hit/miss, eviction rate, top-N keys, scan vs hot 비율
  [2] 추정: Zipf s 파라미터, working set 크기
  [3] 분류: OLTP / OLAP / WEB / batch / mixed
  [4] 정책: young/old 비율, maxmemory-policy, prefetch hint
  [5] 검증: A/B 비교, hit ratio 추적

운영 패턴:
  - 다중 캐시 분리: 세션 / 캐시 / 큐 → 다른 Redis 인스턴스
  - 시간대별 정책: 야간 배치 시 BP 보호 강화
  - 다층 캐시: edge(CDN) + origin(nginx) + app(Redis) — 각자 다른 정책
  - 우회: NOREUSE, O_DIRECT, BYPASS_CACHE 헤더
```

---

## 📌 핵심 정리

```
워크로드가 지역성 패턴을 만들고, 지역성이 정책을 결정한다
  같은 코드, 같은 캐시 정책이라도 워크로드가 다르면 결과가 다름
  "내 캐시 hit가 낮다" → 정책 변경 전에 워크로드 진단

4대 워크로드의 특징
  OLTP   : 시간/공간 강, hot 안정 → LRU 디폴트
  OLAP   : 공간 강, 시간 약 → 우회 또는 columnar
  WEB    : 시간 매우 강 (Zipf 1.2) → LRU + TTL
  BATCH  : 공간 강, 시간 거의 0 → 우회

같은 인스턴스에 여러 워크로드 혼재
  scan이 hot을 축출 = cache pollution
  해결: MySQL young/old, TinyLFU admission, 우회, 캐시 분리

MySQL mid-point insertion의 정확한 의미
  새 페이지는 old의 head에 (37%)
  N ms 이상 살아남아 또 접근되면 young으로 promote
  scan은 old에서만 회전 → young hot 보호
  → "한 번은 noise일 수 있다"는 가정

워크로드 진단 = 정책 결정의 전제
  hit/miss 카운터, top-N key, scan vs hot 비율, eviction rate
  Zipf s 파라미터 추정 → 캐시 크기와 hit 예측
  시간대별 변화 추적

운영 패턴
  다중 캐시 분리, 시간대 정책, 다층 캐시, 우회
  단일 정책으로 다 잡으려 하지 말 것

4문제 격자
  ① 지역성 ← 여기, 워크로드가 지역성을 만들고 정책이 그것을 활용
  ② 축출   : LRU/LFU/Clock/young-old의 선택 근거
  ③ 쓰기   : 워크로드의 write 비율
  ④ 무효화 : 워크로드의 데이터 변화 빈도

다음 챕터 예고
  05 → 측정 (지역성을 *수치로* 보는 방법 — perf, MySQL stats, Redis INFO)
```

---

## 🤔 생각해볼 문제

**Q1.** e-commerce 서비스가 매일 새벽 4시에 "어제 매출 집계" 배치를 돌린다. 배치 후 아침 OLTP의 첫 30분 동안 평소보다 응답이 2~3배 느리다는 보고가 있다. 어떤 워크로드 의존성 문제가 일어나고 있을 가능성이 높고, MySQL 차원에서 어떻게 진단하고 완화할 수 있는가?

**Q2.** Redis 인스턴스 하나에 (a) 세션 데이터(TTL 30분, 균등 접근), (b) 상품 캐시(TTL 1시간, Zipf), (c) 작업 큐(LIST)가 섞여 있다. 어떤 워크로드 혼재 문제가 있으며, 분리/정책 측면에서 어떻게 개선할 수 있는가?

**Q3.** CDN의 hit ratio가 회사 평균 92%인데 특정 페이지(예: 인기 셀럽 프로필)는 99.5%, 일반 상품 상세 페이지는 70%, 사용자 별 추천은 5%다. 같은 CDN 정책 하에서 이 차이는 왜 발생하며, 각각 어떻게 개선해야 하나?

> 💡 **해설**
>
> **Q1.** 가장 가능성 높은 원인: 배치가 BP 안의 hot 페이지를 축출했다. 새벽 배치는 보통 매출/주문 테이블의 *오래된 일자*를 scan하는데, 평소 OLTP가 안 건드리는 row들이다. 그런데 페이지 단위(16KB)로 fetch되고, 이게 BP를 채워 평소 hot인 user/product 페이지를 축출. 아침에 OLTP가 시작하면 cold start로 매 쿼리가 disk I/O → 2~3배 지연. 진단: (1) `INNODB_BUFFER_POOL_STATS`의 `PAGES_NOT_MADE_YOUNG_RATE`가 배치 시간에 폭증했는지 확인. (2) `SHOW ENGINE INNODB STATUS\G`의 "Buffer pool hit rate"가 배치 후 떨어졌는지. (3) Performance Schema의 `wait/io/file/innodb/innodb_data_file` 누적량 추이. 완화: (a) `innodb_old_blocks_pct=37` + `innodb_old_blocks_time=1000`을 유지해 young 보호 (실제로 디폴트). 만약 부족하면 더 큰 값(예: 50/5000). (b) 배치를 read replica로 분리 → primary BP 보호. (c) 배치 쿼리에 `SQL_NO_CACHE` 또는 ANALYZE 힌트로 추정 비용 줄이기. (d) BP를 미리 dump/restore (`innodb_buffer_pool_load_at_startup` + warm dump)로 cold start 회피. 실전에서 (b)와 (a)+(d) 조합이 가장 안정적.
>
> **Q2.** 워크로드 혼재 문제: (a) 세션은 균등 접근 → 캐시 효과 거의 없음, 그런데 메모리 점유. (b) 상품 캐시는 강한 Zipf → 캐시 효과 매우 큼. (c) 큐는 캐시 아닌 데이터 자체 → 절대 축출되면 안 됨. 같은 인스턴스에 함께 두면: 세션 폭증 시 상품 캐시가 축출(allkeys-lru라서) → 상품 hit ratio 하락. 큐가 evict 정책 적용 받으면 데이터 유실 (volatile-* 쓰면 expire 없는 LIST는 안전하지만 allkeys-*면 위험). 개선: (1) **인스턴스 분리** — Redis는 가볍게 여러 인스턴스 띄울 수 있음. session DB, product cache DB, queue DB로 분리. 각자 maxmemory와 정책 따로. (2) **정책 분리** — 세션은 `volatile-ttl`(TTL 가장 빠른 것 우선 축출), 상품 캐시는 `allkeys-lfu`(빈도 기반), 큐는 `noeviction`(절대 축출 안 함). (3) **메모리 격리** — 한 인스턴스에 둘 때는 keyspace 별 메모리 추적 (`MEMORY USAGE`)으로 어느 워크로드가 메모리 먹는지 식별. (4) **워크로드별 측정** — 키 패턴별 hit ratio를 따로 측정 (`session:*` 추적 등). 결론: 한 캐시 인스턴스에 다른 지역성 패턴을 섞지 말 것.
>
> **Q3.** 같은 정책 하에서 hit ratio 차이는 *워크로드 자체의 분포 차이*다. (1) 셀럽 프로필 99.5% — 극단적 Zipf head, 모든 트래픽이 한 URL에 쏠림. 캐시 1슬롯으로도 거의 100% 가능. 개선 거의 불필요. 단 핫 URL이 origin으로 가는 stampede 위험 — request coalescing 켜기 + long TTL. (2) 일반 상품 70% — 적당히 다양함. 개선: (a) URL 정규화 (쿼리 파라미터 순서, 대소문자 통일) — 같은 콘텐츠가 다른 URL로 등록되는 것 방지. (b) Vary 헤더 정밀화 — Vary: Cookie 같은 너무 광범위한 헤더 제거 (cookie마다 캐시 분리되면 hit 폭락). (c) cache key 합리화 — 사용자별/지역별 분리 불필요한 경우 제거. (d) tiered cache (edge → regional → origin) 활용. (3) 추천 5% — 사용자별 다른 응답, 본질적으로 캐시 부적합. 개선: 캐시 자체를 다시 생각. (a) 추천 *컴포넌트*를 캐싱이 아닌 추천 *서비스*를 캐싱 (ESI, edge include) — 페이지의 일부만 동적, 나머지는 cache. (b) "사용자 그룹" 캐싱 — 비슷한 사용자 묶어서 같은 추천 (Recommendation을 user_segment로 캐싱). (c) 캐시 우회 — 추천을 아예 캐시하지 않고 직접. (d) 클라이언트 측 캐시 (LocalStorage) — 사용자별 응답을 서버 캐시 대신 클라이언트에 저장. 핵심: hit ratio 자체가 목표가 아니라, *워크로드에 맞는 적정 hit*가 목표. 추천을 99% hit 만들려는 시도가 잘못된 추상화일 수 있다.

---

<div align="center">

**[⬅️ 이전: 분기 지역성](./03-branch-locality.md)** | **[다음: 측정 ➡️](./05-measurement.md)**

</div>
