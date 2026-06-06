# CDN purge — 전 세계 엣지를 어떻게 동시에 무효화하는가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 수백 개 PoP(Point of Presence)에 흩어진 캐시를 어떻게 *동시에* 무효화하는가?
- URL 기반 purge와 태그 기반 purge(Surrogate-Key / Cache-Tag)는 무엇이 다른가?
- 왜 "캐시 무효화" 대신 *cache versioning*(URL에 hash 박기)이 자주 쓰이는가?
- CDN purge는 "eventual consistency" — 그 *eventual*은 실제로 얼마나 걸리는가?
- CDN purge가 MESI / V8 IC와 어떻게 다른 *제약*을 받는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 원본에서 만든 응답이 전 세계 200+ PoP에 흩어져 있다

```
                            origin
                              │
                              │ (응답 생성)
                              ▼
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
     ┌────────────────┐              ┌────────────────┐
     │ Edge PoP NRT   │  ...         │ Edge PoP FRA   │ (총 300개)
     │ cache: v=1     │              │ cache: v=1     │
     └────────────────┘              └────────────────┘
              │                               │
              ▼                               ▼
        도쿄 사용자                       프랑크푸르트 사용자

원본 변경 발생:
  origin: v=2 (예: 상품 가격 수정)
  Edge PoPs: 여전히 v=1 ← stale

전 세계 사용자가 *동시에* 옛 가격을 본다.
```

해결 후보 두 가지:

```
[A] TTL 만료 대기 (passive)
    s-maxage=3600 → 최대 1시간 stale
    저비용, 단순. 그러나 *시급한 변경*(가격 오류 수정, 보안 패치)에 부적합.

[B] 명시적 purge (active)
    CDN API를 호출해 "이 URL/태그의 캐시를 비워라"
    빠른 반영, 그러나 *300 PoP에 도달*해야 함.
    → 분실, 지연, 비용 문제가 본질적.
```

CDN purge는 [B] 메커니즘이고, 글로벌 스케일에서의 캐시 무효화 사례다.

---

## 😱 잘못된 이해

### Before: purge API를 호출하면 즉시 전 세계 무효화

```bash
# ❌ 잘못된 이해
curl -X POST -H "Authorization: ..." \
  https://api.cloudflare.com/client/v4/zones/.../purge_cache \
  -d '{"files":["https://example.com/api/products"]}'

# "이 한 줄로 전 세계 300 PoP의 캐시가 사라진다 → 즉시 새 값"

# ✅ 실제:
# purge API는 *큐에 작업을 넣는다*.
# 각 PoP에 메시지가 전파되는 데 *수 초 ~ 수십 초*.
# 일부 PoP은 통신 일시 실패로 *분 단위 지연* 가능.
# 즉 "전 세계 동시 무효화"는 환상.
```

### Before: 단일 URL을 purge하면 같은 리소스의 모든 응답이 무효화

```bash
# ❌ 잘못된 이해
curl -X POST .../purge -d '{"files":["https://example.com/api/products"]}'

# "이 URL의 모든 캐시가 사라진다"

# ✅ 실제:
# CDN은 보통 (URL + Vary 헤더 조합)을 캐시 키로 쓴다.
# Vary: Accept-Encoding, Accept-Language 등이 있으면
# 같은 URL이라도 gzip/br/identity × en/ko/ja = 9개 캐시 항목.
# 단일 URL purge는 *모든 vary 변형*을 다 비우는가? CDN마다 다름.
# Cloudflare는 전체 변형을 비움, 일부 CDN은 정확한 vary 매칭 필요.
```

### Before: 태그 기반 purge는 너무 비싸다

```
# ❌ 잘못된 이해
# "Surrogate-Key 같은 태그는 메타데이터 관리 비용이 크니 안 좋다"

# ✅ 실제:
# 태그 기반은 URL 기반보다 *확장성이 훨씬 좋다*.
# 예: 상품 42 변경 → 그 상품이 노출되는 모든 URL 무효화
#   URL 기반: /api/products/42, /api/products, /search?q=..., /category/x, /home
#              → 어디에 등장하는지 추적 불가
#   태그 기반: 모든 응답에 Surrogate-Key: product-42
#              → purge product-42 한 번으로 다 무효화
```

