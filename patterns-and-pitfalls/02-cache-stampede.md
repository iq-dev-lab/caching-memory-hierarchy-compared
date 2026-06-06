# Cache Stampede — TTL 만료 순간의 thundering herd

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "TTL이 만료되는 순간" 정확히 어떤 일이 일어나서 시스템이 무너지는가?
- 왜 이 문제가 Redis뿐 아니라 *CDN, DB 쿼리 캐시, DNS, HTTP*에서도 똑같이 발생하는가?
- singleflight, 확률적 조기 갱신(XFetch), per-key lock — 셋의 본질적 차이는?
- 왜 "TTL을 길게 잡으면 해결된다"는 흔한 처방이 *틀린* 진단인가?
- 100ms 짜리 DB 쿼리가 어떻게 10초의 시스템 다운을 만드는가? (정량 분석)

---

## 🔍 왜 이게 존재하는가

### 문제: TTL 만료의 한 순간

```
시간축으로 본 시나리오:

  t=0       Redis SET user:42 (TTL=300s)
  t=0~299   매초 100 req/s, 모두 캐시 히트, DB는 평화로움
  t=300.000 TTL 만료. Redis에서 키 사라짐
  t=300.001 첫 요청 도착 → miss → DB 쿼리 시작 (100ms 걸림)
  t=300.002 두 번째 요청 도착 → 캐시 여전히 미스 → DB 쿼리 시작
  t=300.003 세 번째 요청 도착 → 또 DB 쿼리 시작
  ...
  t=300.100 100ms 동안 100 req/s × 0.1s = 10개? 아니다.
            실제로 분산 환경에서 1초당 동시 요청 N개가 *모두 동시에* DB로 폭주
  t=300.100 첫 응답 받은 앱이 redis.set → 이후 요청은 히트
  
누적 효과:
  TTL 만료 ~ 첫 응답까지 약 100ms 동안 N개의 동시 요청이 모두 미스
  → DB는 평소 0 req/s → 갑자기 N req/s 폭증
  → DB의 connection pool 고갈
  → DB가 느려짐
  → DB 쿼리 시간이 100ms → 500ms로 증가
  → 그 사이 들어온 요청도 모두 미스 → 또 폭주
  → 양의 피드백 (feedback loop) → 시스템 다운

→ "TTL 만료 = 동시 요청 N개가 모두 원본으로 몰림" 이것이 cache stampede
  (= thundering herd, dog-pile)
```

### 4문제와의 연결

```
이 문제는 ④ 무효화의 *부작용*이다.
  
  ① 지역성: 핫 키일수록 stampede가 격렬 (자주 읽힐 키가 만료된 순간)
  ② 축출:   LRU 축출은 stampede를 만들지 않음 (한 키만 사라짐)
  ③ 쓰기:   write-through라면 stampede 없음 (만료 안 함)
  ④ 무효화: ← 여기. TTL 만료/이벤트 invalidation 직후

즉 "신선도를 위해 TTL을 짧게 잡았더니, 만료 순간 시스템이 죽는다"
  이 문제 — 무효화 전략의 비용.
```

### 모든 레이어에서 일어난다

```
HTTP/CDN 엣지 만료:
  CDN 엣지 캐시가 동시에 만료
  → 수만 엣지가 동시에 origin server로 fetch
  → origin DDoS
  → 사이트 다운

DB 쿼리 캐시 만료:
  MySQL 쿼리 캐시(deprecated이지만 비슷한 문제)
  → 무효화 직후 같은 쿼리 N개가 동시에 실행
  → table lock + 동시 쿼리 폭주

DNS 캐시 만료:
  부정 캐시(NXDOMAIN) TTL 만료
  → resolver 수천 개가 동시에 authoritative server로 query
  → DNS DDoS

CPU 캐시 라인 invalidate:
  한 스레드 write → 다른 코어들이 모두 invalidate
  → 모두가 메모리에서 다시 fetch (cache miss storm)
  → 메모리 대역폭 폭증 (false sharing의 형제)
```

---

## 😱 잘못된 이해 (❌/✅)

### Before: "TTL을 길게 하면 해결된다"

