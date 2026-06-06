# TTL vs 이벤트 기반 — 시간을 믿을 것인가, 통지를 믿을 것인가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시를 1분 동안 유지하라(TTL=60s)"는 정책의 *진짜 비용*은 무엇인가?
- 이벤트 기반 무효화가 "정확"하다고 말하는데, 어디서 그 정확성이 깨지는가?
- TTL과 이벤트 기반은 왜 *대립이 아닌 보완*인가?
- HTTP `Cache-Control: max-age`, Redis `EXPIRE`, React `useEffect` 의존성 배열이 어떻게 *같은 두 전략의 다른 표현*인가?
- 캐시 stampede는 왜 *TTL 기반의 본질적 부작용*인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 원본이 바뀌면 캐시는 거짓말이 된다

```
시각 T0:
  DB.user[42].name = "Alice"
  Cache.user[42].name = "Alice"      ← 일치 (truth)

시각 T1: UPDATE user SET name='Alicia' WHERE id=42
  DB.user[42].name = "Alicia"        ← 원본 변경
  Cache.user[42].name = "Alice"      ← stale (거짓)

시각 T2: GET /user/42
  → Cache hit → "Alice" 응답          ← 사용자에게 거짓을 줌
```

캐시 무효화 문제 = *"T1 시각의 원본 변경을 어떻게 캐시에 반영할 것인가"*.

두 전략이 본질적으로 존재합니다.

```
[A] TTL (Time To Live) — 시간 기반
    "캐시 항목에 만료 시각을 박는다. 그 시각이 지나면 무효."
    → 캐시는 원본이 바뀌었는지 모른다 (passive)
    → 다음 요청 시 만료 확인 → 갱신

[B] 이벤트 (Event-driven) — 명시적 통지
    "원본을 바꾼 쪽이 캐시에 명시적으로 무효화 신호를 보낸다."
    → 캐시는 즉시 무효화됨 (active)
    → 다음 요청 시 캐시는 비어 있음 → 갱신

이 두 전략의 트레이드오프가 챕터 전체의 출발점.
```

---

## 😱 잘못된 이해

### Before: 이벤트 기반이 항상 더 정확하다

```javascript
// ❌ 잘못된 이해
// "TTL은 잠시 stale을 허용하니까 나쁘다.
//  이벤트 기반 invalidate가 정확하니까 우월하다."

// ✅ 실제:
// 이벤트 기반의 "정확성"은 다음 조건들이 모두 성립할 때만 유지된다.
//   [1] 모든 쓰기 경로가 invalidate를 호출한다 (누락 0)
//   [2] invalidate가 모든 캐시 노드에 도달한다 (분실 0)
//   [3] invalidate가 동시 요청과 순서대로 처리된다 (race 없음)
// 이 세 조건은 분산 시스템에서 *대단히 비싸다*.
// TTL은 "어차피 시간 안에 자동으로 정정됨"으로 이 비용을 면제받는다.
```

### Before: TTL을 짧게 하면 신선도가 보장된다

```python
# ❌ 잘못된 이해
# "TTL을 60초로 박으니까 최대 60초 후엔 신선해진다.
#  TTL을 1초로 줄이면 거의 실시간이다."

# ✅ 실제:
# TTL을 짧게 하면 cache stampede가 본질적으로 따라온다.
# 60s TTL: 만료된 그 순간 동시 요청 1000개가 *전부 miss*가 되어 원본을 친다.
# 1s TTL: 매초마다 같은 일이 반복된다.
# 신선도는 좋아지지만, 캐시의 보호 효과가 사라진다.
# → TTL을 0에 가깝게 하면 사실상 캐시가 아닌 직접 호출이 된다.
```

### Before: invalidate API를 호출하면 즉시 무효화된다

```java
// ❌ 잘못된 이해
cacheService.invalidate("user:42");
// 다음 줄에서: 캐시는 비어 있다고 가정

userService.getUser(42);  // 항상 DB hit?

// ✅ 실제:
// 분산 캐시(Redis Cluster, CDN 등)는 다음과 같다.
//   [1] invalidate는 "전 노드로 메시지 전파"가 필요 — 비동기
//   [2] 같은 키에 대한 GET이 invalidate보다 *먼저 도착*할 수 있음 (race)
//   [3] 일부 노드에서 invalidate가 분실될 수 있음 (네트워크)
// 결과: invalidate 호출 *후*에도 한동안 stale을 받을 가능성.
// "즉시 무효화"는 단일 노드 캐시에서만 성립.
```

---

## ✨ 올바른 이해와 패턴

