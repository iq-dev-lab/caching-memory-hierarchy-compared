# HTTP/CDN — stale-while-revalidate — 읽기 쪽 write-back

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- `Cache-Control: max-age=60, stale-while-revalidate=300` 한 줄의 정확한 의미는?
- SWR이 *"왜 write 정책 챕터에 등장하는가"* — 읽기 응답인데 왜 쓰기 정책의 변형인가?
- max-age, s-maxage, stale-while-revalidate, stale-if-error 4개의 시간 축이 만드는 *4구간*은?
- CDN(Cloudflare, Fastly, CloudFront)에서 SWR이 어떻게 구현되는가? request coalescing과의 관계는?
- DB Buffer Pool의 write-back / CPU 캐시의 dirty line과 SWR이 *왜 본질적으로 같은 패턴*인가?

---

## 🔍 왜 이게 존재하는가

### 문제: TTL 만료 = 모든 요청이 origin으로 몰림

```
캐시-기반 응답의 일반적 흐름:
  
  [client] → [CDN edge] ───hit?────┐
                                    │
                              YES   NO (miss or expired)
                               │      │
                               │      ▼
                               │   [origin server]
                               │      │
                               ▼      ▼
                            [client] [client]

TTL 만료 직후:
  최초 요청: cache miss → origin 호출 → 응답 + cache 갱신
  그동안 들어온 다른 요청들: 무엇을 받나?
    [A] 무조건 origin으로 보내기 → "thundering herd"
    [B] 첫 요청 끝날 때까지 대기 → 응답 지연
    [C] *만료된 캐시를 일단 응답*하고 비동기로 갱신 → SWR
```

### 두 가지 모순: 신선도 vs 지연

```
사용자는 두 가지를 원한다:
  [a] 가능한 신선한 데이터
  [b] 가능한 빠른 응답

전통적 접근:
  TTL=짧음 → 자주 만료 → 자주 origin → 지연 ↑, 신선도 ↑
  TTL=김   → 드물게 만료 → 지연 ↓, 신선도 ↓

SWR의 트릭:
  TTL=짧음, SWR=김
  → 만료 후에도 일정 시간은 *옛 값으로 즉시 응답*
  → 동시에 *백그라운드로 갱신* (다음 요청부턴 새 값)
  → 지연 ↓ + 신선도 (거의) 유지

CPU/DB의 write-back과 본질이 같다:
  CPU: "쓴 값을 일단 캐시에만, 나중에 DRAM"
  DB : "변경을 일단 메모리 페이지에만, 나중에 디스크"
  SWR: "응답을 일단 옛 캐시로, 나중에 (실은 거의 즉시) 새 값으로 갱신"
  
  ★ 공통: "응답 / 안전을 결합하지 않고 시간 차로 분리"
```

---

## 😱 잘못된 이해

### Before: "Cache-Control: max-age=60이면 60초간 캐시"

```http
# ❌ 잘못된 이해
HTTP/1.1 200 OK
Cache-Control: max-age=60

# "60초간 캐시되고 그 뒤에는 무조건 origin 가야 함"

# ✅ 실제:
# max-age=60은 "fresh"의 정의일 뿐.
# 60초 후에도 캐시는 *지워지지 않는다* — "stale" 상태가 될 뿐.
# stale 응답은 다음 옵션 중 하나로 처리:
#   - stale-while-revalidate가 있으면 그 시간 안에는 stale 응답 + 비동기 갱신
#   - stale-if-error가 있으면 origin 에러 시 stale 응답
#   - 둘 다 없으면 (또는 must-revalidate면) origin에 If-Modified-Since/ETag 검증
```

### Before: "SWR은 그냥 TTL 늘리기"

```http
# ❌ 잘못된 이해
# "max-age=300이랑 max-age=60+swr=240이 결국 같은 5분 캐시 아닌가?"

# ✅ 실제:
# 결정적 차이: max-age 동안은 *origin 호출 자체가 0*.
# SWR 구간은 *백그라운드 호출이 발생*.
# 또 SWR 구간에 클라이언트가 받는 응답이 "stale로 표시" 가능.
# 또 클라이언트가 받는 응답의 Age 헤더가 max-age보다 큼 → 신선도 인지 가능.
#
# 즉:
#   max-age=300            → "5분간 origin 안 본다" (위험: 5분간 옛 값)
#   max-age=60 swr=240     → "60초 후 옛 값으로 즉시 답하면서 매번 origin 갱신 시도"
#                            → 평균적으로 60초 ~ 약간 더 신선
```