```python
# ❌ 잘못된 처방
redis.setex(key, 3600, value)  # TTL 1시간으로 늘림

# 효과:
#   stampede가 더 드물게 발생 (1시간에 한 번)
#   그러나 *한 번 발생할 때의 격렬함은 동일*
#   오히려 TTL이 길면 데이터가 stale해진 채 더 오래 쓰인다
#   → "확률 ↓, 한 번의 충격 = 동일" — 본질적 해결 아님
```

### Before: "TTL을 랜덤화하면 된다"

```python
# ❌ 부분적으로만 맞음
ttl = 300 + random.randint(-30, 30)  # ±10% jitter
redis.setex(key, ttl, value)

# 효과:
#   서로 다른 *키*의 만료 시간이 분산됨
#   그러나 *한 키*에 대한 stampede는 그대로
#   핫 키 하나가 만료될 때 여전히 N 동시 요청이 DB로 감
#   → "여러 키가 동시에 만료되는 cliff"는 해결, "한 키의 stampede"는 미해결
```

### Before: "캐시는 마법 — TTL만 잘 잡으면 끝"

```python
# ❌ 잘못된 이해
# "Redis 잘 쓰면 DB는 평화롭다"

# ✅ 실제:
# TTL 기반 캐시는 본질적으로 *주기적 미스 폭주*를 발생시킨다.
# 정상 상태에서 평화로워 보이지만, 매 TTL 주기마다 짧은 spike가 있다.
# 트래픽이 충분히 크면 이 spike 하나가 다운으로 이어진다.
# → singleflight, probabilistic refresh 같은 *능동적 대응*이 필요.
```

### Before: "락 한 번 잡으면 끝"

```python
# ❌ 단순한 락의 함정
def get(key):
    v = redis.get(key)
    if v: return v
    with redis.lock(f"lock:{key}"):
        v = redis.get(key)  # double-check
        if v: return v
        v = db.query(...)
        redis.setex(key, 300, v)
    return v

# 문제:
#   락을 못 잡은 요청 N-1개는 *블록*된다
#   → 그 시간 동안 thread/connection 점유
#   → 다른 키 요청도 굶음 (head-of-line blocking)
# 락 자체는 맞지만 *대기 정책*이 필요
# → singleflight는 "락" + "결과 공유"의 결합
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: Singleflight — 같은 키는 한 명만 가서, 결과를 공유

```
시간축:

  t=300.001  req1 도착 → cache miss → DB 쿼리 시작 (in-flight)
  t=300.002  req2 도착 → cache miss → "이미 req1이 가고 있다" 알고 대기
  t=300.003  req3 도착 → 마찬가지로 대기
  ...
  t=300.100  req1의 DB 응답 도착 → 결과를 모든 대기자에게 broadcast
             → 동시에 cache.set
  t=300.101  새 req → cache hit

특징:
  락을 명시적으로 잡지 않고, *진행 중인 작업의 future*를 공유한다
  Go의 singleflight.Do, JS의 dedupingInterval, Python asyncio.Future + dict
  
효과:
  N 동시 요청 → DB 쿼리는 1번만
  대기자들은 *그 1번의 결과*를 받음
```

```go
// Go의 표준 singleflight
import "golang.org/x/sync/singleflight"

var g singleflight.Group

func GetUser(id string) (*User, error) {
    v, err, _ := g.Do("user:"+id, func() (interface{}, error) {
        // 이 함수는 같은 키에 대해 *동시 1회만* 실행됨
        if cached, ok := redis.Get("user:" + id); ok {
            return cached, nil
        }
        user, err := db.QueryUser(id)
        if err != nil { return nil, err }
        redis.SetEX("user:"+id, user, 300)
        return user, nil
    })
    if err != nil { return nil, err }
    return v.(*User), nil
}

// 동시 N 요청이 같은 id로 들어와도 db.QueryUser는 1번만 호출됨
// 나머지 N-1개는 첫 호출의 결과를 공유
```

### 패턴 2: 확률적 조기 갱신 (Probabilistic Early Refresh, XFetch)

```
아이디어:
  TTL이 *만료되기 전*에, 만료에 가까울수록 더 높은 확률로 미리 갱신한다
  → 만료 순간 N 동시 요청이 몰릴 일 자체가 없음
  → 단일 요청이 미리 갱신을 트리거

