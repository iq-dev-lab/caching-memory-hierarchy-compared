# 부정 캐싱 — "없음"을 캐싱하는 기술

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 왜 *없는 값*을 캐싱해야 하는가? 캐시는 "있는 것을 빠르게"가 본업 아니었나?
- DNS NXDOMAIN, CDN 404, 앱의 null 캐싱이 모두 같은 패턴인 이유는?
- "없음 캐시"가 만든 *진짜로 생긴 데이터를 안 보이게 하는* 일관성 사고는 어떻게 일어나는가?
- Bloom filter는 negative lookup을 어떻게 가속하며, false positive는 어떤 의미인가?
- TTL 짧게 잡기 vs 이벤트 기반 무효화 — 부정 캐시에서 둘은 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 미스 검색이 *가장 비싸다*

```
시나리오: 회원 ID 조회 API
  존재하는 ID: 50ms로 DB에서 가져옴, 캐시에 저장 → 다음번 0.5ms
  존재하지 않는 ID: 50ms로 DB가 "없음" 응답 → 캐시 저장 안 함 → *매번 50ms*

공격자/봇 시나리오:
  존재하지 않는 ID로 초당 10,000번 요청
  → 모두 DB 조회 → DB CPU 100% → 서비스 다운

핵심 통찰:
  "값이 있다 → 캐시에 저장"만 한다면
  *없는 값에 대한 검색은 캐시 효과 0*
  → 미스 검색이 *항상 가장 비싸다*
  → "있음"보다 "없음"이 더 자주 비싼 경우가 흔하다
```

### 더 일반적인 동기 — 모든 레이어에서

```
DNS:
  존재하지 않는 도메인(NXDOMAIN) 조회
  매번 root → TLD → authoritative까지 거슬러 올라감
  → DNS 캐시가 NXDOMAIN을 캐싱 (RFC 2308, "Negative Caching of DNS Queries")

CDN:
  404 응답을 캐싱하지 않으면
  매 404 요청이 origin server까지 도달
  공격자가 랜덤 URL로 폭주 → origin 다운
  → CDN이 404를 짧은 TTL로 캐싱

데이터베이스:
  쿼리 결과가 빈 set인 경우
  매번 인덱스 풀스캔 또는 풀스캔
  → 앱이 "쿼리 결과 = empty" 자체를 캐시

검색 엔진:
  "yagasdf123" 같은 무의미한 검색어
  매번 전체 인덱스 탐색
  → "결과 없음" 자체를 캐시 + Bloom filter로 사전 차단
```

### 4문제와의 연결

```
부정 캐싱은 ① 지역성을 *확장*한다.
  
  ① 지역성: "있는 것"만 캐싱 → "없는 것"도 캐싱
            = 캐시할 대상의 범위를 넓힘
  ② 축출:   negative cache는 보통 짧은 TTL → 자연스레 축출
  ③ 쓰기:   대상 데이터가 *생성*되면 negative 캐시를 무효화해야 함
  ④ 무효화: ← 부정 캐시의 *가장 큰 위험*
            "없음"이 캐시된 사이 데이터가 *생겼는데*
            캐시는 여전히 "없음"을 반환 → 진짜 데이터가 안 보임
```

---

## 😱 잘못된 이해 (❌/✅)

### Before: "없는 걸 캐싱한다고? 캐시는 있는 걸 빠르게 하는 거잖아"

```python
# ❌ 잘못된 이해
def get_user(uid):
    cached = redis.get(f"user:{uid}")
    if cached: return json.loads(cached)
    user = db.query(...)
    if user:
        redis.setex(f"user:{uid}", 300, json.dumps(user))
    return user  # 없으면 None 반환, 캐시는 안 함
```

```python
# ✅ 실제
# "없는 걸 다음에 또 물어보면 DB 또 가는가?"
# 답이 "예"라면 negative 캐싱이 필요하다.
# 캐시의 정의 = "비싼 계산 결과의 재사용"
# 검색 결과가 빈 set이라는 *사실*도 비싼 계산 결과다.

def get_user(uid):
    cached = redis.get(f"user:{uid}")
    if cached:
        return None if cached == b"NULL" else json.loads(cached)
    user = db.query(...)
    if user:
        redis.setex(f"user:{uid}", 300, json.dumps(user))
    else:
        redis.setex(f"user:{uid}", 60, "NULL")  # 짧은 TTL로 negative 캐싱
    return user
```

