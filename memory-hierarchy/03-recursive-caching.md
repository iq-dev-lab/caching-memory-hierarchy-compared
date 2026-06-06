# 계층 간 재귀 캐싱 — 각 층이 바로 아래를 캐싱하는 동형의 구조

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "useMemo ← Redis ← DB Buffer Pool ← OS Page Cache ← SSD"라는 표현의 정확한 의미는?
- 각 층이 "바로 아래 층을 캐싱"한다는 동형(isomorphism)의 본질은 무엇인가?
- 전체 히트율 = 각 층 히트율의 *어떤* 관계인가? (곱? 합? 누적?)
- 한 층의 히트율 향상이 *어느 층의 부하*에 영향을 주는가?
- 재귀의 *깊이*가 늘어날수록 어떤 새로운 문제(일관성, 무효화 전파)가 생기는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 층의 캐시로는 부족하다

```
가정: CPU L1 캐시만 있고 L2/L3/Page Cache/Buffer Pool/Redis/CDN이 없다면
  L1 히트 95%, L1 미스시 DRAM 100ns + SSD 100µs + DB 200µs + 네트워크 50ms
  
  요청 한 번의 평균 지연:
    100ns × 0.95 + 50ms × 0.05 = 2.5 ms
  
  L1 추가 후 95%면 아주 좋은 수치 같지만, 5% 미스가 *전부 50ms*를 만나면
  평균 2.5ms로, 거의 비용을 다 치름.

해결책: 한 층이 아니라 *여러 층의 캐시*를 *재귀적으로* 쌓는다
  요청 → L1 → L2 → L3 → DRAM → Page Cache → Buffer Pool → DB → SSD
  
  각 층의 미스가 다음 층의 *히트로 가로채진다*.
```

```
재귀 캐싱의 구조 (한 그림):

  CPU 코어
    ↓
  ┌─────────┐  hit → 1 ns
  │  L1     │
  └─────────┘  miss ↓
  ┌─────────┐  hit → 4 ns
  │  L2     │
  └─────────┘  miss ↓
  ┌─────────┐  hit → 15 ns
  │  L3     │
  └─────────┘  miss ↓
  ┌─────────┐  hit → 100 ns
  │  DRAM   │
  └─────────┘  miss ↓ (페이지 폴트)
  ┌──────────────┐  hit → 200 ns (이미 DRAM)
  │  Page Cache  │
  └──────────────┘  miss ↓
  ┌──────────────┐  hit → 100 µs
  │  SSD         │
  └──────────────┘
  
  → DB라면 그 위에 Buffer Pool, 그 위에 Redis, 그 위에 CDN, 그 위에 useMemo
```

### 같은 구조가 어플리케이션 스택 위에서도 반복

```
브라우저 → React 컴포넌트
    ↓
  ┌──────────────┐  hit → 0 (메모이즈된 값 반환)
  │  useMemo     │
  └──────────────┘  miss ↓ (의존성 바뀜)
  ┌──────────────┐  hit → ~10ms (CDN edge)
  │  CDN cache   │
  └──────────────┘  miss ↓
  ┌──────────────┐  hit → ~50ms (Origin app)
  │  HTTP server │
  └──────────────┘  miss ↓ (앱이 처리 시작)
  ┌──────────────┐  hit → ~500µs (인메모리)
  │  Redis cache │
  └──────────────┘  miss ↓
  ┌──────────────┐  hit → ~50µs (DRAM)
  │  DB Buffer P │
  └──────────────┘  miss ↓
  ┌──────────────┐  hit → ~100µs (Page Cache)
  │  OS PageCache│
  └──────────────┘  miss ↓
  ┌──────────────┐
  │  SSD         │
  └──────────────┘
  
  → 7층 재귀. 각 층이 자기 아래 층의 *지연 + 미스 비용*을 흡수.
```

---

## 😱 잘못된 이해

### Before: 각 층은 독립적이다