수식 (XFetch, Vattani et al. 2015):
  expire = 캐시 키의 만료 시각 (절대 시간)
  delta  = 원본 fetch에 걸리는 평균 시간
  beta   = 튜닝 파라미터 (보통 1.0)
  now    = 현재 시각
  
  trigger early refresh if:
    now - delta * beta * ln(rand()) >= expire
    
  → 만료에 가까울수록 rand()가 작아도 trigger 확률 상승
  → 만료 시점 도달 전에 *어느 한 요청이 미리* 갱신
```

```python
import math, random, time

def xfetch_get(key, ttl, fetcher, delta=0.1, beta=1.0):
    cached = redis.get(key)
    if cached is None:
        # 콜드 미스
        v = fetcher()
        expire = time.time() + ttl
        redis.setex(key, ttl, pack(v, expire))
        return v
    
    v, expire = unpack(cached)
    now = time.time()
    
    # 확률적 조기 갱신 결정
    if now - delta * beta * math.log(random.random()) >= expire:
        # 미리 갱신 (이 요청은 기존 v를 받음, 다음 요청부터 새 값)
        v_new = fetcher()
        new_expire = now + ttl
        redis.setex(key, ttl, pack(v_new, new_expire))
        return v_new
    
    return v

# 효과:
#   N 동시 요청 중 어느 1개가 미리 갱신을 시작
#   나머지는 *아직 유효한* 값을 받음
#   → 만료 순간이 사라짐 (stampede 발생 시점 자체가 없음)
```

### 패턴 3: Per-key Lock (락 + 백오프 / 짧은 대기)

```python
# Redis SET NX EX를 락으로 사용
def get_with_lock(key, fetcher, ttl=300, lock_ttl=10):
    v = redis.get(key)
    if v: return v
    
    lock_key = f"lock:{key}"
    if redis.set(lock_key, "1", nx=True, ex=lock_ttl):
        # 락 획득 → 내가 가져온다
        try:
            v = fetcher()
            redis.setex(key, ttl, v)
            return v
        finally:
            redis.delete(lock_key)
    else:
        # 락 못 잡음 → 짧게 대기 후 재시도
        for i in range(10):
            time.sleep(0.05 * (i + 1))  # 50ms, 100ms, ...
            v = redis.get(key)
            if v: return v
        # fallback: 락 우회해서 직접 호출 (stale data 반환 등)
        return stale_or_fail()
```

```lua
-- Atomic Lua script — get-or-acquire-lock
local key = KEYS[1]
local lock_key = KEYS[2]
local lock_ttl = tonumber(ARGV[1])

local val = redis.call('GET', key)
if val then
    return {1, val}  -- hit
end

local acquired = redis.call('SET', lock_key, '1', 'NX', 'EX', lock_ttl)
if acquired then
    return {2, nil}  -- caller fetches
else
    return {3, nil}  -- wait
end
```

### 패턴 4: Stale-While-Revalidate (SWR) — 만료된 값을 반환하고 비동기로 갱신

```
원리:
  TTL이 끝나도 *즉시* 키를 지우지 않음
  "stale 상태"로 두고, 한 요청이 트리거되면 비동기 갱신 시작
  대기자들에게는 stale 값을 즉시 반환

흐름:
  TTL fresh    : 정상 반환
  TTL expired but within stale window:
    → stale 값 즉시 반환 (응답 빠름)
    → 백그라운드로 fetcher 실행하여 갱신
  TTL stale 윈도우도 초과:
    → 동기 fetch (cold miss)

HTTP에서는 RFC 5861의 stale-while-revalidate 헤더로 표준화됨:
  Cache-Control: max-age=60, stale-while-revalidate=300
  → 60초간 fresh, 그 뒤 300초간 stale 반환 + 비동기 갱신