### Before: "negative 캐시도 TTL 길게 잡으면 효율 ↑"

```python
# ❌ 위험한 처방
redis.setex(f"user:{uid}", 3600, "NULL")  # 1시간

# 시나리오:
# t=0    : user 12345 미존재 → "NULL" 캐싱 1시간
# t=100  : 관리자가 user 12345를 생성 (DB INSERT)
# t=200  : 클라이언트가 user 12345 조회 → 캐시에서 "NULL" 반환
# t=500  : 다른 클라이언트도 — 모두 "없음"으로 봄
# t=3600 : 캐시 만료. 그제야 실제로 존재함을 발견
# → "이 사용자는 정말 존재하는데 시스템이 못 본다"는 1시간짜리 버그
```

### Before: "그럼 negative 캐싱은 쓰지 말자"

```python
# ❌ 과잉 반응
# "스테일이 위험하니 안 쓴다"

# ✅ 실제:
# negative 캐싱은 *DDoS 방어 + DB 보호*의 핵심
# 안 쓰면 한 번에 모든 미스 트래픽이 DB로 감
# → 쓰되 *짧은 TTL* + *이벤트 무효화* + *Bloom filter*로 안전하게
```

### Before: "Bloom filter는 마법이다 — false negative 없음"

```python
# ❌ 자주 헷갈리는 보장 방향
# "Bloom filter가 '없음'이라 하면 정말 없는 것"

# ✅ 실제:
# Bloom filter의 보장:
#   - "있음"이라 하면 → *실제로 있을 수도, 없을 수도* (false positive 가능)
#   - "없음"이라 하면 → *확실히 없음* (false negative 없음)
# 
# 따라서 Bloom filter는 "이건 확실히 없으니 DB 조회 자체를 건너뛰자"에 사용
# 반대 방향(있다고 하면 그대로 캐시 반환)으로 쓰면 위험
```

---

## ✨ 올바른 이해와 패턴

### 패턴 1: null 캐싱 with 짧은 TTL

```python
# 원칙:
#   "없음"도 캐싱한다.
#   단 TTL은 "있음"보다 *훨씬 짧게* (예: 1/10).
#   그래야 생성된 데이터가 빨리 보인다.

POSITIVE_TTL = 300  # 5분
NEGATIVE_TTL = 30   # 30초 ← 짧게

def get_user(uid):
    raw = redis.get(f"user:{uid}")
    if raw == b"\x00NULL":
        return None  # negative 히트
    if raw:
        return json.loads(raw)  # positive 히트
    
    user = db.query("SELECT * FROM users WHERE id = ?", uid)
    if user:
        redis.setex(f"user:{uid}", POSITIVE_TTL, json.dumps(user))
    else:
        redis.setex(f"user:{uid}", NEGATIVE_TTL, b"\x00NULL")
    return user
```

### 패턴 2: 이벤트 기반 무효화 결합

```python
# 데이터가 *생성될 때* 명시적으로 negative 캐시 삭제

def create_user(uid, data):
    db.insert("users", uid, data)
    redis.delete(f"user:{uid}")  # negative 캐시(있다면) 제거
    # 또는 즉시 positive 값으로 덮어쓰기:
    # redis.setex(f"user:{uid}", POSITIVE_TTL, json.dumps(data))

# 시나리오 (수정 후):
# t=0    : user 12345 미존재 → negative 캐싱 60초
# t=100  : create_user(12345) → redis.delete 자동 호출
# t=200  : 다른 클라이언트 조회 → 캐시 미스 → DB → positive 값 반환 ✓
```

### 패턴 3: Bloom filter — 사전 차단