### After: 두 전략의 본질 비교

```
                  TTL (시간 기반)              이벤트 기반 (명시적)
원본 변경 감지     안 함 (시간만 봄)            원본 측이 통지
정확성             경계 시간만큼 stale 노출      이론상 즉시 (실제로는 race)
구현 비용          매우 낮음 (만료 시각 한 필드)  높음 (통지 채널, 도달 보장)
스케일             자연스러움 (각 노드 독립)     노드 수 N에 비례한 통지 비용
실패 모드          자동 복구 (시간이 해결)       통지 누락 시 영원히 stale
스템피드 위험      높음 (만료 동시 다발)         낮음 (개별 키 무효화)
적합한 곳          "약간 stale 허용 + 변경 빈도 알 수 있음"
                                              "정확성 중요 + 통지 인프라 있음"
```

### After: 같은 두 전략의 6레이어 등장

```
레이어               TTL 형태                      이벤트 형태
────────────────────────────────────────────────────────────────
CPU 캐시             (없음 — TTL 개념 없음)         MESI 무효화 메시지
OS Page Cache        dirty writeback 주기           inode 변경 시 invalidate
DB Buffer Pool       체크포인트 주기                 페이지 더티 마킹
Redis                EXPIRE / TTL                  DEL / 명시 invalidate
HTTP / 브라우저       Cache-Control: max-age         ETag 304 / 명시 reload
CDN                  s-maxage                       Surrogate-Key purge
React useMemo        (없음 — 매 렌더 평가)          deps 배열 변경
V8 IC                (없음 — TTL 개념 없음)         hidden class 변경
Spring @Cacheable    @CacheEvict cron / TTL         @CacheEvict on mutation
```

### After: 두 전략은 보완이다 (하이브리드 패턴)

```
실전에서 가장 흔한 패턴: TTL + 이벤트 하이브리드

  [1] 모든 항목에 안전망 TTL (예: 5분)
        → 이벤트 통지 누락이 일어나도 5분 안에 자동 복구
  [2] 원본 변경 시 명시적 invalidate 발사
        → 정상 경우 즉시 무효화
  [3] cache-aside + stale-while-revalidate
        → 만료 시 stale을 반환하면서 백그라운드 갱신 (stampede 회피)

예: Cloudflare CDN
  Cache-Control: s-maxage=3600           ← TTL 안전망
  Surrogate-Key: product-42              ← 이벤트 키
  배포 시 → POST /purge { tag: 'product-42' }   ← 이벤트 발사
```

---

## 🔬 레이어 가로지르기

### TTL의 6가지 모습

```
HTTP/브라우저:
  Cache-Control: max-age=300, public
  Expires: Fri, 06 Jun 2026 12:34:56 GMT
  → 브라우저가 시간을 보고 expired 판단

CDN:
  Cache-Control: s-maxage=86400
  → 엣지 노드 캐시 TTL (브라우저와 분리)

Redis:
  SET user:42 "..." EX 600              ← 10분
  EXPIRE user:42 600                    ← 별도로 부여
  TTL user:42                           ← 남은 시간 조회

DB Buffer Pool:
  TTL 개념은 *없다*. 대신 "더티 페이지 체크포인트 주기"가 비슷한 역할.
  innodb_flush_log_at_timeout = 1s

DNS:
  example.com. 3600 IN A 93.184.216.34
                ↑ TTL 3600초

JWT / 인증 토큰:
  exp 클레임 = 만료 유닉스 시각
```

### 이벤트 기반의 6가지 모습

```
CPU 캐시 (MESI):
  코어A 쓰기 → bus snoop → 코어B 캐시라인을 Invalid로 전이
  → 02-mesi-hardware.md에서 자세히

HTTP:
  ETag: "v1234"
  → 클라가 If-None-Match: "v1234"로 조건부 GET
  → 변경 안 됐으면 304, 바뀌었으면 200 + 새 본문
  (TTL이 아닌 *원본 변경 식별자*에 기반)

CDN purge:
  POST /v1/purge { tag: 'product-42' }
  → 04-cdn-purge.md에서 자세히

Redis:
  DEL user:42                           ← 명시적 삭제
  Pub/Sub으로 다른 노드에 알림 가능
  Redis Cluster는 자체 슬롯 이동 시 invalidate 전파

React useMemo:
  useMemo(() => compute(a, b), [a, b])
  → [a, b]가 *referential하게* 바뀌면 재계산
  → 05-application-invalidation.md에서 자세히

V8 IC bust:
  객체의 hidden class 변경 → 모든 관련 IC 슬롯 무효화
  → 03-v8-ic-bust.md에서 자세히
```