```
❌ 잘못된 이해
"Redis 캐시는 DB와 독립. Buffer Pool은 OS와 독립."

✅ 실제
각 층은 *바로 아래 층을 캐싱*한다.
  - Redis는 DB의 결과를 캐싱
  - Buffer Pool은 SSD 페이지를 캐싱
  - Page Cache는 SSD 블록을 캐싱
  - L3는 DRAM을 캐싱
  - L2는 L3를 캐싱
  - L1은 L2를 캐싱

→ 캐시는 *위 ↔ 아래 관계*가 있는 *재귀적 구조*.
→ 한 층의 히트 비율 변화는 그 아래 층의 *부하*에 직접 영향.
```

### Before: 전체 히트율은 각 층 히트율의 합

```
❌ 잘못된 이해
"L1 90% + L2 80% + L3 70% = 합치면 거의 100%"

✅ 실제
잘못된 산식. 정확한 식:

  P(시스템 미스) = P(L1 miss) × P(L2 miss | L1 miss) × P(L3 miss | L2 miss) × ...

  P(L1 miss) = 10%
  P(L2 miss | L1 miss) = 50%  ← L1을 못 찾은 것 중에 L2도 못 찾을 확률
  P(L3 miss | L2 miss) = 30%

  P(시스템 미스) = 0.10 × 0.50 × 0.30 = 0.015 = 1.5%
  P(시스템 히트) = 98.5%

→ "조건부 확률의 곱"이지 단순 합산이 아님.
→ 위층 히트율이 높으면 아래층은 *남은 미스만* 받음.
```

### Before: 캐시 층 추가는 항상 좋다

```
❌ 잘못된 이해
"캐시 한 층 더 끼우면 무조건 빨라진다"

✅ 실제
재귀의 *깊이*가 늘어나면 새로운 비용:
  - 일관성 비용: 한 번의 무효화가 N층을 전파해야 함
  - 메모리 비용: 같은 데이터가 *여러 층에 동시*로 존재
  - 디버깅 비용: 어느 층의 캐시가 stale한지 추적 어려움
  - cold start: 시스템 재시작 시 N층 모두 워밍업 필요
  - cache stampede: 만료 순간 *동시에 여러 층*이 미스를 던짐

→ 깊이의 trade-off가 있고, 보통 3~5층이 한계.
```

---

## ✨ 올바른 이해와 패턴

### After: 재귀의 정의 — 동형(isomorphism)

```
캐시 한 층의 정의:
  cache_layer(L) = (fast_storage_L, slower_storage_(L+1))
  
  L의 데이터 = 사용자가 요청한 데이터의 *부분 집합 (워킹 셋)*
  L+1의 데이터 = L의 슈퍼셋
  
  R(query) = if hit_in(L) then L[query]
             else { x = R_(L+1)(query); L[query] = x; return x }   ← 재귀

→ 각 층은 *바로 아래 층에 대한 lazy memoization*
→ 동형: 같은 함수 시그니처를 N층 쌓으면 cache hierarchy가 됨
```

### After: 전체 히트율의 정확한 공식

```
각 층의 *조건부 미스 확률*:
  p_L = P(layer L에서 miss | layer L까지 도달)

전체 히트율 (어디서든 히트):
  hit_total = 1 - (p_1 × p_2 × ... × p_N)

평균 지연 (AMAT):
  AMAT = h_1 + p_1 × (h_2 + p_2 × (h_3 + p_3 × ... × h_origin))
  
  h_i = layer i의 hit time
  p_i = layer i의 조건부 miss 비율

예시: L1 / L2 / Redis / DB / SSD 5층
  h_1 = 1 ns,    p_1 = 5%
  h_2 = 4 ns,    p_2 = 50%   (L1 miss 중 절반은 L2도 miss)
  h_3 = 500 µs,  p_3 = 1%    (전혀 다른 차원)
  h_4 = 50 µs,   p_4 = 10%
  h_5 = 100 µs,  p_5 = 0%    (원본)

  AMAT = 1 + 0.05 × (4 + 0.5 × (500_000 + 0.01 × (50 + 0.1 × 100_000)))
       = 1 + 0.05 × (4 + 0.5 × 500_500)
       ≈ 1 + 0.05 × 250_254
       ≈ 12,514 ns ≈ 12.5 µs
       
  Redis의 5% 미스가 평균을 거의 다 결정.
```