```python
# Bloom filter로 "확실히 없는" 요청은 DB까지 가지도 않음

from pybloom_live import BloomFilter

# 부팅 시 모든 user_id를 Bloom filter에 적재
bf = BloomFilter(capacity=10_000_000, error_rate=0.01)
for row in db.query("SELECT id FROM users"):
    bf.add(row.id)

def get_user_with_bloom(uid):
    if uid not in bf:
        # 확실히 없음 → DB 조회 skip
        return None
    
    cached = redis.get(f"user:{uid}")
    if cached:
        return None if cached == b"\x00NULL" else json.loads(cached)
    
    user = db.query(...)
    if user:
        redis.setex(f"user:{uid}", POSITIVE_TTL, json.dumps(user))
    else:
        # Bloom filter의 false positive에 의한 미스
        redis.setex(f"user:{uid}", NEGATIVE_TTL, b"\x00NULL")
    return user

# 효과:
#   존재하지 않는 ID 폭주 (DDoS) → Bloom filter에서 90~99% 차단
#   DB 보호 + Redis 슬롯도 절약
#   
# 단:
#   새 user 생성 시 bf.add(uid)도 함께 (코드 일관성 관리 필요)
#   Bloom filter는 삭제 어려움 (count-min sketch 같은 변형 필요)
```

### 패턴 4: Tombstone — 삭제된 데이터의 negative 마커

```python
# 삭제(delete)에 의한 None과 처음부터 없는 None을 구분할 필요가 있을 때
# Tombstone 패턴으로 삭제 사실 자체를 캐싱

TOMBSTONE = b"\x00DELETED"

def delete_user(uid):
    db.delete("users", uid)
    redis.setex(f"user:{uid}", DELETION_TTL, TOMBSTONE)

def get_user(uid):
    cached = redis.get(f"user:{uid}")
    if cached == TOMBSTONE:
        raise UserDeletedError(uid)
    if cached == b"\x00NULL":
        return None
    if cached:
        return json.loads(cached)
    ...

# 이벤트 소싱이나 distributed systems에서 흔함
# 삭제 → 다른 노드의 cached value를 "삭제됨"으로 알려 stale read 방지
```

---

## 🔬 레이어 가로지르기

### 부정 캐싱이 모든 레이어에 나타난다

| 레이어 | "없음"의 형태 | 캐싱 방법 | 위험 |
|--------|-------------|-----------|------|
| **CPU 캐시** | branch not taken | branch predictor의 *not taken* 학습 | mispredict → pipeline flush |
| **OS Page Cache** | sparse file의 hole | hole page를 zero page에 매핑 | hole 위치 쓰기 시 무효화 |
| **DB Buffer Pool** | empty query result | 일부 DB는 query plan은 캐시, result 미캐시 | plan 무효화 (스키마 변경) |
| **Redis** | key not found | 앱이 명시적으로 NULL/sentinel 저장 | 데이터 생성 시 invalidate 누락 |
| **HTTP/CDN** | 404 응답 | `Cache-Control: max-age=N`로 404 캐싱 | 리소스 등록 후에도 404 캐시 |
| **DNS** | NXDOMAIN | RFC 2308, 권위 서버의 SOA minimum TTL 사용 | 도메인 등록 직후 NXDOMAIN 캐시 |
| **검색 엔진** | "no results" | Elasticsearch shard request cache | 인덱싱 직후에도 "no results" |
| **앱 (React)** | API의 404 | SWR의 fallback, React Query placeholderData | 새 데이터 fetch 누락 |

### 동일한 사고 — *진짜로 생긴 데이터가 안 보임*

```
DNS NXDOMAIN 캐싱 사고:
  도메인 등록 직전 "example.com 없음" 응답을 캐시 (TTL 3600)
  등록 후 클라이언트가 조회 → 캐시에서 NXDOMAIN 반환
  → 1시간 동안 "도메인이 존재하지 않음" 오해
  RFC 2308: SOA minimum TTL을 *최대 3시간*으로 권장

CDN 404 캐싱 사고:
  새 페이지 배포 *전에* 누군가가 URL 조회 → 404 캐시 (TTL 1시간)
  배포 후 첫 1시간 동안 모든 사용자가 404를 봄
  해결: deploy 직후 CDN purge, 또는 404 TTL 매우 짧게 (~60초)

앱 negative cache 사고:
  user_id=42 미존재 → "NULL" 캐시 1시간
  관리자 user 42 생성 → invalidation 누락
  1시간 동안 user 42 로그인 불가
  해결: 짧은 TTL + create 시 명시적 invalidation + Bloom filter
```

### 같은 4가지 처방의 매핑