### 비교표

```
관점               TTL                       이벤트 기반
원본 변경 즉시성    ❌ (TTL 만료까지 stale)    ✅ (이론상)
구현 단순성        ✅✅                       ❌
스케일 친화        ✅ (노드 독립)             ❌ (전파 비용)
실패 자동 복구     ✅                         ❌ (통지 누락 = 영원한 stale)
스템피드 발생      ✅ (위험)                  ❌ (개별 키)
"정확성"의 비용    낮음 (시간만 흐르면 됨)    높음 (도달/순서/누락 처리)
```

---

## 💻 실험으로 확인하기

### 실험 1: TTL로 인한 stale window 측정

```bash
# Redis TTL 5초 설정 후 원본을 바꾸고 캐시 응답 확인
redis-cli SET user:42 '{"name":"Alice"}' EX 5
# 시각 T0
mysql -e "UPDATE user SET name='Alicia' WHERE id=42"
# 시각 T0+1s
redis-cli GET user:42      # ← 여전히 "Alice"
# 시각 T0+5s
redis-cli GET user:42      # → (nil) — TTL 만료
# 시각 T0+5s + 1ms
# 애플리케이션이 cache miss → DB 조회 → "Alicia" 반환 + 다시 캐싱

# 결론: stale window = 최대 5초 (TTL 길이)
```

### 실험 2: 이벤트 기반 invalidate의 race

```python
# 두 클라이언트 A, B가 동시에 동작
# A: 원본 갱신 후 invalidate 시도
# B: 같은 시점에 GET 요청

# 시각 T0 (병렬)
# A: db.update(user_id=42, name='Alicia')          (50ms 소요)
# B: cache.get('user:42')                          → "Alice" 반환 (cache hit)
# A: cache.invalidate('user:42')                   (B의 응답 후 도달)
# B: 사용자에게 "Alice" 응답 (stale)

# 즉 "원본 변경 직후의 race"는 이벤트 기반에서도 피할 수 없다.
# 해결: 쓰기 트랜잭션 안에서 캐시도 무효화 (분산 트랜잭션) — 비쌈
```

### 실험 3: stampede 재현

```bash
# Redis TTL 10초, 인기 키 1개
redis-cli SET hot_key "value" EX 10

# wrk로 동시 100 요청
wrk -t10 -c100 -d20s http://localhost:3000/get-hot
# 애플리케이션 코드:
#   v = redis.get('hot_key')
#   if v is None:
#       v = expensive_db_query()   # 200ms
#       redis.set('hot_key', v, ex=10)
#   return v

# 결과:
#   10초 동안: ~10000 req, 모두 cache hit, DB 0회
#   10초 직후 (TTL 만료): 100 req가 *동시에* miss → 100개 모두 DB query 실행
#   → DB CPU 폭증, 응답 지연 → "stampede"
```

### 실험 4: HTTP Cache-Control vs ETag

```bash
# 같은 리소스를 두 방식으로 확인

# 1) TTL 방식 (Cache-Control)
curl -I https://example.com/api/products
# HTTP/1.1 200 OK
# Cache-Control: public, max-age=300
# → 5분 동안 브라우저는 원본 안 침

# 2) 이벤트 방식 (ETag)
curl -I https://example.com/api/products
# HTTP/1.1 200 OK
# ETag: "abc123"
# Cache-Control: no-cache    ← 매번 조건부 확인

# 두 번째 요청 (이벤트 방식):
curl -I -H 'If-None-Match: "abc123"' https://example.com/api/products
# HTTP/1.1 304 Not Modified    ← 본문 없음, 원본 변경 없음 확인만
# 또는
# HTTP/1.1 200 OK + 새 본문 + 새 ETag    ← 변경됨
```

---

## 📊 측정

### 같은 워크로드를 두 전략으로

```
워크로드: 1000 req/s, hot key 1개, 원본 변경 1회/분

전략 [A] TTL 60초:
  cache hit rate     : ~99.97% (1초당 0.27개만 miss)
  stale window       : 평균 30초 (최대 60초)
  DB 부하            : 1분에 약 1회 stampede → 100~1000 동시 miss
  운영 단순도        : 매우 높음
  추가 인프라        : 없음

전략 [B] 이벤트 기반 (Redis DEL on update):
  cache hit rate     : ~99.99%
  stale window       : ~수십 ms (네트워크 + 처리)
  DB 부하            : 평균 1 req/min (개별 miss)
  운영 단순도        : 낮음 (모든 쓰기 경로에 invalidate 박아야)
  추가 인프라        : invalidate 채널 (Redis Pub/Sub, Kafka 등)

전략 [C] 하이브리드 (TTL 5분 + 이벤트):
  cache hit rate     : ~99.99%
  stale window       : ~수십 ms (정상), 최대 5분 (이벤트 분실 시)
  DB 부하            : 평균 1 req/min + 5분에 1회 stampede 가능
  운영 단순도        : 중간
  추가 인프라        : invalidate 채널 + SWR 같은 보호 패턴 권장
```