### After: 한 층의 부하 = 위층의 *미스 누적*

```
L1에 도달하는 트래픽 = 100 % (전부)
L2에 도달하는 트래픽 = p_1 = 5 %
L3에 도달하는 트래픽 = p_1 × p_2 = 2.5 %
DRAM에 도달하는 트래픽 = p_1 × p_2 × p_3 = 0.75 %
SSD에 도달하는 트래픽 = ... = 0.075 %

→ 위층 히트율을 1% 올리면 아래층 *전체 트래픽*이 줄어듦
→ "DB 부하 줄이려면 Redis 히트율 1% 올려라" 라는 흔한 처방의 정량 근거
→ Redis의 99% → 99.5% 변화가 DB 부하 절반으로 줄임 (1% → 0.5%)
```

---

## 🔬 레이어 가로지르기 — 7층 재귀의 한 표

### CPU 코어 ~ React useMemo까지 한 줄로

```
| 층 | 캐시명          | 캐싱 대상           | 히트 시간    | 미스 시간     | 일반 히트율  |
|----|----------------|---------------------|-------------|--------------|-------------|
| 1  | Register       | (직접)              | 0.3 ns      | -            | -           |
| 2  | L1 d-cache     | L2의 핫 라인         | 1 ns        | 4 ns         | 95%         |
| 3  | L2 cache       | L3의 핫 라인         | 4 ns        | 15 ns        | 70-90%      |
| 4  | L3 cache       | DRAM의 핫 라인       | 15 ns       | 100 ns       | 50-80%      |
| 5  | TLB            | Page Table 엔트리   | <1 ns       | 50 ns        | 99%+        |
| 6  | DRAM           | (직접 — RAM이 캐시x) | 100 ns      | -            | -           |
| 7  | Page Cache     | SSD 블록             | 100 ns      | 100 µs       | 90-99%      |
| 8  | Buffer Pool    | SSD 페이지(테이블)   | 100 ns      | 100 µs       | 95-99%      |
| 9  | App in-mem     | Redis/DB 결과       | 100 ns      | 500 µs       | 80-95%      |
| 10 | Redis          | DB 쿼리 결과         | 500 µs      | 50 ms        | 95-99.9%    |
| 11 | HTTP origin    | DB 응답              | ~10 ms      | 100+ ms      | -           |
| 12 | CDN edge       | Origin 응답          | 10-30 ms    | 100-300 ms   | 80-95%      |
| 13 | Browser cache  | CDN 응답             | 0 ms        | 100 ms+      | 30-70%      |
| 14 | useMemo        | 함수 호출 결과       | 0 (참조)    | (재계산)     | 가변         |
```

### 한 사용자 요청이 7층을 어떻게 *통과*하는가