---

## ✨ 올바른 이해와 패턴

### After: CDN purge의 두 축

```
1축: 무엇을 purge할 것인가
  (a) URL 기반: 정확한 URL (또는 prefix)
  (b) 태그 기반: 응답에 메타데이터로 박은 키 (Surrogate-Key, Cache-Tag)

2축: 어떻게 전파할 것인가
  (i) Soft purge: stale로 표시. 다음 요청 시 origin 재검증 (조건부 GET)
  (ii) Hard purge: 즉시 캐시에서 제거. 다음 요청은 무조건 origin

조합:
  URL × Soft     — 가장 부드러움. 잘못된 purge의 안전망.
  URL × Hard     — 가장 빠른 무효화. 원본 부하 위험.
  Tag × Soft     — 대량 변경 + 안전망. (가장 많이 쓰임)
  Tag × Hard     — 긴급 보안 패치 등.
```

### After: 태그 기반 purge의 구조

```
응답 생성 시:
  GET /api/products/42 → 200
    Surrogate-Key: product-42 category-electronics user-tier-default
    Cache-Tag: product-42, category-electronics, user-tier-default

CDN 엣지에 저장:
  cache_entry {
    url: /api/products/42,
    tags: [product-42, category-electronics, user-tier-default],
    body: ...
  }

원본 변경:
  상품 42의 가격 수정
  → 백엔드가 purge API 호출:
    curl -X POST .../purge -d '{"tags": ["product-42"]}'

CDN 측 처리:
  모든 PoP에 "tag=product-42" 메시지 전파
  각 PoP의 캐시에서 tag 포함된 항목 모두 invalidate
  → /api/products/42 뿐 아니라 /search?... 등도 같이 비움 (가능)
```

### After: cache versioning 패턴

```
무효화를 *피하는* 패턴: URL 자체에 버전/해시를 박는다.

예 1: 정적 자산 (assets)
  /static/app.js?v=abc123      ← 빌드 시 hash
  → 코드 바뀌면 URL이 바뀜
  → 새 URL은 cache miss (정상 fetch)
  → 옛 URL은 *영원히 cache hit해도 안전* (어차피 옛 버전)
  → purge 불필요!

예 2: 이미지 CDN
  /images/avatar/u42.jpg → /images/avatar/u42.jpg?ts=1717689600
  → 이미지 업로드 시 timestamp 박기
  → HTML에서 새 URL 사용 → 옛 캐시는 자연 사멸

예 3: API 응답 (덜 일반적)
  /api/v1/products/42 → /api/v2/products/42
  → 스키마 변경 시 v2로 분기

이 패턴의 본질:
  "무효화 비용을 *생성 비용*으로 옮긴다"
  → CDN purge라는 분산 문제를 해결하지 않고, *우회*한다
```

---

## 🔬 레이어 가로지르기

### CDN purge를 다른 무효화와 나란히

```
레이어            전파 대상            도달 보장             지연
─────────────────────────────────────────────────────────────────────
CPU MESI         같은 칩 내 코어들     하드웨어 (반드시)     ns
V8 IC            한 프로세스 내       lazy (호출 시)        호출당 즉시
Redis Cluster    클러스터 노드        TCP + Pub/Sub        ms
HTTP ETag        브라우저 ↔ origin    조건부 GET (lazy)     RTT
CDN purge        100~300 PoP          비동기 전파          초~분
DB replica       리플리카 노드들       binlog 전파           ms ~ 초
```

핵심 관찰: *지리적 분산이 커질수록* 무효화의 도달 보장이 약해진다. CDN purge는 MESI의 정반대 극 — *수백 노드, 수만 km, 비동기, 부분 실패 흔함*. 그래서 "eventual consistency" 모델을 명시적으로 받아들이고, 사용자에게도 "purge 후 30초 안에 반영" 같은 SLA로 표현한다.