### TTL 길이의 트레이드오프 곡선

```
TTL = 0 (캐시 비활성과 사실상 동일):
  stale = 0
  DB 부하 = 풀로드 (캐시 보호 0)

TTL = 1s:
  stale = 평균 0.5s
  DB 부하 = 1초마다 stampede 위험

TTL = 60s:
  stale = 평균 30s
  DB 부하 = 1분에 1회 stampede 가능

TTL = 1h:
  stale = 평균 30분
  DB 부하 = 매우 낮음

TTL = ∞ (이벤트 기반만):
  stale = 통지 누락 시 영원
  DB 부하 = 거의 0 (정상) / 누락 시 0 (영원히 잘못된 값 반환)
```

---

## 🤔 트레이드오프

```
TTL을 짧게 (예: 1초~수초):
  ✅ 신선도 좋음
  ✅ 통지 인프라 불필요
  ❌ stampede 위험 큼
  ❌ 캐시 효과 감소 (DB 부하 증가)
  적합: 변경이 잦고 신선도가 중요하나 정확한 통지가 어려운 데이터

TTL을 길게 (예: 1시간~):
  ✅ DB 부하 매우 낮음
  ✅ stampede 위험 낮음
  ❌ stale 노출 시간 길음
  ❌ 명시적 invalidate가 없으면 원본 변경 반영 안 됨
  적합: 거의 변경 없는 정적 데이터 + 안전망

이벤트 기반:
  ✅ 정확성 (성공한다면)
  ✅ 캐시 효과 최대
  ❌ 통지 채널 인프라 필요
  ❌ 도달 보장이 어려움 (분실 시 영원한 stale)
  ❌ 모든 쓰기 경로에 invalidate 추가해야 함 (누락 = 버그)
  적합: 정확성이 critical, 통지 인프라가 이미 있음

하이브리드 (TTL + 이벤트):
  ✅ 정상: 이벤트로 즉시 무효화
  ✅ 비정상: TTL이 안전망
  ❌ 두 시스템을 동시에 운영
  ❌ TTL 길이를 잘못 정하면 양쪽 단점 모두
  → 가장 현실적, 가장 흔한 선택
```

### 결정 트리

```
질문 1: 데이터가 stale이 되면 사용자가 잘못된 결정을 내리는가?
  YES → 이벤트 기반 또는 하이브리드
  NO  → TTL 단독 검토

질문 2: 통지 채널이 신뢰성 있게 도달하는가?
  YES → 이벤트 단독도 가능
  NO  → TTL 안전망 필수

질문 3: 변경 빈도가 어느 정도인가?
  매우 자주 (초당) → TTL 짧게 + stampede 방지
  가끔 (분/시간) → TTL 적당히 + 이벤트
  거의 없음 → TTL 길게, 이벤트는 선택
```

---

## 📌 핵심 정리

```
TTL = passive (시간이 정정)
  장점: 단순, 자동 복구, 스케일
  단점: stale window, stampede 위험

이벤트 = active (통지가 정정)
  장점: 정확성 (성공 시)
  단점: 인프라 비용, 도달 보장 어려움, 누락 = 영원한 stale

두 전략은 *대립이 아닌 보완*
  실전 베스트 프랙티스: TTL 안전망 + 이벤트 정상 경로

6레이어에서의 등장
  HTTP max-age, Redis EXPIRE, CDN s-maxage, DNS TTL = TTL의 다른 이름
  MESI, ETag 304, CDN purge, useMemo deps, V8 IC bust = 이벤트의 다른 이름

stale window vs stampede의 본질적 교환
  TTL 짧게 = 신선 + stampede / TTL 길게 = stale 길음 + 안정

다음 챕터 예고
  02 → MESI: 하드웨어 레이어의 이벤트 기반 무효화
  03 → V8 IC bust: 언어 런타임의 이벤트 기반 무효화
  04 → CDN purge: 글로벌 스케일의 이벤트 기반 무효화
  05 → 애플리케이션 무효화: useMemo deps, MySQL Query Cache의 죽음
  06 → 같은 문제, 다른 답: 6레이어 동형성 종합
```