```

```python
def swr_get(key, fetcher, fresh_ttl=60, stale_ttl=300):
    entry = redis.get(key)
    if entry:
        v, fetched_at = unpack(entry)
        age = time.time() - fetched_at
        
        if age < fresh_ttl:
            return v  # fresh
        
        if age < fresh_ttl + stale_ttl:
            # stale 반환 + 비동기 갱신
            if redis.set(f"refreshing:{key}", "1", nx=True, ex=30):
                threading.Thread(target=async_refresh, 
                                args=(key, fetcher, fresh_ttl + stale_ttl)).start()
            return v
    
    # cold or beyond stale window
    return sync_fetch(key, fetcher, fresh_ttl + stale_ttl)
```

---

## 🔬 레이어 가로지르기

### 같은 stampede가 6레이어에서 어떻게 발현하는가

| 레이어 | 만료/무효화 시점 | stampede 모양 | 표준 대응 |
|--------|------------------|---------------|-----------|
| **CPU 캐시** | MESI invalidate (다른 코어 write) | N개 코어가 동시에 메모리 fetch | hardware coherence + MOESI 변형 |
| **OS Page Cache** | `drop_caches` 또는 메모리 압박 | 동시 syscall이 디스크로 폭주 | readahead, page lock |
| **DB Buffer Pool** | LRU 축출된 페이지를 동시 쿼리가 요청 | 디스크 I/O storm | OS readahead, BP에서 자체 락 |
| **Redis** | TTL 만료, EVICT | 동시 N 요청이 origin DB로 | singleflight, XFetch, SWR |
| **HTTP/CDN** | Cache-Control max-age 만료 | 엣지 수만 개가 origin으로 fetch | SWR, edge revalidation, request coalescing |
| **앱 메모리 (Caffeine)** | refreshAfterWrite, expireAfter | local thundering herd | refreshAfterWrite는 *비동기* (built-in SWR) |

### 대응 기법 매핑

```
                  Singleflight  XFetch      Per-key Lock   SWR
CPU coherence     ✓ (MESI)      ×           ✓ (캐시 라인 락) ×
OS Page Cache     ✓ (page lock) ×           ✓               × 
DB Buffer Pool    ✓ (page latch)×           ✓               ×
Redis (앱)        ✓ (라이브러리)✓            ✓ (Lua)        ✓
CDN/HTTP          ✓ (request coalescing)    ✓               ✓ (stale-while-revalidate)
Caffeine/local    ✓ (built-in)  ×           ×               ✓ (refreshAfterWrite)

→ 같은 아이디어의 다른 이름:
  singleflight ↔ request coalescing ↔ deduplicating fetch ↔ page latch
  SWR ↔ refreshAfterWrite ↔ stale-while-revalidate ↔ background refresh
```

### CDN의 stampede — Origin Shield

```
일반 CDN:
  
  [client] ─→ [edge×100] ─→ [origin]
  
  TTL 만료 시:
    100개 엣지가 동시에 origin fetch → origin DDoS

Origin Shield 패턴:
  
  [client] ─→ [edge×100] ─→ [shield×3] ─→ [origin]
  
  엣지가 origin이 아닌 shield 한 층을 거침
  100 엣지의 요청이 3 shield에서 coalesce → origin엔 단일 요청
  
  Cloudflare "Tiered Cache", Akamai "SureRoute", Fastly "Origin Shield"
  → 본질적으로 거대 분산 singleflight
```

---

## 💻 실험으로 확인하기

### 실험 1: stampede 재현 (Python + Redis)

```python
# bench_stampede.py
import redis, threading, time, statistics

r = redis.Redis()
r.delete("hot_key")

def expensive_db_query():
    time.sleep(0.1)  # 100ms 모사
    return "result"

db_calls = 0
db_lock = threading.Lock()

def worker_naive(key):
    global db_calls
    v = r.get(key)
    if v: return v.decode()
    
    with db_lock:
        db_calls += 1
    v = expensive_db_query()
    r.setex(key, 60, v)
    return v

# 1차: 캐시 채우기
worker_naive("hot_key")
db_calls = 0
time.sleep(60)  # TTL 만료 대기 — 또는 그냥 r.delete("hot_key")
r.delete("hot_key")