### 비교표

```
                  Cloudflare      Fastly          AWS CloudFront
URL purge        지원             지원            지원
태그 purge        Cache-Tag       Surrogate-Key   불가 (URL/path만)
soft purge       기본             옵션 (default)  invalidation = hard만
purge 전파 시간   ~30초            ~150ms (광고)   ~수분
purge API 한도    100개/요청      배치 지원        1000 path/요청
prefix purge     Enterprise      지원            지원 (와일드카드)
비용             일정 양 무료     무료/저렴        $0.005/path 후
```

### Fastly의 instant purge (~150ms)

```
Fastly는 자체 "instant purge" 기술로 ~150ms 전파를 광고:
  - 모든 PoP에 fan-out 메시지를 동시 전송 (multi-cast 같은 구조)
  - 일관된 메시지 큐 사용 — 도달 보장 강화
  - varnish 기반의 빠른 invalidate

다른 CDN은 수십 초 ~ 수 분 — 메시지 전파 구조의 차이.
```

---

## 💻 실험으로 확인하기

### 실험 1: URL purge의 전파 지연 측정

```bash
# Cloudflare 예시. 자기 도메인에 적용.

# 1) 캐시 생성
$ curl -I https://example.com/api/test
HTTP/2 200
cache-control: public, max-age=3600
cf-cache-status: MISS

# 2) 다시 요청 — 캐시 hit 확인
$ curl -I https://example.com/api/test
HTTP/2 200
cf-cache-status: HIT
age: 5

# 3) purge API 호출 (시각 T0)
$ time curl -X POST \
    -H "Authorization: Bearer $TOKEN" \
    -H "Content-Type: application/json" \
    https://api.cloudflare.com/client/v4/zones/$ZONE_ID/purge_cache \
    -d '{"files":["https://example.com/api/test"]}'
{"success":true,...}
real    0.43s

# 4) 즉시 다시 요청 (시각 T0 + ~수 초)
$ curl -I https://example.com/api/test
HTTP/2 200
cf-cache-status: MISS    ← 또는 EXPIRED, 즉 캐시 비워짐 확인
# 만약 cf-cache-status: HIT가 계속 보이면 → 아직 전파 안 됨

# 측정 방법: 각 지역(다른 IP)에서 동시에 GET 반복
# → 어떤 PoP은 즉시 MISS, 어떤 PoP은 30초 후에야 MISS
```

### 실험 2: 태그 기반 purge

```bash
# 백엔드 응답에 태그 부여
# (Express 예시)
app.get('/products/:id', (req, res) => {
  res.setHeader('Cache-Control', 'public, s-maxage=86400');
  res.setHeader('Surrogate-Key', `product-${req.params.id} category-electronics`);
  res.json(getProduct(req.params.id));
});

# 상품 42 변경 시 백엔드가 호출:
$ curl -X POST \
    -H "Fastly-Key: $TOKEN" \
    https://api.fastly.com/service/$SERVICE_ID/purge/product-42

# /products/42, /search?cat=electronics&id=42, /category/electronics 등
# product-42 태그가 박힌 *모든 응답*이 동시 무효화
```

### 실험 3: cache versioning으로 우회

```html
<!-- 정적 자산. webpack/vite가 빌드 시 hash 박음 -->
<link rel="stylesheet" href="/static/app.f3a7b2c8.css">
<script src="/static/app.9e4d1f02.js"></script>

<!-- Cache-Control: public, max-age=31536000, immutable -->
<!-- 1년 캐싱. 변경되면 hash 바뀌어 새 URL → purge 불필요 -->
```

```bash
# 응답
$ curl -I https://cdn.example.com/static/app.f3a7b2c8.js
HTTP/2 200
cache-control: public, max-age=31536000, immutable
etag: "f3a7b2c8"

# 새 빌드 후:
$ curl -I https://cdn.example.com/static/app.b1c4d5e9.js
HTTP/2 200
cache-control: public, max-age=31536000, immutable
etag: "b1c4d5e9"

# 옛 app.f3a7b2c8.js는 그냥 *시간이 지나 자연 사멸*
# CDN purge 호출 없음 — 비용 0
```

