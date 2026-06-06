# 캐시 패턴 — cache-aside, read-through, write-back, write-around

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시를 쓴다"는 한 단어가 어떻게 4가지 본질적으로 다른 패턴으로 분기하는가?
- cache-aside가 가장 흔한 이유와, 그것이 *항상 옳지는 않은* 이유는 무엇인가?
- read-through와 cache-aside의 차이는 "누가 미스를 처리하느냐"라는 한 줄로 환원되는가?
- write-back은 왜 *성능*과 *내구성*을 교환하는 패턴인가?
- write-around가 적합한 워크로드는 무엇이며, write-through와 어떻게 결합하는가?
- 4문제(지역성·축출·쓰기·무효화) 격자에서 각 패턴이 어떤 자리를 채우는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "캐시를 쓴다"는 모호한 한 단어

```
시나리오:
  앱 → DB 직접 조회 → 평균 50ms
  Redis를 앞에 두고 싶음 → "캐시를 쓴다"
  
질문 1: 누가 캐시에 값을 넣는가? (앱? 캐시 라이브러리?)
질문 2: 미스가 나면 누가 원본을 로드하는가? (앱? 라이브러리?)
질문 3: 데이터를 *쓸 때* 캐시도 같이 갱신하는가? (즉시? 비동기?)
질문 4: 쓰기에 대해 캐시를 *우회*해야 할 워크로드가 있는가?

→ 이 4가지 질문의 답이 4가지 패턴을 만든다.
   cache-aside / read-through / write-back / write-around
   
→ 잘못 고르면 다음 중 하나가 망가진다:
   ① 일관성 (오래된 값을 반환)
   ② 내구성 (캐시 죽으면 데이터 날아감)
   ③ 성능 (캐시를 쓰는데도 느림 — 캐시 오염)
   ④ 운영 복잡도 (코드가 곳곳에 흩어짐)
```

### 4문제와의 연결

```
패턴은 4문제 중 ②축출과 ③쓰기 위에서 정의된다.

  ① 지역성: 무엇을 캐싱할지 (어느 패턴이든 동일)
  ② 축출:   캐시 가득 차면 누구를 (어느 패턴이든 LRU/LFU 등 사용)
  ③ 쓰기:   ← 패턴이 여기를 결정한다 (write-through / write-back / write-around)
  ④ 무효화: 원본 바뀌었을 때 (패턴별로 자연스럽게 답이 갈림)

cache-aside : ③에 대해 "앱이 캐시를 명시적으로 무효화/갱신"
read-through: ②③④를 라이브러리에 위임
write-back  : ③에 대해 "캐시에만 쓰고 나중에 비동기로 원본"
write-around: ③에 대해 "쓰기는 캐시를 우회, 원본만"
```

---

## 😱 잘못된 이해 (❌/✅)

### Before: "캐시는 그냥 앞에 두면 된다"

```python
# ❌ 잘못된 이해
def get_user(user_id):
    return db.query("SELECT * FROM users WHERE id = ?", user_id)

# "Redis를 앞에 두면 알아서 빨라진다"
def get_user_v2(user_id):
    return redis.get(f"user:{user_id}") or db.query(...)
    # 캐시 채우기는? 만료는? 일관성은?
    # → 패턴 선택 없이 코드에 캐시를 던지면 결국 한 번도 일관성을 못 잡는다
```

```python
# ✅ 실제: 패턴이 먼저, 코드는 그 다음
# Step 1: 워크로드 분석 → 패턴 결정
# Step 2: 그 패턴이 4문제 각각을 어떻게 푸는지 명시
# Step 3: 코드는 그 결정의 구현체
```

### Before: "cache-aside만 알면 충분하다"

```python
# ❌ 잘못된 이해
# "cache-aside가 표준이다. 다른 패턴은 학술적."

# ✅ 실제:
# cache-aside는 *가장 흔하지만* 항상 옳지는 않다.
# - 미스 검색이 매우 비싼 워크로드 → read-through로 캐시 라이브러리에 위임
# - 쓰기가 많고 *일부만* 다시 읽힐 워크로드 → write-around로 캐시 오염 회피
# - 미친 쓰기 처리량이 필요한 시스템 → write-back (단, 내구성 트레이드)
# - 강한 일관성이 필수인 도메인 → write-through
```

### Before: "write-back은 위험하니까 항상 write-through"