| 처방 | CPU | OS | Redis | HTTP/CDN | DNS |
|------|-----|----|----|----------|-----|
| 짧은 TTL | branch predictor age | dirty page age | NEGATIVE_TTL | `max-age=60` | SOA minimum |
| 이벤트 무효화 | branch predictor reset | mmap remap | redis.delete on create | CDN purge | DNS UPDATE / NOTIFY |
| 사전 차단 (Bloom 등) | branch hint | none | Bloom filter | edge rules | DNS allowlist |
| Tombstone | none | sparse marker | TOMBSTONE | 410 Gone | NXDOMAIN with SOA |

---

## 💻 실험으로 확인하기

### 실험 1: negative 캐싱 효과 측정

```python
import redis, time, random, statistics, sqlite3

r = redis.Redis()
db = sqlite3.connect(":memory:")
db.execute("CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT)")
db.executemany("INSERT INTO users VALUES (?, ?)",
               [(i, f"user{i}") for i in range(1000)])

DB_LATENCY = 0.005  # 5ms 모사

def db_query(uid):
    time.sleep(DB_LATENCY)
    cur = db.execute("SELECT name FROM users WHERE id = ?", (uid,))
    return cur.fetchone()

# 워크로드: 90%는 존재하지 않는 ID, 10%는 존재 (DDoS 시뮬레이션)
def workload():
    if random.random() < 0.9:
        return random.randint(10_000, 100_000)  # 미존재
    return random.randint(0, 999)               # 존재

# (A) negative 캐싱 없음
def naive_get(uid):
    raw = r.get(f"u:{uid}")
    if raw: return raw
    row = db_query(uid)
    if row:
        r.setex(f"u:{uid}", 300, row[0])
    return row

# (B) negative 캐싱 있음
def negative_get(uid):
    raw = r.get(f"u:{uid}")
    if raw == b"NIL": return None
    if raw: return raw
    row = db_query(uid)
    if row:
        r.setex(f"u:{uid}", 300, row[0])
    else:
        r.setex(f"u:{uid}", 30, b"NIL")
    return row

def bench(fn, n=5000):
    r.flushdb()
    lats = []
    db_count = 0
    for _ in range(n):
        uid = workload()
        before = time.perf_counter()
        fn(uid)
        lats.append((time.perf_counter() - before) * 1000)
    return statistics.median(lats), statistics.quantiles(lats, n=100)[98]

p50_n, p99_n = bench(naive_get)
p50_g, p99_g = bench(negative_get)
print(f"naive    : p50={p50_n:.2f}ms p99={p99_n:.2f}ms")
print(f"negative : p50={p50_g:.2f}ms p99={p99_g:.2f}ms")

# 예상:
# naive    : p50=5.0ms p99=5.5ms   ← 90% 미존재 → 매번 DB
# negative : p50=0.2ms p99=5.0ms   ← 첫 미스만 DB, 이후 negative 히트
```

### 실험 2: Bloom filter로 사전 차단

```python
from pybloom_live import BloomFilter

bf = BloomFilter(capacity=1500, error_rate=0.01)
for i in range(1000):
    bf.add(i)

db_calls = 0
def get_with_bloom(uid):
    global db_calls
    if uid not in bf:
        return None  # 확실히 없음
    db_calls += 1
    row = db_query(uid)
    return row

# 1만 미존재 ID 폭주
for _ in range(10_000):
    uid = random.randint(10_000, 100_000)
    get_with_bloom(uid)

print(f"DB calls for 10000 missing-ID requests: {db_calls}")
# 예상: ~100 (1% false positive rate)
# 즉 99%의 미존재 트래픽이 DB에 도달하기 전에 차단됨
```

### 실험 3: 이벤트 무효화 누락 사고 재현

```python
# 시나리오: TTL은 1시간, 누군가 미리 조회 → negative 캐시
# 그 사이 데이터 생성 → invalidate 누락 → 1시간 동안 stale

r.flushdb()
negative_get(99999)  # 미존재 → NIL 캐시
# (관리자가 user 99999를 DB에 INSERT)
db.execute("INSERT INTO users VALUES (?, ?)", (99999, "newuser"))
# negative 캐시는 그대로 → 조회는 여전히 None
print(negative_get(99999))  # None (캐시에서)
# → 사고

# 수정: 데이터 생성 시 캐시 무효화 호출 추가
def create_user(uid, name):
    db.execute("INSERT INTO users VALUES (?, ?)", (uid, name))
    r.delete(f"u:{uid}")  # ← 핵심
```