# 2차: 동시 100 스레드
threads = []
latencies = []
def task():
    t0 = time.perf_counter()
    worker_naive("hot_key")
    latencies.append((time.perf_counter() - t0) * 1000)

for _ in range(100):
    threads.append(threading.Thread(target=task))
for t in threads: t.start()
for t in threads: t.join()

print(f"DB calls: {db_calls}")
print(f"p50: {statistics.median(latencies):.1f}ms")
print(f"p99: {statistics.quantiles(latencies, n=100)[98]:.1f}ms")

# 예상 출력:
# DB calls: 100         ← 모두 미스 → 모두 DB로 폭주
# p50: 100ms
# p99: 100ms
# → DB가 평소 0 qps → 갑자기 100 qps spike
```

### 실험 2: singleflight로 해결 (Go)

```go
package main

import (
    "fmt"
    "sync"
    "sync/atomic"
    "time"
    "golang.org/x/sync/singleflight"
)

var (
    g       singleflight.Group
    dbCalls int64
)

func expensiveQuery() (string, error) {
    atomic.AddInt64(&dbCalls, 1)
    time.Sleep(100 * time.Millisecond)
    return "result", nil
}

func getWithSingleflight(key string) (string, error) {
    v, err, shared := g.Do(key, func() (interface{}, error) {
        return expensiveQuery()
    })
    _ = shared  // true면 다른 호출자와 결과 공유
    if err != nil { return "", err }
    return v.(string), nil
}

func main() {
    var wg sync.WaitGroup
    start := time.Now()
    
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            getWithSingleflight("hot_key")
        }()
    }
    wg.Wait()
    
    fmt.Printf("DB calls: %d\n", dbCalls)        // 1
    fmt.Printf("elapsed: %v\n", time.Since(start)) // ~100ms
}

// 출력:
// DB calls: 1
// elapsed: 100ms
// → 100 동시 요청이 1번의 DB 호출만 트리거
```

### 실험 3: XFetch (확률적 조기 갱신) 시뮬레이션

```python
import math, random, time, redis, threading

r = redis.Redis()
db_calls = 0
db_lock = threading.Lock()

DELTA = 0.1   # fetch 평균 시간
BETA  = 1.0   # 튜닝 파라미터
TTL   = 60

def xfetch_get(key):
    global db_calls
    entry = r.get(key)
    if entry is None:
        with db_lock: db_calls += 1
        v = "result"; expire = time.time() + TTL
        r.setex(key, TTL, f"{v}|{expire}")
        time.sleep(0.1)
        return v
    
    parts = entry.decode().split("|")
    v, expire = parts[0], float(parts[1])
    now = time.time()
    
    # 확률적 조기 갱신
    if now - DELTA * BETA * math.log(random.random()) >= expire:
        # 미리 갱신을 시도 (이 요청도 새로 가져옴)
        with db_lock: db_calls += 1
        v_new = "result_v2"
        new_expire = now + TTL
        r.setex(key, TTL, f"{v_new}|{new_expire}")
        time.sleep(0.1)
        return v_new
    
    return v

# 시나리오: 매 1초마다 100 요청이 30초간 들어옴
r.delete("hot_key")
xfetch_get("hot_key")  # 콜드 채움

db_calls = 1
for sec in range(30):
    threads = []
    for _ in range(100):
        threads.append(threading.Thread(target=xfetch_get, args=("hot_key",)))
    for t in threads: t.start()
    for t in threads: t.join()
    time.sleep(1)

print(f"Total DB calls in 30s (3000 requests): {db_calls}")
# 예상: ~3 (TTL 60이지만 확률적 갱신으로 4~6회 trigger)
# 만약 naive였다면: TTL 만료 시점에 100개가 동시에 갔을 것
```

### 실험 4: ASCII 타임라인 — 세 가지 패턴 시각화

```
NAIVE (stampede 그대로):
  
  TTL 만료 ─┐
            ▼
  ───────────────────────────────────────────→ time
            │ req1 ───────────────► DB
            │ req2 ───────────────► DB
            │ req3 ───────────────► DB
            ├─── 100 req 동시 폭주 ───
            │ req100 ──────────────► DB
            │                         set cache
            │                         
  결과: 100 DB calls, 100ms p99