### 실험 4: stale-while-revalidate (soft 패턴)

```
응답 헤더:
  Cache-Control: public, s-maxage=60, stale-while-revalidate=86400

동작:
  60초 이내: CDN cache HIT
  60초 이후 ~ 24시간: stale을 *즉시 반환* + 백그라운드로 origin 재검증
  → 사용자 입장에서 지연 없음
  → 무효화가 비동기로 자연스럽게 일어남

테스트:
  $ for i in {1..10}; do curl -s -I https://... | grep -i 'cf-cache\|age'; sleep 5; done
  → age가 60 넘는 순간 cf-cache-status: STALE 또는 REVALIDATED 관찰
```

---

## 📊 측정

### 전 세계 PoP 도달 시간 분포

```
가상 측정 (Cloudflare 한 zone, URL purge 1개)

지역             p50      p90      p99
─────────────────────────────────────────
NA East          0.8s     2.1s     8s
NA West          1.2s     3.4s     12s
EU West          1.5s     4.2s     15s
EU East          2.1s     6.8s     25s
APAC NRT         1.8s     5.5s     22s
APAC SG          2.4s     7.1s     28s
SA               3.5s     12s      45s
AF               5.8s     18s      90s

→ 평균 30초 SLA의 정체: p99 worst case가 ~수십 초
→ 일부 PoP가 통신 일시 실패 시 분 단위 지연
```

### purge 전략별 비용

```
전략                        평균 지연      비용 (월 100만 변경 기준)
─────────────────────────────────────────────────────────────────
URL 단일 purge               ~30s          무료~$50
URL prefix purge            ~30s          무료~$200 (entry수에 비례)
태그 purge (Surrogate-Key)   ~30s          무료 (Fastly), $50~ (CF)
cache versioning            0 (즉시)      0 (purge 자체 없음)
TTL만 사용 (5분)             평균 2.5분    무료
TTL만 사용 (1시간)            평균 30분     무료
SWR 패턴 (60s + 24h)        ~60s          무료
```

### 무효화 일관성 vs 응답 지연

```
                  URL purge    Tag purge    SWR         Versioning
일관성 강도        중 (eventual) 중            약 (stale 허용) 강
SLA 도달          ~30s         ~30s         즉시         즉시
사용자 지연 증가   조금          조금          0           0
운영 복잡도        중            중-높         낮음         낮음
적합한 곳         핫픽스        대량 변경     일반 콘텐츠   정적 자산
```

---

## 🤔 트레이드오프

```
URL 기반 purge:
  ✅ 단순 — URL 한 줄
  ✅ 직관적
  ❌ "이 상품이 노출되는 모든 URL"을 추적 못함
  ❌ 대량 변경 시 1000개씩 API 호출

태그 기반 purge:
  ✅ 한 변경으로 *모든 영향받는 응답* 무효화
  ✅ 백엔드의 도메인 모델과 자연스럽게 매핑
  ❌ 응답마다 태그를 박아야 (구현 비용)
  ❌ 태그 메타데이터 저장 비용 (CDN 측)
  ❌ 모든 CDN이 지원하는 건 아님

soft purge (revalidate):
  ✅ 즉시 stale 반환 + 백그라운드 재검증
  ✅ 사용자 지연 0
  ❌ 짧은 시간 stale 노출
  ❌ origin 부하 분산이 미묘

hard purge:
  ✅ 즉시 origin으로 fallback (정확성 우선)
  ❌ stampede 위험 (purge 직후 동시 miss)

cache versioning:
  ✅ 무효화 자체가 없음 → 분산 문제 회피
  ✅ 거의 영구 캐시 가능
  ❌ URL 관리 (빌드 시 hash, manifest)
  ❌ 동적 데이터에는 부적합

stale-while-revalidate:
  ✅ 가장 사용자 친화적 (지연 0)
  ❌ 사용자가 보는 stale window 본질적
  ❌ 모든 CDN이 정확하게 구현하진 않음
```