### Before: "SWR이면 origin 부하가 0이 된다"

```http
# ❌ 잘못된 이해
# "SWR로 만료된 캐시를 응답하니까 origin 호출이 0"

# ✅ 실제:
# SWR 구간에 들어온 요청마다 백그라운드 origin 호출이 트리거되는 게 기본 의미.
# 100 RPS 트래픽 + SWR 구간이면 100 RPS만큼 origin 호출 가능.
# → CDN/엣지가 *request coalescing*으로 합쳐줘야 의미 있는 보호.
# → 또는 "이미 갱신 중이면 추가 트리거 안 함" 단일 플라이트 보장 필요.
# Cloudflare는 기본적으로 coalescing 제공. 자체 구현 시 잠금 필요.
```

---

## ✨ 올바른 이해와 패턴

### Cache-Control의 4 시간 축

```
Cache-Control: max-age=60, stale-while-revalidate=300, stale-if-error=86400

  time  ───────────────────────────────────────────────────────▶
        0        60                360                          86400
        │        │                  │                              │
        ├────────┤                  │                              │
        │ fresh  │                  │                              │
        │ (캐시)  │                  │                              │
        │        ├──────────────────┤                              │
        │        │ SWR 구간:         │                              │
        │        │ stale 응답 즉시   │                              │
        │        │ + 비동기 갱신     │                              │
        │        │                  ├──────────────────────────────┤
        │        │                  │ stale-if-error 구간:           │
        │        │                  │ origin 에러시 stale 응답        │
        │        │                  │                              │
        ▼        ▼                  ▼                              ▼
       응답시 캐시  만료 시작        SWR 만료                       완전 만료
       (Age=0)   (stale)         (다음부턴 origin 동기)
```

### SWR 흐름 다이어그램

```
시나리오: max-age=60, swr=300, 시각=70초 (이미 stale, SWR 구간 중)

  [client A] ───────GET /x─────▶ [CDN edge]
                                      │
                                      │ 1. 캐시 hit, but stale
                                      │ 2. stale 응답 *즉시* 반환
                                      ▼
  [client A] ◀────cached body─── [CDN edge]
                                      │
                                      │ 3. 백그라운드로 origin GET
                                      ▼
                                  [origin server]
                                      │
                                      ▼ 응답
                                  [CDN edge]
                                      │
                                      │ 4. 캐시 갱신 (새 max-age 시작)
                                      
시나리오: 같은 시점에 [client B]가 도착
  [client B] ───────GET /x─────▶ [CDN edge]
                                      │
                                      │ 5. 이미 origin 갱신 중
                                      │    → stale 응답 반환 (백그라운드 트리거 X)
                                      ▼
  [client B] ◀────cached body───
```

### request coalescing — SWR의 보호 메커니즘

```
SWR 없이 thundering herd:
  TTL 만료 시각 t에 RPS=1000
  → 1000개 동시 origin 호출 → origin 죽음

SWR + coalescing:
  t 시각에 1000 요청이 캐시 hit (stale)
  edge는 한 번만 origin 호출 (singleflight)
  나머지 999는 그동안 stale 응답
  
  → origin 부하: 1 회 (1000배 보호)

구현:
  - 키별 mutex 또는 atomic CAS
  - "fetch in progress" 플래그
  - 도착한 stale 요청은 fetch와 무관하게 즉시 응답
```

### `must-revalidate` vs SWR

```http
# 두 정책의 본질적 차이
Cache-Control: max-age=60, must-revalidate
  → 만료 후 *반드시* origin 검증 (304 또는 200)
  → 즉시 응답 불가, 지연 발생
  → 정확성 우선

Cache-Control: max-age=60, stale-while-revalidate=300
  → 만료 후 일단 stale 응답, 백그라운드 갱신
  → 즉시 응답, stale 데이터 가능
  → 지연 우선

선택:
  뉴스 헤드라인, 가격     → SWR (몇 초 stale 허용)
  결제 잔액, 잠금 상태     → must-revalidate (절대 stale 불가)
```

---

## 🔬 레이어 가로지르기

### SWR ≡ "읽기 쪽 write-back"