### 실험 4: HTTP/CDN 404 캐싱 — curl로 확인

```bash
# nginx로 404 응답에 짧은 TTL
# /etc/nginx/conf.d/site.conf:
#   error_page 404 /404.html;
#   location = /404.html { 
#       internal;
#       add_header Cache-Control "max-age=60";  # 짧게
#   }

curl -I http://localhost/missing
# HTTP/1.1 404 Not Found
# Cache-Control: max-age=60
# → CDN/브라우저가 60초간 캐싱
# → 100만 요청 폭주해도 origin엔 60초당 1회만 도달

# 비교 (TTL 1시간):
#   배포 후 1시간 동안 사용자가 404 캐시를 봄
#   사고 가능성 ↑

# 모범: 60초~300초 + deploy hook으로 CDN purge
```

### 실험 5: DNS negative caching — dig으로 확인

```bash
# NXDOMAIN 응답의 캐시 만료 (SOA minimum TTL이 결정)
dig +trace nonexistent12345.com

# 응답 마지막에:
#   ;; AUTHORITY SECTION:
#   com.    900   IN  SOA  a.gtld-servers.net. ...  900
#                                                   ↑
#                                          minimum TTL = 900초

# 즉 NXDOMAIN 응답을 resolver는 900초간 캐시
# 도메인 등록해도 15분 동안은 NXDOMAIN으로 보일 수 있음
# → DNS provider들이 SOA minimum을 60~900초로 짧게 잡는 이유
```

---

## 📊 측정

### 무엇을 봐야 하나

```
부정 캐시 효과 지표:
  - 전체 캐시 미스율 (negative 캐싱 도입으로 ↓)
  - 원본 (DB/origin) QPS (negative 캐싱 도입으로 ↓)
  - 스토리지에서 negative 키의 비율 (너무 많으면 메모리 낭비)
  - negative TTL 만료 직후의 DB QPS spike

negative 캐시 사고 신호:
  - "데이터 생성했는데 안 보인다"는 사용자 보고
  - 캐시 키와 DB의 *존재/부재* 일관성 검증 결과 불일치
  - 데이터 생성 직후 ~30초간 negative 히트율 비정상 ↑
```

### Redis로 negative 비율 측정

```bash
# negative 마커가 sentinel 값이라면 패턴 매칭으로 카운트
redis-cli --scan --pattern 'u:*' | wc -l   # 전체 user 키
redis-cli EVAL "
  local n=0
  local keys = redis.call('KEYS','u:*')
  for i,k in ipairs(keys) do
    if redis.call('GET',k)=='NIL' then n=n+1 end
  end
  return n
" 0  # negative 비율

# 더 좋은 방법: negative만 다른 namespace로
#   positive: u:{id}
#   negative: nu:{id}
# → SCAN으로 쉽게 분리 관찰

# negative 가시화
redis-cli INFO keyspace
# db0: keys=120000,expires=120000,avg_ttl=180000  
# → avg_ttl이 짧다면 negative가 많을 가능성
```

### CDN 404 캐싱 — log 분석

```bash
# Nginx access log
awk '$9==404' access.log | wc -l           # 404 응답 수
awk '$9==404 {print $7}' access.log | sort | uniq -c | sort -rn | head
# → 가장 많이 요청된 404 URL → negative 캐싱 효과 추정

# CDN provider 대시보드:
#   - 404 response cache hit ratio
#   - 404 TTL 분포
```

---

## 🤔 트레이드오프