```
시나리오: 사용자가 React 앱에서 "프로필" 버튼 클릭

[Browser]
  useMemo(() => formatUser(user), [user.id])
  ├─ user.id 같음 → 캐시된 값 반환 (0 µs)
  └─ user.id 바뀜 ↓

[Network]
  GET /api/user/42
  Browser memory cache?
  ├─ Hit → 0 µs (즉시)
  └─ Miss ↓
  
[CDN]
  edge.cdn.com → 도쿄 PoP
  cache hit?
  ├─ Hit → 5 ms (한국 ↔ 도쿄)
  └─ Miss ↓
  
[Origin app]
  Express server in NYC
  Redis cache for user:42?
  ├─ Hit → 0.5 ms (Redis GET)
  └─ Miss ↓
  
[DB]
  MySQL: SELECT * FROM users WHERE id=42
  Buffer Pool hit?
  ├─ Hit → 50 µs (BP는 DRAM)
  └─ Miss ↓
  
[OS]
  pread(fd, page_id)
  Page Cache hit?
  ├─ Hit → 1 µs (이미 DRAM에 있던 페이지)
  └─ Miss ↓
  
[SSD]
  NVMe → 100 µs

총 시간: 모두 hit이면 5 ms (CDN 한 번)
       전부 miss면 100 + 50 + 5 + 0.05 + 0.001 ms ≈ 155 ms

→ 30배 차이. 한 사용자 한 클릭의 *주관적 빠름*이 여기서 결정.
```

### 같은 데이터의 *다른 표현*이 각 층에 존재

```
한 사용자 user:42의 데이터:

  SSD       : 페이지 16KB (다른 사용자 데이터와 함께)
  Page Cache: 페이지 16KB (DRAM 복사)
  Buffer Pool: 16KB 페이지 (B+Tree 노드의 일부)
  Redis     : { "id":42, "name":"...", "email":"..." } 500B
  App app-mem: User 객체 400B (역직렬화)
  HTTP body : JSON 600B
  CDN cache : gzip 압축 JSON 400B
  Browser   : JSON 600B (decompressed)
  useMemo   : { displayName, avatar } 50B (formatUser 결과)

→ 같은 user:42가 9가지 형태로 시스템 안에 *동시에* 존재
→ 한 번의 update가 9곳에 *전파 또는 무효화*되어야 함
→ 이게 "캐시 무효화가 어렵다"의 정체 (Chapter 6)
→ 깊이 N의 재귀 캐싱은 N² 가까운 일관성 채널을 만듦
```

---

## 💻 실험으로 확인하기

### 실험 1: 7층을 통과시키며 시간 측정

```bash
# 모든 캐시를 cold로 (실험 환경에서만)
echo 3 | sudo tee /proc/sys/vm/drop_caches  # OS Page Cache
mysql -e "FLUSH TABLES;"                      # Buffer Pool (효과 제한)
redis-cli FLUSHDB                             # Redis
curl -X PURGE https://cdn.com/api/user/42     # CDN (가능한 경우)

# 1차 요청 — 모든 캐시 miss
time curl https://cdn.com/api/user/42
# real 0m0.158s   ← 158ms

# 2차 요청 — 모든 캐시 hit
time curl https://cdn.com/api/user/42
# real 0m0.012s   ← 12ms (CDN edge에서)

# 3차 요청 (다른 사용자) — CDN miss, Redis hit
time curl https://cdn.com/api/user/43
# real 0m0.062s   ← 62ms (origin까지 가지만 Redis hit)

# 4차 요청 (또 새 사용자, Redis 비움) — Redis miss, Buffer Pool hit
redis-cli DEL user:44
time curl https://cdn.com/api/user/44
# real 0m0.078s   ← 78ms
```

### 실험 2: 각 층의 히트율을 *동시* 측정

```bash
# 동시 측정 스크립트
# 같은 워크로드(100 사용자 random hits)를 보낸 후:

# CDN
curl -sI https://cdn.com/api/users | grep -E 'X-Cache|Age'
# X-Cache: HIT
# Age: 3601

# Redis
redis-cli INFO stats | grep -E 'hits|misses'
# keyspace_hits: 8421
# keyspace_misses: 79
# → hit rate 99.1%

# MySQL Buffer Pool
mysql -e "
SELECT pool_reads, pool_read_requests,
       1 - pool_reads/pool_read_requests AS hit_rate
FROM information_schema.innodb_buffer_pool_stats;
"
# pool_reads: 421
# pool_read_requests: 84210
# hit_rate: 0.9950   (99.5%)

# OS Page Cache
cat /proc/vmstat | grep -E 'pgfault|pgmajfault'
# pgfault 1842341
# pgmajfault 421       ← major fault 비율 0.02%

# CPU (해당 프로세스)
perf stat -e LLC-loads,LLC-load-misses -p <pid>
# LLC-load-misses: 0.5%
```