```
write-back 본질:
  "비싼 동기 작업을 *비동기로 미루고* 즉시 응답한다.
   그 사이의 stale을 받아들인다."

CPU L1 write-back:
  쓰기: "DRAM 동기 대신 캐시에 쓰고 즉시 종료, DRAM은 나중에"
  관점: 쓰기 측

InnoDB write-back:
  쓰기: "디스크 페이지 동기 대신 메모리 갱신 + WAL fsync,
        페이지 디스크 반영은 체크포인트 때"
  관점: 쓰기 측

HTTP SWR:
  읽기: "origin 동기 대신 stale 캐시 응답 즉시,
        origin 갱신은 백그라운드"
  관점: 읽기 측

쓰기 측 ↔ 읽기 측 dual:
  쓰기: "원본에 동기 반영" → "메모리에 쓰고 비동기"
  읽기: "원본에서 동기 fetch" → "캐시에서 응답하고 비동기"
  
  ★ 같은 '비동기로 미루고 즉시 응답' 패턴의 두 방향.
```

### 같은 패턴, 같은 함정

```
write-back의 함정과 SWR의 함정이 같다:

  [1] 손실/stale 문제
      write-back: 크래시 시 dirty 손실 → WAL로 보강
      SWR:        stale 응답이 너무 옛 → max-stale 시간 한정
  
  [2] thundering herd
      write-back: 동시 eviction → IO burst → 다이렉트 컨트롤 어려움
      SWR:        TTL 만료 동시 요청 → coalescing 필요
  
  [3] 일관성 모델
      write-back: 어느 시점에 영속화? → 체크포인트 LSN
      SWR:        어느 시점부터 새 값? → Age, ETag 비교

→ 같은 문제의 같은 해법.
```

### 6레이어 쓰기/캐시 갱신 정책 비교

```
                  비동기 갱신 정책            보조 메커니즘
─────────────────────────────────────────────────────────────
CPU L1            write-back (쓰기측)         MESI
Page Cache        write-back (쓰기측)         fsync
InnoDB BP         write-back + WAL (쓰기측)    redo log
Redis             memory + AOF (쓰기측)        fsync 옵션
HTTP/CDN          SWR (읽기측)                request coalescing
React useMemo     N/A                          deps 비교
```

---

## 💻 실험으로 확인하기

### 실험 1: SWR 헤더 직접 확인

```bash
# Cloudflare로 호스팅된 페이지에 SWR 헤더 발견하기
$ curl -I https://example.com/static/article.json
HTTP/2 200 
date: Tue, 06 Jun 2026 12:00:00 GMT
cache-control: public, max-age=60, stale-while-revalidate=86400
age: 45
cf-cache-status: HIT
vary: Accept-Encoding

# 30초 후 다시
$ curl -I https://example.com/static/article.json
HTTP/2 200 
age: 75
cf-cache-status: STALE        ← stale 응답 받음
cache-control: public, max-age=60, stale-while-revalidate=86400

# 그 사이 백그라운드 갱신 발생
$ sleep 5; curl -I https://example.com/static/article.json
HTTP/2 200 
age: 5
cf-cache-status: REVALIDATED  ← 막 갱신됨
```

### 실험 2: 직접 SWR 구현 (Node.js)

```javascript
// 간단한 SWR 캐시 — 키 단위 singleflight 포함
const cache = new Map();     // key → { data, expiresAt, swrExpiresAt }
const inFlight = new Map();  // key → Promise (중복 fetch 방지)

const MAX_AGE_MS = 60_000;
const SWR_MS    = 300_000;

async function swrFetch(key, fetchFn) {
    const now = Date.now();
    const entry = cache.get(key);
    
    // [Case 1] fresh — 그냥 반환
    if (entry && entry.expiresAt > now) {
        return entry.data;
    }
    
    // [Case 2] stale within SWR — stale 응답 + 백그라운드 갱신
    if (entry && entry.swrExpiresAt > now) {
        triggerBackgroundRefresh(key, fetchFn);
        return entry.data;   // 즉시 stale 반환
    }
    
    // [Case 3] 완전 만료 또는 없음 — 동기 fetch
    return await synchronousFetch(key, fetchFn);
}

function triggerBackgroundRefresh(key, fetchFn) {
    if (inFlight.has(key)) return;   // 이미 갱신 중
    
    const p = fetchFn().then(data => {
        cache.set(key, {
            data,
            expiresAt: Date.now() + MAX_AGE_MS,
            swrExpiresAt: Date.now() + MAX_AGE_MS + SWR_MS,
        });
    }).catch(err => {
        console.error('background refresh failed', err);
        // stale-if-error 효과 — 기존 캐시 유지
    }).finally(() => {
        inFlight.delete(key);
    });
    
    inFlight.set(key, p);
}

async function synchronousFetch(key, fetchFn) {
    // 동시 fetch 합치기 (request coalescing)
    if (inFlight.has(key)) {
        return await inFlight.get(key);
    }
    
    const p = fetchFn().then(data => {
        cache.set(key, {
            data,
            expiresAt: Date.now() + MAX_AGE_MS,
            swrExpiresAt: Date.now() + MAX_AGE_MS + SWR_MS,
        });
        return data;
    }).finally(() => {
        inFlight.delete(key);
    });
    
    inFlight.set(key, p);
    return await p;
}
```