SINGLEFLIGHT:
  
  TTL 만료 ─┐
            ▼
  ───────────────────────────────────────────→ time
            │ req1 ───────────────► DB
            │ req2 ─── wait ───────► (req1 결과 공유)
            │ req3 ─── wait ───────► (req1 결과 공유)
            │ ...
            │ req100 ─ wait ───────► (req1 결과 공유)
            │                         set cache (req1만)
  결과: 1 DB call, 100ms p99


XFETCH (probabilistic early refresh):
  
  TTL 만료에 *가까워질수록* 확률적 갱신:
  
  t=50s              t=55s          t=60s (만료)
   │ req500           │ req(early)   │ 
   │ 통과              │ trigger      │ (이미 갱신됨)
   │                   ▼               │
   │                  DB ────► 새 값    │
  ───────────────────────────────────────► time
  
  결과: 만료 *순간*이 없음. 갱신은 분산되어 발생.


SWR (stale-while-revalidate):
  
  fresh ──────────► stale (반환 + 비동기 갱신) ──► 새 fresh
   │                  │
   t=0               t=60 (max-age 만료)
                      │
                      ▼ 비동기
                     DB ──► set cache
  결과: 응답은 항상 빠름, *원본 fetch는 비동기로 1번*만
```

---

## 📊 측정

### 무엇을 봐야 하나

```
정상 상태 메트릭:
  - 캐시 히트율 (정상)
  - 원본 QPS (낮음)
  - p99 latency (낮음)

stampede 신호:
  - 원본 QPS의 *주기적 스파이크* (TTL 주기와 일치)
  - p99 latency의 갑작스러운 폭증
  - DB connection pool 사용률 spike
  - 캐시 hit ratio 일시 폭락
```

### Prometheus 메트릭 예

```promql
# 원본 호출 spike 감지
rate(db_query_total[1m]) > 10 * avg_over_time(rate(db_query_total[1m])[1h:1m])

# singleflight 효과 검증
sum(rate(cache_singleflight_shared_total[5m]))
  / sum(rate(cache_singleflight_total[5m]))
# → 공유 비율. 0.99면 100 요청 중 1개만 실제 fetch
```

### Redis로 stampede 흔적 찾기

```bash
# slowlog로 cold-miss 직후 느린 명령 확인
redis-cli SLOWLOG GET 100 | head -50

# MONITOR로 만료 직후 명령 패턴 관찰
redis-cli MONITOR | grep -E "GET hot_key|SET hot_key"
# 동시 100개 GET이 미스 → 100개 SET이 거의 동시 → naive stampede

# INFO commandstats로 SET 빈도 비정상 증가 확인
redis-cli INFO commandstats | grep cmdstat_set
```

### 분산 환경 — request coalescing 효과

```
CDN edge가 100개일 때:

  Without coalescing:
    100 edges × 100 reqs/sec = 10,000 reqs to origin

  With request coalescing (per-edge):
    100 edges × 1 req per fetch = 100 reqs to origin  (100x reduction)

  With origin shield (3 shield):
    100 edges → 3 shield → 3 reqs to origin             (3,333x reduction)
```

---

## 🤔 트레이드오프

```
Singleflight
  ✅ 정확 — 항상 fetch 1번
  ✅ 결과를 모든 대기자에게 공유
  ❌ 대기자가 fetch 끝까지 *블록* (latency = fetch 시간)
  ❌ fetch가 실패하면 모든 대기자가 같은 실패를 봄
  ❌ 분산 환경에서는 *노드별 singleflight* — 노드 간엔 여전히 N개 fetch
     (Redis Lua 또는 분산 락으로 해결)

XFetch (probabilistic early refresh)
  ✅ 만료 *순간* 자체가 사라짐 — spike 없음
  ✅ 대기자 없음 — 모두 유효한 값을 받음
  ✅ TTL을 짧게 잡아도 안전 (신선도 ↑)
  ❌ 약간의 추가 fetch 발생 (TTL 끝나기 전 갱신)
  ❌ delta, beta 튜닝 필요
  ❌ 만료 직전 트래픽 0이면 갱신 안 됨 → 다음 요청은 cold miss