### 실험 3: 한 층의 변화가 아래층에 미치는 영향

```bash
# 시나리오: Redis 히트율 99% → 95% 떨어졌을 때 DB 부하 변화

# 1) Baseline: Redis 99% hit
# 워크로드 1000 req/s
# DB queries: 10 q/s

# 2) Redis 만료/maxmemory 조정으로 hit rate를 95%로
redis-cli CONFIG SET maxmemory 256mb   # 일부 키 evict 발생

# 3) 같은 워크로드 재실행
# DB queries: 50 q/s   ← 5배 증가!

# 95% → 99%의 차이가 DB 부하 5배 차이
# DB CPU 사용률: 10% → 50%
# DB connection pool: 안정 → 포화 위험
```

### 실험 4: useMemo부터 DB까지의 *재귀 트레이싱*

```typescript
// React 컴포넌트
const userDisplay = useMemo(
  () => formatUser(user),
  [user.id]
);
console.log('useMemo cache:', userCache.has(user.id));

// HTTP fetch
const res = await fetch(`/api/user/${id}`);
console.log('From cache:', res.headers.get('age') !== '0');

// 서버 측 미들웨어
app.get('/api/user/:id', async (req, res) => {
  const cached = await redis.get(`user:${req.params.id}`);
  if (cached) {
    res.setHeader('X-Layer', 'redis-hit');
    return res.json(JSON.parse(cached));
  }
  const row = await db.query('SELECT * FROM users WHERE id = ?', [req.params.id]);
  res.setHeader('X-Layer', 'db-hit');
  res.json(row);
});

// 결과 헤더로 어느 층에서 응답했는지 가시화
// X-Layer: redis-hit
// X-Layer: db-hit
// X-Cache: HIT/MISS  (CDN)
// Age: 3601           (얼마나 오래된 캐시인지)
```

---

## 📊 측정 — 7층 재귀의 정량 분석

### 일반적인 웹 서비스의 층별 트래픽 분포

```
요청 1,000,000개를 보냈을 때 각 층이 받는 트래픽:

층            | 도달 트래픽 | 자체 히트율 | 자체 처리 시간 (평균)
─────────────────────────────────────────────────────────────────
useMemo       | 1,000,000 |   60%      | 0       (참조만)
Browser cache |   400,000 |   70%      | 0.1 ms
CDN edge      |   120,000 |   85%      | 15 ms
HTTP origin   |    18,000 |     -      | 50 ms (앱 처리)
Redis         |    18,000 |   95%      | 0.5 ms
DB BP         |       900 |   99%      | 50 µs
OS Page Cache |         9 |   95%      | 1 µs
SSD           |       0.45|     -      | 100 µs

→ 1M 요청 중 SSD에 도달하는 게 0.45번 (반올림 0번도 가능)
→ 재귀의 효과: 1M 요청이 SSD에는 거의 0번
→ 각 층이 *바로 위 층의 미스만* 받기 때문
```

### 한 층의 *히트율 1% 향상*이 전체에 미치는 영향

```
Baseline: 모든 층의 히트율 합쳐 평균 응답 20ms

Redis 95% → 96% (1% 향상)
  → DB 도달 트래픽 5% → 4% (20% 감소)
  → DB CPU 사용률 -20%
  → 평균 응답 20ms → 19.2ms (소폭 향상)
  → 그러나 *p99*는 크게 개선 (DB 포화 회피)

CDN 85% → 86% (1% 향상)
  → Origin 도달 15% → 14% (6.7% 감소)
  → Origin CPU/네트워크 -6.7%
  → 평균 응답: CDN 응답이 빠르므로 *모두* 평균 1ms 향상
  → 전체적으로 가장 큰 효과

→ "어느 층의 히트율을 올려야 하나"의 답:
  *바로 아래 층의 미스 비용이 가장 큰 곳*
  보통 CDN과 Redis가 가장 임팩트.
```