### 실험 3: thundering herd 재현과 coalescing 효과

```javascript
// SWR + coalescing 없이 100 동시 요청
async function noSwrBench() {
    let originCalls = 0;
    const fetchFn = async () => {
        originCalls++;
        await sleep(100);   // 100ms origin
        return { data: 'x' };
    };
    
    // 캐시 만료 직후
    const promises = Array(100).fill().map(() => directFetch('key', fetchFn));
    await Promise.all(promises);
    console.log(`origin calls: ${originCalls}`);  // 100
}

// SWR + coalescing 있을 때
async function swrBench() {
    let originCalls = 0;
    const fetchFn = async () => {
        originCalls++;
        await sleep(100);
        return { data: 'x' };
    };
    
    const promises = Array(100).fill().map(() => swrFetch('key', fetchFn));
    await Promise.all(promises);
    console.log(`origin calls: ${originCalls}`);  // 1
    // 99개는 stale 응답 (또는 첫 fetch 결과를 공유)
}
```

### 실험 4: stale-if-error 동작 확인

```bash
# nginx에서 stale-if-error 적용
# /etc/nginx/conf.d/cache.conf
proxy_cache_path /tmp/cache levels=1:2 keys_zone=my_cache:10m;

server {
    location / {
        proxy_pass http://backend;
        proxy_cache my_cache;
        proxy_cache_valid 200 60s;
        
        # SWR 동작
        proxy_cache_background_update on;
        proxy_cache_use_stale updating error timeout
                              http_500 http_502 http_503 http_504;
        proxy_cache_lock on;        # request coalescing
        
        add_header X-Cache-Status $upstream_cache_status;
    }
}

# 테스트
$ curl -I http://localhost/api/foo
X-Cache-Status: HIT

# origin 죽이기
$ docker stop backend

# 다시 요청 — stale 응답
$ curl -I http://localhost/api/foo  
X-Cache-Status: STALE   ← origin 에러임에도 stale 응답
```

---

## 📊 측정

### SWR이 origin 부하/지연에 미치는 영향

```
환경: 100 RPS, max-age=10s, SWR=60s, origin 응답 ~100ms

[A] SWR 없음, must-revalidate
   origin RPS:        100 / 10 = 10 + 미스 burst
   p50 응답:           만료시점에 100ms, 나머지 1ms
   p99 응답:           300ms+ (lock contention)

[B] SWR 적용 + coalescing
   origin RPS:        ~0.1 (10초마다 1회)
   p50 응답:           1ms (캐시)
   p99 응답:           5ms
   stale 비율:         만료 직후 ~1초간 약간

→ origin 부하 100배 감소, p99 60배 개선
```

### SWR 구간 길이 선택

```
swr 값이 너무 짧음 (예: 1s):
  - 거의 항상 동기 갱신 필요
  - SWR 이득 없음 → must-revalidate와 비슷

swr 값이 너무 김 (예: 1d):
  - origin 사고 시 24시간 동안 옛 데이터 가능
  - "옛 데이터"라는 인지 못 함

권장 값 (web.dev 기준):
  자주 변하는 데이터 (뉴스, 가격) : max-age=60, swr=600
  중간 빈도 (article)            : max-age=300, swr=3600
  정적 자원                       : max-age=86400, immutable
```

### 같은 워크로드, 다른 정책

```
1만 사용자, 100 RPS, 같은 API:

정책                       p50    p99    origin RPS  stale 응답%
─────────────────────────────────────────────────────────────
no-cache                  100ms  500ms   100          0
max-age=60                1ms   100ms   1.7          0
max-age=60, must-revalid  1ms   100ms   1.7          0
max-age=10, swr=300       1ms   2ms     ~0.03        ~3%
                                                      ↑
                                              SWR 구간 응답 비율
```

---

## 🤔 트레이드오프