```c
// ❌ 잘못된 이해
// "쓰기 손실이 무서우니 write-through만 쓰자"

// ✅ 실제:
// CPU 캐시는 거의 항상 write-back이다.
// MESI 프로토콜로 *언제 디스크/메인 메모리에* 반영할지 명확한 규칙.
// 즉 write-back은 "위험"이 아니라 *적절한 일관성 메커니즘과 결합되면* 표준이다.
// DB Buffer Pool도 write-back + WAL로 내구성 확보.
// "위험"의 정체는 "메커니즘 없는 write-back"이지 write-back 자체가 아니다.
```

### Before: "캐시를 쓰면 일관성은 포기"

```python
# ❌ 잘못된 이해
# "캐시를 쓰는 순간 stale data는 어쩔 수 없다"

# ✅ 실제:
# 일관성은 패턴 + 무효화 전략의 *조합*에 달려있다.
# - write-through + 동기 무효화 → strong consistency 근사
# - cache-aside + TTL 짧게 → eventual consistency
# - write-back + 비동기 반영 → 일관성 약함 (내구성도 약함)
# - read-through + event invalidation → 강 일관성 가능
# → 어느 정도의 일관성이 필요한지 *먼저* 정하고 패턴을 고른다.
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: Cache-Aside (Lazy Loading) — 가장 흔함

```
                       ┌──────────┐
                  ②    │  Cache   │   ①
              ┌───────→│  (Redis) │←────┐
              │   miss └──────────┘ hit │
              │                          │
        ┌─────┴─────┐              ┌─────┴────┐
        │    App    │ ③           │   App    │
        │  load DB  │              │  return  │
        └─────┬─────┘              └──────────┘
              ↓
        ┌──────────┐
        │    DB    │
        └──────────┘
        ④ store back to cache

흐름:
  read 흐름:
    1) 앱이 캐시 조회
    2) 히트면 반환
    3) 미스면 앱이 직접 DB 조회
    4) 결과를 캐시에 저장
    5) 반환
    
  write 흐름:
    1) 앱이 DB에 쓰기
    2) 앱이 명시적으로 캐시 무효화 (delete) 또는 갱신 (set)

→ 앱이 캐시를 *명시적으로* 다룬다. 캐시는 "단순한 키-값 저장소"
```

```python
# cache-aside 의사 코드
def get_user(user_id):
    key = f"user:{user_id}"
    cached = redis.get(key)
    if cached:
        return json.loads(cached)
    
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    if user:
        redis.setex(key, 300, json.dumps(user))  # TTL 5분
    return user

def update_user(user_id, data):
    db.execute("UPDATE users SET ... WHERE id = ?", user_id)
    redis.delete(f"user:{user_id}")  # 무효화
    # 또는 redis.setex(...)로 새 값 즉시 채움
```

### 패턴 2: Read-Through — 라이브러리에 위임

```
                  ┌──────────────────┐
              ①   │  Cache Library   │
        App ─────→│  (Caffeine,      │
        return    │   Spring Cache,  │
              ↑   │   Guava)         │
              │   └────────┬─────────┘
              │            │ miss
              │            ↓
              │      ┌──────────┐
              │      │    DB    │
              │      └──────────┘
              │ ②    ↑
              └──────┘  load through

흐름:
  앱은 캐시 라이브러리에만 요청
  라이브러리가 미스 시 *자동으로* loader 함수 호출
  결과를 캐시에 채우고 앱에 반환
  앱 코드에서 DB는 보이지 않는다

→ 캐시 라이브러리가 "원본 로드 로직"을 알고 있다.
   loader: K → V 함수를 등록한다.
```

```java
// read-through 의사 코드 (Caffeine 예)
LoadingCache<Long, User> cache = Caffeine.newBuilder()
    .expireAfterWrite(5, TimeUnit.MINUTES)
    .maximumSize(10_000)
    .build(userId -> db.findUser(userId));  // ← loader

// 앱 코드는 단지:
User u = cache.get(userId);
// 캐시가 히트면 즉시, 미스면 loader가 호출되어 DB → 캐시 → 반환
```

### 패턴 3: Write-Back (Write-Behind) — 비동기 반영

```
        App ─── write ───→ Cache (Redis)
                              │
                              │ ① 즉시 반환 (앱은 빠름)
                              │
                              ↓ ② 백그라운드 잡
                          ┌───────┐
                          │ Queue │
                          └───────┘
                              ↓ ③ 배치 flush
                          ┌───────┐
                          │  DB   │
                          └───────┘