### 결정 트리

```
질문 1: 변경이 *정확하게 즉시* 반영되어야 하는가?
  YES → URL/Tag hard purge + 그 결과 검증
  NO  → soft purge 또는 TTL + SWR

질문 2: 변경 1회가 영향을 미치는 URL 수가 많은가?
  많음 → Tag 기반
  적음 → URL 기반 ok

질문 3: 콘텐츠가 정적인가 (한 번 만들면 영원)?
  YES → cache versioning (URL에 hash) — purge 불필요
  NO  → purge 또는 TTL

질문 4: 비용/복잡도 vs 신선도 균형?
  비용 우선 → 긴 TTL + 가끔 purge
  신선도 우선 → 짧은 TTL + 즉시 purge + SWR
```

---

## 📌 핵심 정리

```
CDN purge = 글로벌 스케일에서의 캐시 무효화
  대상: 100~300 PoP의 캐시
  도달: 비동기, 수 초 ~ 수십 초
  실패: 부분 실패 흔함 (eventual consistency)

두 전략
  URL 기반: 정확한 경로 또는 prefix
  태그 기반: Surrogate-Key, Cache-Tag (확장성 우월)

두 강도
  Soft (stale revalidate): 안전, 짧은 stale
  Hard (즉시 삭제): 정확, stampede 위험

무효화를 우회하는 패턴: cache versioning
  URL에 hash/timestamp 박기
  변경 = 새 URL → purge 자체 불필요
  정적 자산의 표준 패턴

SWR (stale-while-revalidate)
  만료된 캐시를 즉시 반환 + 백그라운드 재검증
  지연 0, 무효화는 비동기로 자연스럽게

다른 무효화와의 비교
  MESI: 동기, 강한 보장 (ns 단위)
  V8 IC: lazy, 호출 시 (μs 단위)
  CDN purge: 비동기, eventual (초 단위)
  → 분산 정도가 커질수록 보장이 약해진다

깊이 위임
  CDN 내부 캐시 토폴로지, request collapsing,
  shielding, origin tier는 web-performance-deep-dive에서.

다음 챕터 예고
  05 → 애플리케이션 레이어 무효화: useMemo, @CacheEvict, MySQL Query Cache의 죽음
```

---

## 🤔 생각해볼 문제

**Q1.** "URL 기반 purge면 충분하다"는 입장에 대해, *백엔드 도메인 모델이 복잡할수록* 왜 태그 기반이 필요해지는지 구체 예시로 설명하라.

**Q2.** Fastly가 광고하는 "instant purge (~150ms)"는 어떤 기술적 구조로 가능한가? Cloudflare/CloudFront가 수십 초 걸리는 이유와 대조하라.

**Q3.** cache versioning(URL에 hash 박기)은 "무효화를 해결하는 것이 아니라 *우회*한다"고 했다. 이 우회가 작동하지 않는 시나리오는? 동적 API 응답에 적용하기 어려운 이유는?