```
SWR 채택:
  ✅ p99 응답 시간 극단적 개선
  ✅ origin 부하 → 0 근접
  ✅ origin 일시 장애에도 사용자 영향 작음 (stale-if-error)
  ✅ 단일 헤더로 활성화 (구현 비용 작음 — CDN이 해줌)
  ❌ stale 응답 — 데이터 신선도 손해
  ❌ 갱신 타이밍 비결정적
  ❌ 캐시 무효화(purge)는 별도 필요 (SWR이 무효화를 대체하지 않음)
  ❌ 사용자별 응답(personalized)에는 부적합

must-revalidate 채택:
  ✅ 항상 신선한 데이터 보장 (304 가능)
  ✅ 일관성 강함
  ❌ 만료 후 모든 요청에 지연
  ❌ thundering herd 위험 (서버 측 추가 처리 필요)

no-cache (또는 짧은 max-age):
  ✅ 가장 단순, 가장 신선
  ❌ origin 부하 100%
  ❌ p99 지연 origin 응답시간에 묶임

SWR 적용 시 확인할 것:
  [a] 데이터가 *몇 초~몇 분 stale*해도 비즈니스 OK인가?
  [b] CDN이 request coalescing을 *키별로* 제대로 하는가?
       (Cloudflare 자동, Fastly 옵션, 셀프 호스팅 nginx에서는 proxy_cache_lock)
  [c] origin 갱신 실패 시 stale을 얼마나 더 쓸지(stale-if-error)?
  [d] 갱신 트리거 빈도가 origin이 감당 가능한가?
       (SWR 구간에 매 요청 트리거 vs N초 디바운싱)
```

### SWR과 invalidation의 관계

```
SWR ≠ invalidation 대체
  SWR: 시간 기반 자연 만료 + stale 허용
  invalidation: 이벤트 기반 명시적 무효화 (purge, ETag, etc.)

같이 써야 안전:
  - 일반 흐름: SWR로 신선도+지연 균형
  - 중요 갱신: purge API로 즉시 무효화
  
  예: 상품 가격 변경
     SWR: 60초 stale 허용 (가격은 분 단위로 살짝 늦어도 OK)
     긴급 할인 시작: purge API로 즉시 갱신
```

---

## 📌 핵심 정리

```
stale-while-revalidate = 읽기 응답의 비동기 갱신
  Cache-Control: max-age=N, stale-while-revalidate=M
  → N초간 fresh, 이후 M초간 stale 응답 + 백그라운드 갱신

4시간 축
  max-age              : fresh 구간 (origin 호출 없음)
  s-maxage             : 공유 캐시(CDN)의 max-age 오버라이드
  stale-while-revalidate: stale 응답 + 비동기 갱신 구간
  stale-if-error       : origin 에러 시 stale 응답 구간

SWR ≡ 읽기 쪽 write-back
  write-back(쓰기): "원본 동기 안 기다리고 캐시에 쓰고 즉시 응답, 나중에 원본"
  SWR    (읽기): "원본 동기 안 기다리고 캐시로 응답, 백그라운드 원본 갱신"
  → 같은 '비동기로 미루고 즉시 응답' 패턴의 dual

request coalescing이 필수 보호 메커니즘
  SWR 구간에 들어온 동시 요청 N개에 대해
  origin 호출은 1회로 통합
  → CDN이 키별 singleflight로 처리

CDN별 구현
  Cloudflare    : Cache-Control 자동 지원 + 자동 coalescing
  Fastly        : VCL에서 stale-while-revalidate 활성화
  CloudFront    : Origin Shield + cache behavior 설정
  AWS API GW    : 캐시 키 + TTL (SWR 직접 지원 약함)
  nginx (셀프)  : proxy_cache_background_update + proxy_cache_use_stale
                + proxy_cache_lock (coalescing)

같은 패턴의 동형성
  CPU 캐시 dirty line ─────┐
  InnoDB dirty page ───────┼─── "비동기 영속화 / 갱신"
  Redis AOF appendfsync ───┤
  HTTP SWR stale 응답 ──────┘
  
  모두 "동기 비용 vs 약간의 stale" 트레이드오프의 변형

다음 챕터 예고
  05 → Redis 영속성 — 메모리 캐시의 write-back 변형
       RDB (체크포인트) + AOF (WAL)이 InnoDB와 동형
```

---

## 🤔 생각해볼 문제

**Q1.** SWR이 적합하지 *않은* 시나리오를 셋 이상 떠올려보라. 어떤 공통점이 있는가?