흐름:
  write 흐름:
    1) 앱이 캐시에 쓰기
    2) 캐시는 즉시 반환 (앱 지연 ↓)
    3) 백그라운드 워커가 batch로 DB에 반영
    
  read 흐름:
    1) 캐시에서 즉시 반환 (대부분 hit)
    2) 미스면 cache-aside/read-through와 유사

→ CPU 캐시의 write-back과 같은 아이디어.
   dirty bit으로 "캐시에만 있고 원본에 안 반영된" 항목 추적.
```

```python
# write-back 의사 코드 (간단화)
write_queue = Queue()

def write_user(user_id, data):
    redis.hset(f"user:{user_id}", mapping=data)
    redis.sadd("dirty:users", user_id)
    write_queue.put(user_id)
    # 즉시 반환

# 백그라운드 워커
def flush_worker():
    while True:
        batch = collect_batch(write_queue, size=100, timeout=1.0)
        with db.transaction():
            for user_id in batch:
                data = redis.hgetall(f"user:{user_id}")
                db.upsert("users", user_id, data)
                redis.srem("dirty:users", user_id)
```

### 패턴 4: Write-Around — 캐시 우회 쓰기

```
        App ─── write ───→  DB  (캐시 우회)
        
        App ─── read ────→ Cache
                              │ miss
                              ↓
                             DB
                              │
                              ↓
                            Cache (read 시점에 채움)

흐름:
  write 흐름:
    1) 앱이 직접 DB에 쓰기
    2) 캐시는 *건드리지 않음*
    
  read 흐름:
    1) cache-aside/read-through와 동일
    2) 캐시 미스 시 DB에서 로드 + 캐시 채움

→ "쓰기만 하고 한동안 안 읽힐" 데이터에 적합.
   캐시 오염(cache pollution)을 방지한다.
   예: 로그, 이벤트 스트림, 한 번 쓰면 며칠 후 분석에서만 읽히는 데이터
```

```python
# write-around 의사 코드
def log_event(event_id, payload):
    db.insert("events", event_id, payload)
    # 캐시 건드리지 않음
    # 90%의 이벤트는 다시 안 읽힐 것이므로 캐시 슬롯을 낭비하지 않음

def get_event(event_id):
    cached = redis.get(f"event:{event_id}")
    if cached:
        return cached
    event = db.query("SELECT ... WHERE id = ?", event_id)
    if event:
        redis.setex(f"event:{event_id}", 60, event)
    return event
```

---

## 🔬 레이어 가로지르기

### 같은 4가지 패턴이 모든 캐시 레이어에서 반복된다

| 레이어 | cache-aside | read-through | write-back | write-around |
|--------|-------------|--------------|-----------|--------------|
| **CPU L1/L2/L3** | × (하드웨어가 자동) | ✓ (load 시 자동 fill) | ✓ (MESI Modified) | ✓ (non-temporal store, `movnt`) |
| **OS Page Cache** | × (커널이 자동) | ✓ (mmap, read) | ✓ (writeback dirty pages) | ✓ (`O_DIRECT`로 우회) |
| **DB Buffer Pool** | × (DBMS가 자동) | ✓ (page fault → 디스크) | ✓ (dirty page + WAL) | ✓ (bulk insert는 BP 우회 옵션) |
| **Redis** | ✓ (앱 코드가 명시) | ✓ (Spring/Caffeine 패턴) | ✓ (background flush 패턴) | ✓ (write 우회 명시 가능) |
| **HTTP/CDN** | △ (앱이 invalidate) | ✓ (CDN이 origin fetch) | × (보통 안 함) | ✓ (POST/PUT은 캐시 우회) |
| **React useMemo** | × (Hook이 자동) | ✓ (deps 변경 시 재계산) | × (해당 없음) | × (해당 없음) |

→ CPU/OS/DB는 *하드웨어/커널/DBMS가 자동*으로 패턴을 결정한다.
   Redis와 앱 캐시는 *우리가 명시적으로 선택*한다.
   HTTP/CDN은 *프로토콜과 헤더로* 패턴이 결정된다.

### 결정 트리 — 어느 패턴을 고를까

```
START
  │
  ├─ 워크로드의 읽기:쓰기 비율?
  │   │
  │   ├─ 읽기 >>> 쓰기 (예: 99:1)
  │   │   └─ cache-aside 또는 read-through
  │   │      └─ 코드를 캐시 라이브러리에 위임할 수 있나?
  │   │          ├─ Yes → read-through (코드 깔끔)
  │   │          └─ No  → cache-aside (유연)
  │   │
  │   ├─ 쓰기가 많고 한동안 안 읽힘 (예: 로그, 이벤트)
  │   │   └─ write-around
  │   │
  │   └─ 쓰기 처리량이 critical (예: 게임 score, IoT 텔레메트리)
  │       └─ write-back (단, 내구성 트레이드 수용 가능해야)
  │
  ├─ 일관성 요구?
  │   │
  │   ├─ Strong consistency 필요
  │   │   └─ write-through 또는 cache-aside + DB-tx-tied invalidation
  │   │
  │   └─ Eventual consistency OK
  │       └─ cache-aside + TTL
  │
  └─ 데이터 크기와 캐시 메모리 비율?
      │
      └─ 큰 데이터 일부만 read → write-around로 캐시 오염 방지