```
짧은 TTL
  ✅ 데이터 생성 후 빨리 반영
  ✅ 사고 시 자가 치유 (TTL 끝나면 다음 fetch에서 정정)
  ❌ TTL 만료 시 stampede 위험 (Ch7-02)
  ❌ negative 히트율 ↓ (DB 보호 효과 ↓)

긴 TTL
  ✅ negative 히트율 ↑, DB 부하 ↓
  ❌ 데이터 생성 직후 stale 윈도우 김
  ❌ 사고 시 수동 invalidate 필수

이벤트 기반 무효화
  ✅ 데이터 생성/삭제 즉시 반영
  ❌ 모든 생성 경로에 invalidate 호출 필요 (코드 분산)
  ❌ 무효화 메시지 손실 시 영원히 stale

Bloom filter
  ✅ 매우 효율적 (10M 항목에 12MB)
  ✅ 미존재 트래픽의 99% 차단
  ❌ 삭제가 어려움 (counted Bloom 필요)
  ❌ false positive에 의한 의도하지 않은 부정 캐시 채움
  ❌ 부팅 시 적재 비용

Tombstone
  ✅ 삭제 사실 자체를 의미 있는 응답으로
  ✅ 분산 시스템에서 "stale read" 방지
  ❌ 메모리 차지 (정리해야 함)
  ❌ "삭제됨" vs "원래 없음" 구분이 도메인 의미를 침범
```

---

## 📌 핵심 정리

```
부정 캐싱이란
  "없음/empty/404/NXDOMAIN" 자체를 캐싱
  ① 지역성의 확장 — 캐싱 대상에 "없음"도 포함
  
왜 필요한가
  미스 검색이 가장 비싸다
  공격자/봇이 미존재 ID로 폭주 → DB DDoS
  negative 캐싱이 없으면 매 요청이 원본으로

가장 큰 위험
  데이터가 *생겼는데* 캐시는 "없음"을 반환 → 진짜 데이터가 안 보임
  ④ 무효화 누락 사고
  사용자에겐 "방금 만든 데이터가 안 보입니다" — 가장 혼란스러운 버그

세 가지 핵심 처방
  ① 짧은 TTL (positive의 1/10)
  ② 데이터 생성 시 명시적 invalidate
  ③ Bloom filter로 사전 차단

레이어별 발현
  DNS:  NXDOMAIN + SOA minimum TTL (RFC 2308)
  HTTP/CDN: 404를 Cache-Control로 짧게
  DB:   "결과 없음" 자체를 앱이 캐시
  Redis: NULL sentinel + 짧은 TTL
  CPU:  branch predictor의 not-taken (자동)
  검색: shard request cache의 empty result

조합이 정답
  Bloom filter (사전 차단) + 짧은 TTL (사고 자가 치유) + 이벤트 무효화 (즉시 반영)
  세 가지를 *함께* 써야 안전하면서 효율적

4문제 격자
  ① 지역성  : "없음"도 캐싱 (대상 확장)
  ② 축출    : 짧은 TTL로 자연 축출
  ③ 쓰기    : write 시 자체 negative 캐시 invalidate
  ④ 무효화  : ← 가장 큰 위험. 데이터 생성 누락 시 영구 stale
```

---

## 🤔 생각해볼 문제

**Q1.** 어떤 서비스가 `user:{id}` 키에 미존재 시 `"NIL"` (TTL 1시간)을 저장한다. 신규 가입 직후 1시간 동안 본인이 로그인 불가한 사고가 났다. 가입 코드 어디에 무엇을 추가해야 하나? 그 추가가 *항상 안전한가*? 다중 노드/분산 캐시 환경에서 어떤 추가 문제가?

**Q2.** Bloom filter는 "있다"고 하면 *false positive 가능*, "없다"고 하면 *확실히 없음*이다. 이 비대칭이 negative 캐싱에서 어떻게 *안전한 방향*으로 작용하는가? 만약 보장이 반대였다면 Bloom filter를 negative 캐싱에 쓸 수 있을까?

**Q3.** DNS의 negative caching은 SOA의 minimum TTL을 사용한다. 도메인 등록 직후 사용자가 즉시 접속 가능하게 하려면 SOA minimum을 매우 짧게 잡으면 된다. 그렇다면 *왜* RFC와 대부분의 운영자는 SOA minimum을 60초~3600초로 권장하는가? "짧을수록 좋다"가 왜 틀린가?