Per-key Lock
  ✅ 단순 — Redis SET NX EX로 구현
  ✅ 락을 못 잡으면 polling으로 새 값을 기다림
  ❌ Lock TTL 만료 시 다시 stampede (락 leak 위험)
  ❌ 락 대기 중 클라이언트가 죽으면 다른 대기자도 영원히 대기 가능
  ❌ 분산 락은 Redlock 등 복잡한 구현 필요

SWR (stale-while-revalidate)
  ✅ 응답 latency = 항상 캐시 응답 (빠름)
  ✅ stampede 사실상 0 (비동기 갱신 1번)
  ✅ HTTP 표준 — CDN에서 헤더만으로 켬
  ❌ 약간 stale한 데이터 반환 (강 일관성 불가)
  ❌ 만료 후 한참 안 읽힌 키는 cold miss
  ❌ 갱신 실패 시 stale window 끝나면 cold miss
```

### 조합 — 실전에서는 함께 쓴다

```
싱글노드 앱 캐시 (Caffeine):
  refreshAfterWrite + asyncRefresh = SWR + singleflight 내장

분산 Redis 앞:
  layer 1: 앱 내 singleflight (노드 내 dedupe)
  layer 2: Redis SET NX EX 락 (노드 간 dedupe)
  layer 3: SWR로 stale 반환 가능 (UX 보장)

HTTP/CDN:
  Cache-Control: max-age=60, stale-while-revalidate=300, stale-if-error=86400
  Origin Shield (Cloudflare Tiered Cache) — 거대 분산 singleflight
```

---

## 📌 핵심 정리

```
Cache Stampede란
  TTL 만료/invalidation 직후 N개 동시 요청이 모두 원본으로 폭주
  ④ 무효화의 본질적 부작용
  모든 레이어(CPU/OS/DB/Redis/CDN/HTTP)에서 동일하게 발생

오해와 진실
  ✘ "TTL을 길게 잡으면 해결" — 확률만 ↓, 한 번의 충격 동일
  ✘ "TTL 랜덤화로 해결" — 키별 cliff만 해결, 키 내 stampede는 그대로
  ✓ "능동적 dedupe 메커니즘 필요" — singleflight, XFetch, lock, SWR

네 가지 해결 패턴
  ① Singleflight — fetch 진행 중인 future 공유 (Go, 표준)
  ② XFetch — 만료 가까울수록 확률적 조기 갱신 (만료 순간 없앰)
  ③ Per-key Lock — Redis SET NX EX, double-check
  ④ SWR — stale 즉시 반환 + 비동기 갱신 (HTTP 표준)

레이어별 자연 대응
  CPU: MESI + 캐시 라인 락 (singleflight 형)
  OS:  page lock + readahead
  DB:  page latch + buffer pool 내부 락
  Redis: 앱 라이브러리 (singleflight, XFetch, Lua 락)
  CDN: request coalescing + Origin Shield (분산 singleflight)
  HTTP: stale-while-revalidate (RFC 5861)
  Caffeine: refreshAfterWrite + asyncRefresh

조합이 정답
  앱: singleflight (노드 내)
  Redis: SET NX EX 락 (노드 간)
  HTTP/CDN: SWR (응답 빠름 보장)