```

### 패턴 × 4문제 격자

| 패턴 | ① 지역성 (무엇을) | ② 축출 | ③ 쓰기 정책 | ④ 무효화 |
|------|------------------|--------|------------|----------|
| **cache-aside** | 앱이 결정 (어떤 키를 캐싱) | LRU/LFU/TTL | 앱이 명시 delete/set | 앱 책임 (TTL+event) |
| **read-through** | loader가 반환하는 모든 값 | 라이브러리 정책 | write-through 결합 일반적 | 라이브러리 + TTL |
| **write-back** | 자주 쓰는 키 | LRU + dirty 우선 보존 | 캐시 → 큐 → 비동기 DB | 캐시가 진실의 원천 |
| **write-around** | 읽힐 가능성 높은 값만 | 일반 LRU | DB만 (캐시 우회) | TTL 만으로 충분 |

---

## 💻 실험으로 확인하기

### 실험 1: cache-aside의 미스 페널티 측정 (Python + Redis)

```python
# bench_aside.py
import time
import random
import redis
import sqlite3
import statistics

r = redis.Redis()
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE products (id INTEGER PRIMARY KEY, name TEXT, price REAL)")
db.executemany("INSERT INTO products VALUES (?, ?, ?)",
               [(i, f"prod{i}", random.uniform(10, 1000)) for i in range(10_000)])

def get_product_aside(pid):
    key = f"prod:{pid}"
    cached = r.get(key)
    if cached:
        return cached
    cur = db.execute("SELECT name, price FROM products WHERE id = ?", (pid,))
    row = cur.fetchone()
    if row:
        r.setex(key, 60, f"{row[0]}|{row[1]}")
    return row

# 워크로드: Zipf 분포 (긴 꼬리)
def zipf_sample(n, alpha=1.2):
    return random.choices(range(n), weights=[1/(i+1)**alpha for i in range(n)])[0]

r.flushdb()
hit_lat, miss_lat = [], []
for i in range(50_000):
    pid = zipf_sample(10_000)
    t0 = time.perf_counter()
    cached = r.get(f"prod:{pid}")
    get_product_aside(pid)
    elapsed = (time.perf_counter() - t0) * 1e6  # μs
    (hit_lat if cached else miss_lat).append(elapsed)

print(f"hits={len(hit_lat)} miss={len(miss_lat)}")
print(f"hit p50={statistics.median(hit_lat):.1f}μs p99={statistics.quantiles(hit_lat, n=100)[98]:.1f}μs")
print(f"miss p50={statistics.median(miss_lat):.1f}μs p99={statistics.quantiles(miss_lat, n=100)[98]:.1f}μs")
```

### 실험 2: read-through with Spring Cache (간단화 JVM)

```java
// 의사 코드: Spring + Caffeine read-through
@Service
public class ProductService {
    @Cacheable(cacheNames = "products", key = "#id")
    public Product get(Long id) {
        // 미스 시에만 호출됨 — 캐시 라이브러리가 결과를 자동으로 캐시
        return repo.findById(id);
    }
    
    @CachePut(cacheNames = "products", key = "#p.id")  // write-through 결합
    public Product update(Product p) {
        return repo.save(p);
    }
    