> 💡 **해설**
>
> **Q1.** 가입 코드:
> ```python
> def create_user(uid, data):
>     db.insert("users", uid, data)
>     redis.delete(f"user:{uid}")
> ```
> 그러나 *항상 안전하지 않다*. 동시성 문제: Thread A: `db.insert`. Thread B(다른 요청): `get_user(uid)` → 캐시 미스 → DB 조회... 이 시점에 A의 insert가 아직 커밋 안 됐을 수 있음 → B는 "NIL" 캐시. Thread A: `redis.delete(...)`. 그러나 B가 *delete 후에* 다시 "NIL" 캐시를 set할 수도 있음 (race). 분산 환경의 추가 문제: ① Redis 클러스터 노드 간 invalidation 전파 지연 — 노드 A에서 delete 했지만 다른 노드의 클라이언트는 여전히 stale. ② 클라이언트 사이드 로컬 캐시 (Caffeine + Redis 2계층) — Redis 무효화는 됐지만 로컬 in-memory 캐시는 여전히 stale. ③ delete 메시지가 네트워크 손실. 해결: (a) `SET NX`로 미존재 캐시를 *최초 1회만* 저장하고 race 시 덮어쓰지 않게 함. (b) write 후 read는 *primary*로 라우팅 (read-your-write). (c) Redis Pub/Sub 또는 client-side caching invalidation (Redis 6 `CLIENT TRACKING`)으로 로컬 캐시도 즉시 무효화. (d) DB outbox + Kafka로 cross-node invalidation 메시지의 *at-least-once* 보장.
>
> **Q2.** Bloom filter의 보장 방향: "없다"고 하면 확실히 없다는 의미는 *완전한 사전 차단*을 가능하게 한다. Bloom filter가 "없음"이라 하면 DB 조회 자체를 skip해도 안전 — *진짜 데이터를 못 보는 사고가 없음*. 반대로 "있다"고 하면 false positive 가능이지만, 이때는 그냥 *기존 negative 캐싱 흐름*으로 빠져서 DB 조회 후 캐시 → 다음번 negative 히트. 즉 false positive는 *비효율*일 뿐 정확성 손상 아님. 만약 보장이 반대라면 ("있다"는 확실, "없다"는 false negative 가능)? — Bloom filter가 "없다"고 해도 *실제로 있을 수 있음* → 사전 차단 시 진짜 데이터를 못 보게 됨. 이건 사고. 따라서 그 보장 방향이라면 Bloom filter를 negative 차단에 쓸 수 없고, "있다"고 한 항목만 캐시 조회 — 즉 *positive 차단*에 써야 한다. 핵심: Bloom filter의 비대칭이 *우리가 negative 캐싱에서 보호하고 싶은 방향*(데이터 누락 방지)과 맞아떨어진다.
>
> **Q3.** 짧은 SOA minimum의 비용:
> ① **인터넷 전체의 부하** — 모든 resolver가 짧은 TTL에 맞춰 더 자주 권위 서버를 polling. 권위 DNS 인프라 부하 폭증. 글로벌 공공재인 DNS에서 이는 비합력적 (negative externality).
> ② **DDoS 증폭** — 공격자가 미존재 도메인에 NXDOMAIN을 폭주시키면, 짧은 TTL은 그 부하를 권위 서버로 직접 전달. 긴 TTL은 resolver가 흡수.
> ③ **분산 일관성** — 전 세계 수십만 resolver가 캐시. 짧은 TTL은 각 resolver의 캐시 lifecycle이 짧아 메모리 압박 ↑. 또 cache-warming 효과 ↓.
> ④ **NXDOMAIN의 의미** — "이 도메인 존재 안 함"은 *통제 가능한 상태 변경*보다 *영구적 진실*인 경우가 많음. 무작위로 만들어진 도메인은 *영원히* 존재 안 함. 그걸 60초마다 다시 묻는 건 낭비.
> 따라서 적절한 균형: 일반 production은 SOA minimum 300~900초. 새 도메인 등록 *직전*에만 minimum을 60초로 임시 낮춤. 또는 dynamic DNS provider는 minimum 60초를 default로 (활성 변경 빈도가 높으므로). 즉 SOA minimum은 *도메인의 변경 빈도와 운영 트레이드오프*에 따라 결정되는 *정책 결정*이지, 짧을수록 좋은 단순 지표 아니다.

---

<div align="center">

**[⬅️ 이전: Cache Stampede](./02-cache-stampede.md)** | **[다음: 메트릭 ➡️](./04-metrics.md)**

</div>