### 재귀 깊이의 trade-off

```
캐시 층 수 | 평균 지연 | 일관성 채널 | 메모리 중복 | 운영 난이도
─────────────────────────────────────────────────────────────
1층 (DB만) | 100 ms   | 1          | 1x          | 낮음
2층 (+Redis) | 5 ms   | 2          | 1.5x        | 보통
3층 (+CDN)  | 1.5 ms  | 3          | 2x          | 높음
4층 (+Browser) | 0.5ms| 6          | 2.5x        | 매우 높음
5층 (+useMemo) | 0.1ms| 10         | 3x          | 극도로 높음

→ 지연 효과는 *log scale*로 줄지만
→ 일관성 채널은 *제곱*에 가깝게 늘어남
→ 보통 3~4층이 ROI 정점
```

---

## 🤔 트레이드오프

```
재귀 캐싱의 이점:
  ✅ 평균 지연이 자릿수 단위로 감소
  ✅ 백엔드 부하가 자릿수 단위로 감소
  ✅ 비용이 큰 자원(DB, 네트워크) 보호
  ✅ 장애 시 부분적 fallback 가능 (한 층 죽어도 위 층이 응답)

재귀 캐싱의 비용:
  ❌ 일관성 채널 N개 (한 무효화가 N층 전파)
  ❌ 메모리 중복 — 같은 데이터가 여러 형태로 N층에
  ❌ Cold start — 시스템 재시작 시 *전 층* 워밍업 필요
  ❌ 한 층의 stale 데이터가 *아래*까지 stale로 전파될 수도
  ❌ 디버깅 — "지금 보이는 값이 어느 층에서 왔는지" 추적 어려움

깊이를 결정하는 휴리스틱:
  - 지연 격차가 큰 곳에 우선 캐시 (CDN, Redis 강력 추천)
  - 한 층 추가의 *지연 절감* vs *일관성 비용* 저울질
  - 워킹 셋이 *작은 핫셋*에 fit하지 않으면 캐시 무용
  - 무효화가 자주 일어나는 데이터는 캐싱 *피함*

언제 깊이를 *줄여야* 하나:
  - 데이터가 매우 자주 변함 (캐시 hit율 낮고 stale 확률 큼)
  - 일관성 요구 강함 (재고, 가격, 권한)
  - 운영 인력 제한 (디버깅 비용 감당 불가)

언제 깊이를 *늘려야* 하나:
  - 정적 콘텐츠 (이미지, JS, CSS) → CDN + Browser cache 필수
  - 인기 데이터 분포가 Zipf (소수가 다수 요청 차지)
  - 백엔드가 비싼 비용 (LLM 추론, 복잡 쿼리)
```

---

## 📌 핵심 정리