    @CacheEvict(cacheNames = "products", key = "#id")  // 명시적 invalidation
    public void delete(Long id) {
        repo.deleteById(id);
    }
}
```

### 실험 3: write-back의 처리량 (Python)

```python
# write-back vs write-through 처리량 비교
import time, threading, queue
from collections import defaultdict

write_queue = queue.Queue()
cache = {}
db_writes = 0
lock = threading.Lock()

def db_write_real(k, v):
    global db_writes
    time.sleep(0.005)  # 5ms 모사 (DB 쓰기 비용)
    with lock:
        db_writes += 1

# write-through
def wt_write(k, v):
    cache[k] = v
    db_write_real(k, v)

# write-back
def wb_write(k, v):
    cache[k] = v
    write_queue.put((k, v))

def wb_worker():
    while True:
        batch = {}
        try:
            k, v = write_queue.get(timeout=0.5)
            batch[k] = v
            for _ in range(99):
                try: 
                    k, v = write_queue.get_nowait()
                    batch[k] = v
                except queue.Empty: break
        except queue.Empty:
            continue
        # 배치로 100개 한 번에 (5ms 1회)
        time.sleep(0.005)
        with lock:
            global db_writes
            db_writes += len(batch)

threading.Thread(target=wb_worker, daemon=True).start()

# 벤치
def bench(write_fn, n=5000):
    global db_writes
    db_writes = 0
    t0 = time.perf_counter()
    for i in range(n):
        write_fn(f"k{i}", f"v{i}")
    elapsed = time.perf_counter() - t0
    return elapsed, db_writes

wt_t, _ = bench(wt_write)
print(f"write-through: {wt_t:.2f}s, {5000/wt_t:.0f} writes/s")
time.sleep(2)  # write-back 큐 비우기 대기
wb_t, _ = bench(wb_write)
print(f"write-back:    {wb_t:.2f}s, {5000/wb_t:.0f} writes/s")

# 예상 출력:
# write-through: 25.0s,  200 writes/s
# write-back:     0.05s, 100000 writes/s
# → ~500배 처리량, 단 백그라운드 미반영 데이터는 캐시 죽으면 손실
```

### 실험 4: write-around로 캐시 오염 방지

```python
# 시나리오: 1만 개의 새 이벤트가 쓰임. 그중 100개만 곧 다시 읽힘.
# write-through 사용 시 캐시 1만 슬롯이 안 읽히는 값으로 채워짐
# → 히트율 폭락 (다른 핫 키들이 축출됨)

# write-around로 변경:
def log_event_wa(eid, payload):
    db.insert("events", eid, payload)
    # 캐시 안 건드림 → 캐시는 핫 키만 보존

# 히트율 비교: 같은 워크로드
# write-through: 일주일 이동평균 히트율 60% → 35% 추락
# write-around : 안정적 75% 유지
```

---

## 📊 측정

### 패턴별 메트릭 — 무엇을 봐야 하나

```
cache-aside
  중요 지표: 히트율, 미스 시 평균 지연, 무효화 미스(stale read) 비율
  관찰 도구: redis-cli INFO stats (hits/misses)
            앱 로그에 cache.hit/cache.miss 카운터

read-through
  중요 지표: loader 호출 빈도, loader 평균 지연, 캐시 가득참 비율
  관찰 도구: Caffeine stats (Cache.stats() → hitRate, loadCount, loadFailureRate)

write-back
  중요 지표: dirty 키 개수, flush 큐 길이, 평균 flush 지연, 손실된 쓰기
  관찰 도구: Prometheus gauge for queue depth, alert on lag
            DB INSERT rate vs 캐시 SET rate 차이

write-around
  중요 지표: 캐시 오염도 (자주 안 읽히는 키의 비율), 히트율 변동성
  관찰 도구: 키별 hit count 분포, "write only" 키 비율
```

### Redis로 패턴별 동작 확인

```bash
# 캐시 메트릭
redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses|evicted_keys'
# keyspace_hits:1238472
# keyspace_misses:32109
# evicted_keys:1029   ← 축출량으로 캐시 오염 추적

# write-back용 dirty 세트
redis-cli SCARD dirty:users    # 큐에 쌓인 미반영 쓰기 개수
redis-cli MONITOR              # 실시간 명령 로그로 패턴 확인 (개발용)