**Q2.** Cloudflare처럼 *수천 개 edge*에서 동시에 SWR을 처리하면 어떤 일이 일어나는가? 한 origin에 대한 request coalescing은 *전 세계 단일 노드 수준*인가, *edge별*인가? 그 차이의 함의는?

**Q3.** SWR + ETag 조합이 가능하다. `If-None-Match`로 304를 받으면 SWR의 동작은 어떻게 달라지는가? "조건부 SWR"이 일반 SWR보다 좋은 점과 위험한 점은?

> 💡 **해설**
>
> **Q1.** 부적합 시나리오 예시: (a) *결제/잔액 표시*: 사용자가 결제 후 즉시 잔액을 확인하는 화면. 60초 stale이어도 결제 직전 잔액이 보이면 의심·환불 요청 발생. (b) *재고/좌석 예약*: 마지막 1석을 두 사용자에게 stale 응답으로 "예약 가능" 보여주면 오버부킹. (c) *권한/세션 상태*: 로그아웃했는데 stale 응답으로 "로그인 됨"이 보이면 보안 우려. (d) *법적 책임 페이지*: 약관, 개인정보처리방침의 새 버전. (e) *실시간 채팅/알림*: 1분 stale은 사용 경험 망침. (f) *개인화 응답*: 사용자별 캐시 키가 폭발해 효율 없음. 공통점: "stale이 *기능적* 또는 *법적* 문제를 만드는 경우". 즉 "데이터가 약간 늦어도 사용자 경험에 영향이 미미한가?"가 SWR 적용 가능성의 단일 질문이다. 또 한 가지: *동시 다른 사용자에게 다른 응답을 줘서는 안 되는* 경우(재고 같은 글로벌 카운터)는 본질적으로 캐시 자체가 부적합 → SWR도 부적합.
>
> **Q2.** Cloudflare edge는 200개+ PoP, PoP마다 수십 노드. 기본 request coalescing은 *각 노드 내*에서 일어난다. 따라서 같은 키에 대해 *전 세계 동시 갱신 요청이 노드 수만큼 일어날 수 있음*. 함의: (1) origin이 글로벌 트래픽 대비 노드 수배의 burst를 받을 수 있음 (수천 RPS도 가능). (2) Cloudflare는 *Tiered Cache / Origin Shield*로 보호 — 모든 edge가 한 "shield" PoP를 통과하게 해서 origin 호출을 거의 1로 압축. (3) AWS CloudFront의 Origin Shield도 같은 개념. (4) Fastly는 *Shielding*이라는 이름으로 같은 기능. 차이의 함의: shield 없이 SWR만 켜면 *글로벌 트래픽에 대한 origin 보호*가 약하다. SWR + Tiered Cache를 함께 켜야 진짜 보호. 또 shield PoP의 갱신 지연이 다른 PoP의 stale 시간을 좌우 → 글로벌 일관성에 추가 지연. 결국 SWR 자체보다 "어디서 coalescing이 일어나는가"가 운영 관점에서 더 중요.
>
> **Q3.** SWR + ETag 흐름: stale 응답을 즉시 반환 + 백그라운드로 `If-None-Match: <ETag>` 요청. origin이 (a) 304 응답 → 캐시 메타데이터(max-age) 갱신만, 본문 변경 없음. (b) 200 응답 → 캐시 갱신. 좋은 점: (1) 변경 없을 때 트래픽 거의 0 (304는 헤더만), (2) 갱신 비용 절감 → SWR을 더 길게 가져갈 수 있음, (3) origin이 변경 감지를 강제로 정확히 하게 됨. 위험한 점: (1) ETag 생성/계산 비용이 origin에 부담 (콘텐츠 해싱 또는 마지막 수정 시각 정확 유지 필요), (2) `Vary` 헤더 무시하면 다른 사용자의 응답을 잘못 캐싱, (3) 백엔드에서 동적 ETag(요청 시각 등 포함)를 무심코 사용하면 매번 200 → 304 이득 사라짐, (4) 304도 origin 호출이므로 origin 완전 셧다운 시 stale-if-error로 fallback 필요. 결론: ETag는 *변경 빈도가 낮고 origin이 ETag 정확성을 책임질 수 있을 때* 강력하나, 동적 콘텐츠나 부정확한 ETag 환경에서는 오히려 일반 SWR보다 복잡도가 커진다.

---

<div align="center">

**[⬅️ 이전: DB Buffer Pool](./03-db-buffer-pool.md)** | **[다음: Redis 영속성 ➡️](./05-redis-persistence.md)**

</div>