```
재귀의 동형(isomorphism)
  cache(L) = (fast_L, slow_(L+1))
  cache(L+1) = (fast_(L+1), slow_(L+2))
  → 같은 패턴이 N번 겹쳐 메모리 계층을 형성

전체 히트율의 정확한 산식
  hit_total = 1 - p_1 × p_2 × ... × p_N
  (각 p_i는 *조건부* 미스 확률)

평균 접근 시간 (AMAT) 일반화
  AMAT = h_1 + p_1 × (h_2 + p_2 × (... + p_(N-1) × h_N))
  → 한 층의 영향력은 *그 위층의 누적 미스 확률*에 비례

각 층의 트래픽
  layer_L의 트래픽 = p_1 × p_2 × ... × p_(L-1) × 원본_트래픽
  → 위 층 히트율 향상이 *아래 층 부하*를 자릿수 단위로 감소

7층 재귀의 예
  CPU L1 → L2 → L3 → DRAM → Page Cache → BP → Redis → CDN → Browser → useMemo
  같은 데이터가 *각자 다른 표현*으로 N층에 동시 존재

재귀의 *비용*
  - 일관성 채널 N개
  - 메모리 중복 N배
  - cold start N층 워밍업
  - 디버깅 N층 추적

휴리스틱
  - 지연 격차 큰 곳 우선 캐시
  - 깊이 3~4가 보통 ROI 정점
  - 무효화 자주 일어나는 데이터는 캐시 회피
  - 정적 콘텐츠 + 정적 분포 데이터는 깊이 늘려도 안전

이 챕터의 한 줄
  메모리 계층은 우연이 아닌 *재귀의 강제*
  6자릿수 격차가 → 워킹 셋이 → 재귀 캐싱을 만든다

다음 챕터 예고
  04 → 같은 지표(히트율)를 6레이어에서 동시 측정하는 명령어 모음
  05 → "느린 저장소 앞의 작은 빠른 저장소" — 모든 캐시의 한 줄 그림
```

---

## 🤔 생각해볼 문제

**Q1.** "Redis 히트율을 99% → 99.5%로 0.5% 올렸다"와 "CDN 히트율을 85% → 85.5%로 0.5% 올렸다" 중 어느 쪽이 *전체 시스템*에 더 큰 영향을 주는가? AMAT 공식과 트래픽 분포 양 측면에서 정량 추정하라.

**Q2.** 7층의 재귀 캐싱이 있는 시스템에서 한 사용자가 *방금 비밀번호를 바꿨다*. 이 변경이 다음 로그인에서 *즉시* 반영되려면 어떤 층들에 무엇을 해야 하나? 각 층의 무효화 *시간 비용*을 추정하라.

**Q3.** "캐시 한 층 더 추가" 결정을 할 때, 단순 지연 절감만 보면 항상 이긴다. 그러나 *실제 운영* 관점에서 한 층 추가의 *비-지연 비용* 4가지를 들고, 그중 어느 것이 가장 자주 *후회의 원인*이 되는가?