```

---

## 🤔 생각해볼 문제

**Q1.** Go의 `singleflight.Group.Do`는 같은 키의 동시 호출을 1번으로 묶지만, 첫 호출이 *영원히 끝나지 않으면* 모든 대기자가 영원히 블록된다. 이를 방지하는 패턴은? 또 첫 호출이 실패해도 다음 요청에 캐시되지 않게 하려면?

**Q2.** XFetch의 핵심 수식 `now - delta * beta * ln(rand()) >= expire`를 직관적으로 설명하라. 만료 1초 전, 만료 5초 전, 만료 30초 전 각각의 갱신 확률은 어떻게 다른가? `beta`를 키우거나 줄이면 어떤 효과?

**Q3.** CDN이 100개 엣지를 운영한다. 각 엣지가 자체 singleflight를 가져도, 100개 엣지가 동시에 origin으로 가는 stampede는 막을 수 없다. *분산* singleflight를 어떻게 구현할 수 있는가? Cloudflare의 Tiered Cache가 채택한 방법은?

> 💡 **해설**
>
> **Q1.** `DoChan`을 사용하면 결과를 channel로 받을 수 있어 select + timeout으로 안전하게 대기 가능: `select { case res := <-g.DoChan(key, fn): ...; case <-time.After(2*time.Second): g.Forget(key); return errTimeout }`. `Forget(key)`는 in-flight 등록을 강제 해제해서 다음 요청이 새로 trigger 가능하게 한다. 실패도 캐시 안 하려면 fn 안에서 에러 시 캐시 set 하지 않고, singleflight 자체는 *호출 결과(에러 포함)*만 공유하므로 그 결과는 일시적으로 공유될 수 있다. 일시 공유도 막으려면 `singleflight.Group`의 결과를 받은 후 에러면 `g.Forget(key)`를 호출해서 다음 요청은 새로 시도하게 한다. 또는 패키지 단위로 *retriable error*는 캐시 안 하는 wrapper를 만든다.
>
> **Q2.** 직관적 의미: `delta * beta * ln(rand())`는 *음수의 랜덤 값*이다 (rand()가 (0,1)이므로 ln(rand())는 음수). 그 절댓값은 평균 `delta * beta` 정도. 따라서 `now - (음수) >= expire`는 `now + |랜덤| >= expire`. 즉 "현재 시각에 랜덤한 양만큼 가산해도 만료를 넘는다면 갱신". 만료까지 30초 남았으면 거의 trigger 안 됨 (랜덤이 30초 이상 나와야 함, 매우 드뭄). 만료 1초 전이면 1초보다 큰 랜덤만 나오면 trigger — 확률 매우 높음. `beta`를 키우면 평균 랜덤 양이 커져 *더 일찍* 갱신을 시작하는 경향 (보수적, 갱신 빈도 ↑). `beta`를 줄이면 만료 직전에만 trigger (공격적, 갱신 빈도 ↓ 하지만 stampede 위험 ↑). delta는 *원본 fetch에 걸리는 시간*이므로 자동 튜닝: fetch가 오래 걸리면 더 일찍 시작해야 한다는 의미.
>
> **Q3.** 분산 singleflight는 세 가지 접근:
> ① **공유 락 저장소** — 모든 엣지가 같은 분산 락(Redis, etcd, Zookeeper)을 공유. 한 엣지가 락 획득 → 다른 엣지는 대기 또는 stale 반환. 단점: 락 저장소 자체가 SPOF, 지리적 latency.
> ② **계층적 캐시 (Tiered Cache, Origin Shield)** — Cloudflare가 채택. 100개 엣지가 직접 origin으로 가지 않고 3~5개의 "shield" 노드를 거침. 100 → 3 → 1로 줄어듦. 각 계층에서 자연스러운 coalescing.
> ③ **Consistent Hashing** — 키별로 *특정 엣지*가 "owner"가 되고, 다른 엣지가 미스 시 owner에게 먼저 묻고 owner만 origin으로 감. 단점: owner 죽으면 fallback 복잡.
> Cloudflare의 Tiered Cache는 ② 방식. 엣지 → regional tier → origin. 같은 키 fetch가 regional tier에서 자연스럽게 합쳐짐 (regional tier 내부 singleflight). 결과적으로 100×100=10,000 reqs가 origin엔 1 req로 줄어든다. Akamai의 SureRoute, Fastly의 Origin Shield도 같은 아이디어. 본질적으로 "stampede를 푸는 것은 dedupe할 수 있는 *공통 지점*을 만드는 것" — 그것이 락이든, shield 노드든, owner든.

---

<div align="center">

**[⬅️ 이전: 캐시 패턴](./01-cache-patterns.md)** | **[다음: 부정 캐싱 ➡️](./03-negative-cache.md)**

</div>