# 히트율 계산
HITS=$(redis-cli INFO stats | awk -F: '/keyspace_hits/{gsub("\r",""); print $2}')
MISS=$(redis-cli INFO stats | awk -F: '/keyspace_misses/{gsub("\r",""); print $2}')
echo "hit ratio = $(bc <<< "scale=4; $HITS/($HITS+$MISS)")"
```

---

## 🤔 트레이드오프

```
cache-aside
  ✅ 가장 단순 — 캐시는 그냥 KV 저장소
  ✅ 캐시가 죽어도 앱은 동작 (DB로 fallback)
  ✅ 유연 — 키마다 다른 TTL/패턴
  ❌ 캐시 로직이 앱 곳곳에 흩어짐 (boilerplate)
  ❌ thundering herd 위험 (Ch7-02 참조)
  ❌ 무효화 누락 시 stale data 영구화

read-through
  ✅ 앱 코드 깔끔 (loader만 등록)
  ✅ 라이브러리가 미스 처리, 락, refresh 일괄 관리
  ❌ 라이브러리에 종속 (마이그레이션 어려움)
  ❌ 캐시 죽으면 loader 폭주 가능 (라이브러리 설정에 의존)
  ❌ 디버깅 시 호출 경로 추적이 라이브러리 내부로 들어감

write-back
  ✅ 쓰기 처리량 극대 (배치 + 비동기)
  ✅ 쓰기 지연 ↓ (앱은 캐시 응답만 받음)
  ❌ 캐시 장애 시 미반영 쓰기 손실
  ❌ 일관성: 캐시가 진실, DB는 *대기 중인 버전*
  ❌ 복잡 — flush 큐, retry, dead-letter, 모니터링

write-around
  ✅ 캐시 오염 방지 (안 읽힐 데이터로 슬롯 안 채움)
  ✅ 단순 — 쓰기 경로에서 캐시 무시
  ❌ 직후 read는 항상 미스 (write 직후 다시 읽는 패턴이 흔하면 부적합)
  ❌ 쓰기 후 일관성 보장 어려움 (TTL 만료 전 다른 클라이언트가 stale 읽음)
```

### 패턴 조합

```
실전에서는 한 패턴만 쓰지 않는다. 보통 조합:

  read 흐름: read-through (또는 cache-aside)
  write 흐름: write-through 또는 write-around
  
  예: Spring @Cacheable(read-through) + @CachePut(write-through)
      → 읽기는 미스 시 자동, 쓰기는 캐시도 같이 갱신
  
  예: cache-aside + 무효화 이벤트
      → 앱이 캐시 읽고, DB 트랜잭션 커밋 후 Kafka로 invalidation 이벤트
      → 다른 노드의 캐시도 무효화

  예: write-back + WAL
      → 캐시에 쓰고 즉시 WAL(Write-Ahead Log)에도 기록
      → 내구성 확보하면서 쓰기 응답은 빠름
```

---

## 📌 핵심 정리

```
4가지 패턴 = 두 축의 조합
  
  read 미스 처리 누가?  | write 어떻게 반영?
  ──────────────────────┼────────────────────
  앱이 직접 (aside)     │ 즉시 (through)
  라이브러리가 (through)│ 나중에 (back)
                         │ 우회 (around)

cache-aside  : 앱 직접 + 명시 갱신/무효화  — 가장 흔함, 유연, boilerplate
read-through : 라이브러리 + (보통 through) — 코드 깔끔, 라이브러리 종속
write-back   : 캐시에 쓰고 비동기 반영      — 처리량 극대, 내구성 트레이드
write-around : 쓰기는 우회                  — 캐시 오염 방지, write-then-read에 부적합

선택 기준
  읽기 비율 ↑ → cache-aside / read-through
  쓰기 처리량 critical → write-back (단, durability 수용)
  쓰기 후 한동안 안 읽힘 → write-around
  강 일관성 필요 → write-through + 명시 invalidation
  코드 단순 우선 → read-through (라이브러리 위임)

레이어별 자연 선택
  CPU 캐시     : write-back + MESI (자동)
  OS Page Cache: write-back + writeback 데몬 (자동)
  InnoDB BP    : write-back + WAL (자동)
  Redis        : 우리가 패턴 선택
  HTTP/CDN     : read-through (CDN이 origin fetch), write는 우회
  React useMemo: read-through (deps 변경 시 재계산)

4문제 격자에서의 위치
  ① 지역성  : 어느 패턴이든 동일하게 다룸 (워크로드 의존)
  ② 축출    : 어느 패턴이든 LRU/LFU
  ③ 쓰기    : ← 패턴이 결정 (through/back/around)
  ④ 무효화  : 패턴별로 자연스럽게 답 (TTL vs event)