> 💡 **해설**
>
> **Q1.** 두 케이스 모두 "한 층의 자체 히트율 0.5% 향상"이지만 영향이 매우 다르다. Redis 99% → 99.5%: Redis에 도달하는 트래픽이 (CDN miss + Browser miss) ≈ 18% × 5%(useMemo+Browser combined) ≈ 0.9%라 가정. 0.5% 히트율 향상은 미스 비율 1% → 0.5%의 50% 감소. DB 도달 트래픽이 (0.18% × 1%) → (0.18% × 0.5%) = 0.00009%로 절반. *DB 부하 자체는 50% 줄어들지만 전체 트래픽의 0.0009%인 매우 작은 절댓값*. 평균 지연 영향: 50ms × 0.5% × 50% × ... ≈ 0.13ms 절감. CDN 85% → 85.5%: CDN 미스가 15% → 14.5%로 약 3.3% 감소. *origin app 도달 트래픽 3.3% 감소*. origin 처리가 평균 50ms이고 거기 도달하는 트래픽이 1M req의 15만 → 14.5만 → 5000 req 줄어듦. 평균 응답 = 0.15 × 50ms → 0.145 × 50ms = 7.5 → 7.25ms, 즉 0.25ms 절감. CDN 쪽이 약 *2배 더 임팩트*. 일반적으로 트래픽이 더 많이 통과하는 *위쪽 층*의 히트율 향상이 더 큰 절댓값 효과. 하지만 Redis 0.5% 향상이 DB *피크 부하*를 덜어주는 *p99/안정성* 측면에서는 더 중요할 수도. 즉 "평균 지연"은 CDN, "백엔드 보호"는 Redis가 우위. 답은 KPI에 따라 다르다.
>
> **Q2.** 비밀번호 변경 즉시 반영 (강한 일관성) 요구. 각 층의 무효화: (1) DB — UPDATE users SET password_hash = ... WHERE id=42. 트랜잭션 커밋 즉시 반영. *시간: 5~50ms* (디스크 fsync 포함). (2) DB Buffer Pool — UPDATE가 dirty page를 만듦, MVCC 통해 새 버전 즉시 가시. *비용: 무료* (DB가 자동 처리). (3) OS Page Cache — DB가 fsync로 디스크 동기화. *비용: ms 단위, 이미 위에 포함*. (4) Redis — 명시적 `DEL user:42` 또는 `SET user:42 <new>` 필요. 트랜잭션 commit 직후 application 미들웨어가 실행해야 함. *시간: ~1ms (Redis WAN이면 ~50ms)*. (5) Application in-memory cache — 노드 N대마다 캐시가 분리됨. 다른 노드에 무효화 알려야 함 — 보통 Redis pub/sub로 broadcast. *시간: 수십 ms (네트워크 latency × 노드 수)*. (6) HTTP/CDN — 비밀번호 변경 응답은 `Cache-Control: no-store`로 보통 캐싱 안 되어 있어야 정상. 하지만 사용자 *프로필 페이지*가 캐싱돼 있다면 CDN PURGE 필요. *시간: 수 분 (CDN 전세계 edge 전파)*. (7) Browser cache — 클라이언트에 무효화 명령 못 보냄. `Cache-Control: max-age=0, must-revalidate` 또는 ETag로 매번 확인 시키는 게 답. (8) useMemo — 컴포넌트 의존성 배열에 `[user.passwordVersion]`을 두면 변경 시 재계산. 의존성이 정확해야 함. 결론: 비밀번호 같은 보안 데이터는 *애초에 캐싱하지 말거나*, 캐싱 시 *짧은 TTL + revalidation*. 강한 일관성 + 깊은 재귀는 양립이 거의 불가능. 보통 답은 "비밀번호 관련 데이터는 캐싱 layer를 우회(write-through-bust 또는 no-cache)".
>
> **Q3.** 네 가지 비-지연 비용: (1) *일관성 비용* — 한 무효화가 N층 전파. 한 곳을 빠뜨리면 stale 데이터로 사용자 혼란. (2) *메모리 비용* — 같은 데이터가 여러 표현으로 중복 저장. 운영 비용 N배. (3) *cold start 비용* — 시스템 재시작/배포 후 캐시가 비어 *원본 트래픽 폭발*. Thundering herd. (4) *디버깅 비용* — "이 값이 왜 이렇지?"의 답이 *어느 층의 캐시가 stale한가*를 N층 모두 점검해야 함. 가장 자주 후회의 원인이 되는 건 (4) *디버깅 비용*이다. 다른 셋은 *설계 시점*에 대략 예측되지만, 디버깅 비용은 *운영 사고 시점*에 누적된다. "고객은 신상품을 보고 있다는데 서버에는 신상품이 있고 캐시에도 있는데 왜 사용자에겐 구상품?" → CDN, Edge worker, Browser cache, Service Worker, localStorage, useState, useMemo의 어느 한 곳이 stale. 7층을 모두 새벽 3시에 grep으로 추적하는 *멘탈 비용*이 막대하고, 한 번 사고 후엔 "다시는 깊이 추가하지 말자"는 *조직적 트라우마*가 생긴다. 그래서 흔히 회사들이 *N층까지 쌓아놓고 절반을 도로 걷어낸다*. 깊이를 더하기 전에 "이 캐시의 stale 사고가 났을 때 어떻게 디버깅할 것인가"의 운영 시나리오를 먼저 그려야 한다.

---

<div align="center">

**[⬅️ 이전: 워킹 셋](./02-working-set.md)** | **[다음: 측정 ➡️](./04-measurement.md)**

</div>