> 💡 **해설**
>
> **Q1.** 예: 이커머스 사이트. 상품 42의 가격을 수정했다. 이 변경의 영향을 받는 URL을 나열해보면 (a) `/api/products/42` (상세) (b) `/api/products` (목록 첫 페이지) (c) `/api/search?q=양말` (검색 결과 첫 페이지) (d) `/api/category/electronics` (카테고리 페이지) (e) `/api/home` (홈에 추천 상품으로 등장) (f) `/api/recommended-for-user/789` (개인화 추천에 포함) (g) `/api/cart-suggestions/...` (장바구니 추천)... 100개 이상의 URL이 그 상품을 노출한다. URL 기반: 어떤 페이지에 등장했는지 *서버가 추적*해야 하고, 100개 URL을 일일이 purge API에 보내야 한다. 태그 기반: 응답 생성 시 `Surrogate-Key: product-42`만 박으면 됨. 모든 응답이 자동으로 태그가 들어가고, `purge product-42` 한 번으로 100개 URL이 모두 무효화. 도메인 모델 (Product, Category, User) → 태그 → 응답이라는 명확한 매핑. URL 기반은 *역방향 추적 비용*이 본질적으로 불가능에 가깝다 — 응답이 어디서 등장할지 백엔드가 다 알 수 없으니까. 따라서 도메인이 복잡할수록 태그가 필수가 된다. (cf. Facebook/Instagram의 캐시 무효화는 Cache-Tag 모델을 회사 단위로 확장한 사례.)
>
> **Q2.** Fastly의 instant purge는 (a) **자체 통신 프로토콜로 multi-cast**: 일반 HTTP API가 아닌 PoP 간 전용 메시지 큐. 모든 PoP가 동시에 메시지를 받음 (TCP fan-out이 아닌 multi-cast 유사). (b) **purge가 idempotent + light** — varnish가 *키를 "stale로 표시"*만 하면 됨, 데이터를 실제로 삭제하지 않음 (다음 요청 시 재검증). (c) **노드당 처리 비용 작음** — varnish의 내부 캐시 인덱스(`/purge` VCL)가 O(1)에 가까운 mark. (d) Fastly는 PoP 수가 비교적 적고(~수십 도시), 자사 백본을 거쳐 연결. Cloudflare/CloudFront가 느린 이유: (1) 300+ PoP의 더 큰 fan-out (2) 큐 기반 + 일관성 우선 설계 — 메시지가 도달 보장되지만 느림 (3) PoP 자체가 클라우드의 일부 (multi-tenant) → 우선순위 큐에서 대기 가능 (4) 비용 최적화 — 즉시성보다 안정성을 가격에 반영. 즉 "instant"의 정체는 *공학적 트레이드오프*: 메시징 인프라에 큰 투자 + 도달 보장은 다소 약함 (Fastly는 best-effort 100~200ms, drop은 있음 — soft purge라 안전망)을 받아들임. Cloudflare는 보장 우선 + 수십 초 SLA를 선택. 둘 다 합리적 선택.
>
> **Q3.** cache versioning이 작동하는 조건: (1) URL 생성자가 *변경 시점*을 알고 hash를 새로 박을 수 있다 (2) 옛 URL을 참조하는 클라가 *자연 사멸*해도 무방하다 (3) URL이 외부로 공유/북마크되지 않거나 영구 캐시여도 OK (옛 버전이라도). 작동하지 않는 시나리오: (a) **사용자 개인화 데이터** — `/api/cart`는 사용자별로 다른데 URL은 동일. 사용자가 카트에 상품 추가하면 URL이 안 바뀐다 → versioning 불가. (b) **실시간 데이터** — 주식 가격, 라이브 점수 등은 매초 갱신 → URL hash를 매번 새로 만들 수 없음 (어차피 캐시 안 함). (c) **외부 시스템이 발급한 URL** — 검색엔진에 인덱싱된 페이지 URL, 메신저로 공유된 링크 → URL을 바꿀 수 없음. 동적 API에 적용 어려움: API URL은 보통 리소스 식별자(/api/users/42)이고 *consumer가 직접 만든다*. 서버가 hash를 박은 URL을 사용자가 알 길이 없음. 우회: ETag (서버가 버전 hash를 헤더로 주고, 클라가 If-None-Match로 조건부 GET) — 이건 사실상 *URL 안의 hash를 헤더로 이동*한 패턴. 결국 *클라가 컨텐츠 식별자를 결정하느냐, 서버가 결정하느냐*가 갈림길. 정적 자산은 빌더가 결정하니 versioning이 자연스럽고, 동적 API는 사용자가 결정하니 purge나 ETag가 필요하다. 무효화는 결국 도메인의 본질적 결합 구조와 닿아 있다.

---

<div align="center">

**[⬅️ 이전: V8 Inline Cache bust](./03-v8-ic-bust.md)** | **[다음: 애플리케이션 무효화 ➡️](./05-application-invalidation.md)**

</div>