```

---

## 🤔 생각해볼 문제

**Q1.** 한 서비스가 `cache-aside`로 Redis를 사용 중인데, "DB 업데이트 직후 캐시도 갱신"하는 코드를 작성했다. `db.update(...); redis.set(...)` 순서. 어떤 동시성 시나리오에서 stale data가 영구화될 수 있는가? 어떻게 고치는가?

**Q2.** 게임 서버가 초당 100만 건의 score 업데이트를 받는다. 매번 DB로 가면 죽는다. `write-back`을 선택했다. 캐시(Redis) 장애 시 *얼마나 많은 데이터*가 손실되는지를 결정하는 파라미터는 무엇이고, 손실을 어떻게 줄일 수 있는가?

**Q3.** "Spring `@Cacheable`로 read-through만 쓰면 충분하다"는 주장에 대해 반박하라. 어떤 경우 cache-aside로 *내려가야* 하는가?

> 💡 **해설**
>
> **Q1.** Thread A: `db.update(x=1)` → 잠시 멈춤. Thread B: `db.update(x=2)` → `redis.set(x=2)`. Thread A: `redis.set(x=1)`. 결과: DB는 x=2, 캐시는 x=1 — *영구히* stale. 추가로 TTL이 길면 영원히 못 고친다. 해결책 (강한 순서):
> ① `redis.delete(...)` 만 사용하고 `set`은 안 함. 다음 read 미스에서 자연스럽게 최신 값으로 채워짐. 두 delete는 같은 결과 → race 없음.
> ② 또는 update 시 `WATCH`/version으로 CAS: `if cached_version < new_version: set`.
> ③ 또는 invalidation을 트랜잭션 outbox + Kafka로 분리 (eventual consistency 보장).
> 핵심: write 후 *set이 아니라 delete*가 cache-aside의 정석이다. set은 race를 만든다.
>
> **Q2.** 손실 크기 = `flush 간격 × 쓰기 율 + 큐에 쌓인 미처리 분량`. 보통 1초 flush + 100만 writes/sec = 최악 100만 쓰기 손실. 줄이는 방법:
> ① flush 간격 짧게 (1초 → 100ms) — 단 DB 부하 증가
> ② Redis AOF + `appendfsync everysec`로 메모리 외 디스크에도 기록 → 캐시 노드 재기동 시 복구
> ③ 클러스터 + replication으로 한 노드 죽어도 replica가 인계
> ④ 정말 critical한 데이터는 *동시에 WAL에도 기록* (write-back + WAL 결합) — CPU/DB가 하는 방식
> ⑤ score처럼 "최종 값만 중요"하면 매 쓰기마다 incremental 대신 *최종 값을 주기적으로 스냅샷*하는 변형
> 실전: AOF everysec + replica + 10초 flush로 손실 < 10초 × 100만 = 1천만 → 1%.
>
> **Q3.** `@Cacheable`은 강력하지만 다음 경우 한계:
> ① **조건부 캐싱** — 결과가 null이거나 특정 상태면 캐시 안 하고 싶을 때 `condition`/`unless` SpEL 표현이 복잡해진다. cache-aside면 그냥 if문.
> ② **다중 키 캐싱** — 한 호출이 여러 키를 set 해야 할 때 (e.g., user + user's friends). cache-aside면 명시적으로 여러 키 set.
> ③ **트랜잭션 경계 제어** — DB 트랜잭션 커밋 *후*에만 캐시 업데이트하고 싶을 때 `TransactionSynchronizationManager`를 끼우는 것보다 cache-aside의 명시 호출이 더 명료.
> ④ **부분 갱신/델타** — Redis `HINCRBY` 같은 원자 연산을 쓰고 싶을 때 `@Cacheable`로는 불가능.
> ⑤ **퍼포먼스 튜닝** — 캐시 키 직렬화, 압축, batched MGET 같은 최적화가 필요할 때 라이브러리 추상화가 방해.
> 결론: 90%는 read-through로 충분하지만, 10%의 "이상한 케이스"는 cache-aside가 필요하다. 한 코드베이스에서 둘을 *섞어서* 쓰는 것이 정답.

---

<div align="center">

**[다음: Cache Stampede ➡️](./02-cache-stampede.md)**

</div>