---

## 🤔 생각해볼 문제

**Q1.** "TTL=0 + 이벤트 기반"이 이론상 최선 같지만 실전에서 잘 안 쓰이는 이유는? 어떤 시나리오에서 이 조합이 깨지는가?

**Q2.** Redis의 `EXPIRE`는 *정확히 그 시각에* 키를 삭제하는가? 만약 아니라면 어떻게 동작하며, 이 차이가 stale 분석에 어떻게 영향을 주는가?

**Q3.** "이벤트 기반 invalidate를 트랜잭션 안에 묶으면 race가 없어진다"는 주장의 함정은? 분산 환경에서 *완벽한 invalidate*가 왜 본질적으로 불가능한가?

> 💡 **해설**
>
> **Q1.** "TTL=0(즉, 사실상 캐시 비활성과 동치인 매우 짧은 TTL) + 이벤트 기반"의 의도는 "정확한 통지로 즉시 무효화 + 통지 누락 시 1초 안에 자동 복구"이다. 그러나 두 가지 문제가 있다. 첫째, TTL을 매우 짧게 하면 stampede가 본질적으로 따라온다. 모든 캐시 항목이 1초 안에 만료되므로 매초 거대한 miss flood가 원본을 친다 — 이벤트가 정확히 와도 의미 없다. 둘째, 이벤트 기반이 "성공"한다 해도 race window는 0이 아니다. UPDATE 트랜잭션 커밋과 invalidate 메시지 도달 사이에 GET 요청이 들어오면 stale을 받는다. 결국 실전에서는 (a) TTL을 의미 있게 길게 두어 stampede를 줄이고 (b) 그동안의 정확성은 이벤트로 보강하는 하이브리드가 우세하다. "정확성"은 통지가 아닌 *읽기 쪽의 stale 허용도*가 결정한다.
>
> **Q2.** Redis의 `EXPIRE`는 두 가지 메커니즘으로 키를 삭제한다. (1) **Passive expiration**: GET 시 만료된 키를 발견하면 그때 삭제하고 nil 반환. (2) **Active expiration**: 백그라운드에서 초당 10회, 만료된 키 샘플 20개를 랜덤하게 확인하여 삭제. 즉 *정확한 만료 시각에 자동 삭제가 보장되지 않는다*. TTL이 지났지만 아직 active expiration이 도달하지 못한 키는 메모리에 남아 있고, GET이 들어오기 전까지는 다른 요청 처리에 영향 없다. 이는 stale 분석에 두 가지 함의가 있다. 첫째, "TTL=60s이면 60초 후 즉시 무효"가 아니다 — *60초 후의 다음 GET 시점*에 무효. 사용자가 그동안 보지 않는다면 영원히 메모리만 차지한다. 둘째, 메모리 압박 시 이미 만료된 키가 *eviction의 후보*가 된다(allkeys-lru라도). 결론: Redis의 TTL은 "도달 보장이 약한 게으른 만료"이고, *읽기 시점*이 만료 판정의 진짜 트리거다.
>
> **Q3.** "트랜잭션 안에 invalidate를 묶는다"는 두 가지로 해석된다. (a) DB 트랜잭션 커밋 직전에 cache.invalidate() 호출 — 이 경우 invalidate가 성공해도 DB 트랜잭션이 롤백되면 *원본은 그대로인데 캐시만 비워진 상태*가 된다 → 다음 요청이 miss → 옛 값 재캐싱 → stale로 회귀. (b) 트랜잭션 커밋 *후* invalidate — 이 경우 커밋과 invalidate 사이의 GET이 옛 값을 받음. 분산 트랜잭션(2PC)으로 DB와 캐시를 묶는다 해도 (1) 두 시스템의 가용성이 곱셈으로 떨어지고, (2) 캐시는 *분산 클러스터*라 모든 노드에 도달 보장이 필요한데 그 자체가 컨센서스 문제(Paxos/Raft 수준)이다. CAP 관점에서 캐시는 본질적으로 AP(가용성+분할 내성)을 택하므로 강한 일관성(C)을 포기한다. 결국 모든 실전 캐시는 "약간의 stale을 허용한다"는 합의 위에 서 있고, *완벽한 invalidate*는 분산 시스템 이론상 불가능에 가깝다. 그래서 무효화가 "컴퓨터 과학의 2대 난제"인 것이다.

---

<div align="center">

**[다음: MESI — 하드웨어 무효화 ➡️](./02-mesi-hardware.md)**

</div>
