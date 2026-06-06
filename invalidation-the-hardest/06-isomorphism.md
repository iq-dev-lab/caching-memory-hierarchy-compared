# 같은 문제, 다른 답 — 6레이어 무효화의 동형성

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- MESI, V8 IC bust, CDN purge, React deps, @CacheEvict, DB Query Cache가 *왜 같은 문제*인가?
- 같은 문제임에도 *왜 답이 6가지로 갈라졌는가* — 각 레이어가 어디서 어떤 절충을 했나?
- 분산 시스템 무효화의 *세 가지 공통 구조*: 변경 감지 / 영향 식별 / 전파+동시성
- "캐시 무효화가 컴퓨터 과학의 2대 난제"라는 농담의 *진짜 의미*
- 다음 챕터(패턴·안티패턴)로 가는 다리

---

## 🔍 왜 이게 존재하는가

### 문제: 6가지 무효화 사례를 *한 격자에 배치*하면 무엇이 보이는가

```
챕터 1~5에서 본 무효화 사례들:

  01 TTL vs 이벤트       — 두 전략의 본질
  02 MESI                — 하드웨어
  03 V8 IC bust          — 언어 런타임
  04 CDN purge           — 글로벌 인프라
  05 useMemo / @CacheEvict — 애플리케이션

이 5가지가 *각자 다른 답*을 낸 것 같지만,
실은 *같은 세 가지 구조적 질문*에 답하고 있다:

  Q1. 원본이 변경되었음을 *어떻게 감지*하는가?
  Q2. 변경의 영향을 받는 캐시 항목을 *어떻게 식별*하는가?
  Q3. 영향받는 캐시들에 *어떻게 전파*하는가? (분실/순서/race 처리 포함)

이 세 질문에 어떻게 답했느냐가 각 사례의 정체성.
```

---

## 😱 잘못된 이해

### Before: 각 레이어는 *완전히 다른 문제*를 푼다

```
# ❌ 잘못된 이해
# "MESI는 CPU 영역, CDN purge는 네트워크 영역,
#  useMemo는 프론트엔드 영역 — 다 별개의 문제다"

# ✅ 실제:
# 모두 "원본 변경을 캐시에 반영하기"라는 *단일 문제*다.
# 다른 답이 나온 이유는 *제약 조건*이 달랐기 때문:
#   MESI: ns 단위 동기, 같은 다이 내 통신
#   V8 IC: 같은 프로세스 내, lazy 허용
#   CDN: 전 세계 분산, 비동기 허용
#   useMemo: 단일 컴포넌트, 매 렌더 평가
```

### Before: "캐시 무효화가 어렵다"는 그냥 농담이다

```
# ❌ 잘못된 이해
# "Phil Karlton의 농담일 뿐. 실제로는 알고리즘으로 해결됨"

# ✅ 실제:
# 농담의 정체는 "분산 시스템에서 완벽한 무효화는 *이론적으로 불가능*에 가깝다"는 사실.
# CAP 이론: 강한 일관성(C) + 가용성(A) + 분할 내성(P)을 동시에 못 줌.
# 캐시는 어디나 분산이고(같은 칩 내 코어조차) AP를 택할 수밖에 없다.
# → eventual consistency를 받아들이고 *얼마나 빨리 도달하느냐*만 차이.
```

### Before: 정답인 한 가지 무효화 전략이 있다

```
# ❌ 잘못된 이해
# "이벤트 기반이 정답이다 — TTL은 그저 게으름"
# 또는: "TTL이 안전하고 단순하니까 항상 그게 낫다"

# ✅ 실제:
# *제약 조건*에 따라 답이 다르다.
# 도달 보장이 강하면 이벤트 기반.
# 도달 보장이 약하면 TTL 안전망 필수.
# 보통은 *하이브리드* — 이벤트 + TTL 백업.
```

---

## ✨ 올바른 이해와 패턴

### After: 6레이어 무효화의 마스터 격자

```
┌──────────────┬────────────────┬────────────────┬────────────────┬─────────────┐
│ 레이어        │ Q1. 변경 감지  │ Q2. 영향 식별  │ Q3. 전파+동시성 │ 정확성       │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ CPU MESI     │ store 명령     │ 캐시라인 주소  │ bus snoop      │ 강 (HW 보장) │
│              │ 가로채기        │ (64B)         │ 클럭 단위 sync │             │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ V8 IC bust   │ hidden class   │ 그 객체를      │ lazy           │ 강 (호출 시  │
│              │ transition     │ 캐싱한 IC slot │ (다음 호출 시) │  보장)       │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ HTTP ETag    │ origin 응답의  │ URL+ETag       │ 클라가 조건부  │ 강 (304 응답)│
│              │ ETag 변경      │                │ GET            │             │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ CDN purge    │ origin이 명시  │ URL or         │ 100~300 PoP   │ 약           │
│              │ purge API 호출 │ Surrogate-Key  │ 비동기 전파    │ (eventual)  │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ Redis        │ DEL/SET 호출   │ key            │ 단일 노드 즉시 │ 중           │
│ (cache-aside)│                │                │ 클러스터: 슬롯 │ (race 있음)  │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ @CacheEvict  │ 메서드 호출    │ 메서드+인자 키 │ AOP 인터셉터   │ 약           │
│              │                │                │ (분산은 PubSub) │ (누락 위험)  │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ React useMemo│ deps reference │ 그 useMemo     │ 매 렌더 비교   │ 강 (정확한   │
│              │ 변경            │ 호출 사이트    │ (1슬롯)         │ deps 시)    │
├──────────────┼────────────────┼────────────────┼────────────────┼─────────────┤
│ DB Query     │ 모든 DML       │ 그 테이블의    │ 전역 mutex     │ 정확하나     │
│ Cache (5.7)  │ INSERT/UPDATE  │ 모든 캐시 쿼리 │ 동기 즉시      │ 비용 큼       │
└──────────────┴────────────────┴────────────────┴────────────────┴─────────────┘
```

### After: 세 가지 공통 구조

```
모든 무효화 시스템 = 다음 세 구성 요소의 조합

[1] 변경 감지 (Change Detection)
    - 원본 변경을 *언제* 알 수 있는가?
    - 자동(HW/runtime이 감지) vs 명시(개발자가 호출)
    - 동기(즉시) vs 비동기(나중에)

[2] 영향 식별 (Impact Identification)
    - 변경 1개가 어떤 캐시 항목들을 stale로 만드는가?
    - 점(point) vs 집합(set) vs 모두(all)
    - 인덱스 기반 vs 태그 기반 vs 텍스트 매칭

[3] 전파 + 동시성 (Propagation & Concurrency)
    - 다수 캐시 노드에 *어떻게* 전달하는가?
    - 동기 vs 비동기
    - at-most-once vs at-least-once vs exactly-once
    - 분실/지연/race 처리
```

### After: 트레이드오프의 동형

```
모든 레이어가 같은 *세 축의 트레이드오프*

  도달 보장 ──────────── 비용/지연
   ▲                       ▲
   │                       │
   │      [MESI]           │
   │       ⨯               │
   │                       │
   │                       │
   │ [V8 IC] [ETag]        │  비용
   │   ⨯      ⨯            │
   │                       │
   │                       │
   │ [@CacheEvict]         │
   │  [CDN purge]          │
   │     ⨯  ⨯              │
   │                       │
   └───────────────────────┘
      약           강

강한 도달 보장 = 통신 비용 + 동기 대기
약한 도달 보장 = 도달 못 했을 때 대비 (TTL 안전망 + versioning)
```

---

## 🔬 레이어 가로지르기

### "원본"이 무엇인가 — 6가지 답

```
레이어                   "원본"의 정체
─────────────────────────────────────────────────────
CPU MESI                메모리의 64B 캐시라인
OS Page Cache           파일시스템의 inode + 페이지
DB Buffer Pool          디스크의 페이지
Redis cache-aside       DB의 row(들)
HTTP/CDN                origin server의 응답
React useMemo           deps 배열의 값들 (= 부모 props/state)
V8 IC                   객체의 hidden class
@Cacheable              DB의 row + 비즈니스 로직
DNS                     authoritative name server의 record
```

핵심: 캐시는 *원본의 사본*이다. 원본이 단일하고 명확할수록 무효화가 쉽다.

### "변경"이 무엇인가 — 6가지 답

```
레이어                   "변경"의 정체            감지 메커니즘
────────────────────────────────────────────────────────────────────
CPU MESI                store 명령                bus가 가로챔
V8 IC                   hidden class transition   객체 수정 시 자동
HTTP                    origin 응답의 ETag 다름   클라가 조건부 GET
CDN                     origin이 purge API 호출   API 받음
Redis                   앱이 DEL/SET 호출         호출 받음
@CacheEvict             메서드 호출               AOP가 가로챔
useMemo                 deps reference 변경       매 렌더 비교
```

### "전파"가 어떻게 다른가 — 6가지 답

```
레이어                   전파 메커니즘            도달 보장
────────────────────────────────────────────────────────────
CPU MESI                bus snoop                강 (HW)
V8 IC                   lazy (호출 시 확인)       강 (단일 프로세스)
HTTP                    조건부 GET (304)          강 (요청마다)
CDN purge               비동기 fan-out            약 (eventual)
Redis Pub/Sub invalidate Pub/Sub broadcast        약 (at-most-once)
@CacheEvict (분산)      Pub/Sub or 명시 호출      약
useMemo                 매 렌더 동기 비교         강 (단일 컴포넌트)
DB Query Cache (5.7)    전역 mutex 잡고 즉시      강 (단일 인스턴스)
```

### 정확성 vs 비용 종합

```
                정확성          비용             공간
─────────────────────────────────────────────────────────────
MESI            매우 강         높음(HW)         같은 다이
V8 IC           강              낮음             프로세스 내
HTTP ETag       강              낮음(RTT 있음)   웹 전체
CDN purge       약-중           중-높            글로벌
Redis           중              낮음             클러스터
@CacheEvict     약              낮음             앱 클러스터
useMemo         강              매우 낮음        렌더 트리
DB Query Cache  강              매우 높음        DB 인스턴스
                                ↑ 그래서 죽음

관찰: 공간이 커질수록 정확성을 유지하기 위한 비용이 *기하급수적* 증가
```

---

## 💻 실험으로 확인하기

### 실험 1: 6레이어를 *동시에* 측정 (한 워크로드)

```bash
# 시나리오: GET /products/42 요청 1만 회
# 무효화 이벤트: 1분에 1회 상품 가격 수정

# 각 레이어의 hit rate와 stale window 측정

# Layer 1: CPU L1/L2/L3
$ perf stat -e cache-misses,cache-references ./app
# → cache miss rate 약 5%

# Layer 2: V8 IC
$ node --trace-ic app.js 2>&1 | grep -c 'megamorphic'
# → mega 전이 횟수

# Layer 3: HTTP/CDN
$ curl -I https://.../products/42 | grep -i 'cf-cache-status'
# → HIT / MISS / STALE

# Layer 4: Redis
$ redis-cli INFO stats | grep -E 'hits|misses'
# → hit rate 약 95%

# Layer 5: DB Buffer Pool
mysql> SHOW ENGINE INNODB STATUS\G
# → Buffer pool hit rate 99%

# Layer 6: 애플리케이션 (Spring @Cacheable)
# Prometheus metric: spring.cache.gets{result="hit"}
# → hit rate 약 90%

# 무효화 이벤트 (price update) 후 각 레이어의 stale window:
#   L1/L2/L3:   ~ns
#   V8 IC:      다음 호출 시 ~μs
#   HTTP CDN:   ~수 초 (s-maxage)
#   Redis:      DEL 후 ~ms (단일 노드)
#   DB BP:      페이지 dirty 마킹 ~ms
#   @Cacheable: AOP 통과 후 ~ms
```

### 실험 2: 같은 무효화 패턴을 6레이어에서

```
패턴: "값을 5번 쓰고 5번 읽는다. 다른 actor가 동시에 1번 쓴다."

CPU 레벨:
  Core A: write, write, ..., read (5+5)
  Core B: write 1번
  → MESI: Core A의 라인이 I 됨, 다음 read에서 miss → Core B의 M에서 가져옴

V8 IC 레벨:
  function f가 hidden class X의 객체를 5번 받음
  객체에 키 추가 → hidden class Y
  function f가 다시 호출됨 → IC bust (mono → poly)

HTTP/CDN 레벨:
  CDN에 캐싱된 응답을 5번 GET, 5번 GET 더
  origin에서 데이터 변경 → purge API 호출
  다음 GET은 origin으로 (MISS)

Redis 레벨:
  GET 5번 (hit), 다른 actor의 SET → DEL → GET 5번 (miss → DB → set)

DB Buffer Pool 레벨:
  같은 페이지 5번 SELECT (BP hit), 다른 트랜잭션의 UPDATE → 페이지 dirty
  다음 SELECT는 BP에서 (페이지가 있으니 hit지만 새 값)

@Cacheable 레벨:
  getUser(42) 5번 hit, evict 호출, 다음 getUser(42) miss

→ 모든 레이어가 "변경 후 첫 읽기는 miss"라는 같은 모양
→ 단 *변경 감지*가 어떻게 됐는지가 다름
```

### 실험 3: stale window 비교

```python
# 의사 실험: 같은 데이터 갱신을 트리거하고 각 레이어의 stale window 측정

import time

def measure_stale_window(layer):
    # 1) 캐시에 값 X를 저장
    cache.set('k', 'X')
    
    # 2) 백그라운드에서 원본 갱신 + 무효화 트리거
    update_origin('k', 'Y')
    invalidate(layer, 'k')   # MESI는 자동, CDN은 purge, Redis는 DEL, ...
    
    t0 = time.time()
    
    # 3) 캐시 읽기를 반복하며 'Y' 보일 때까지 측정
    while cache.get('k') != 'Y':
        time.sleep(0.001)
    
    return time.time() - t0

# 결과 (전형적):
# layer            stale_window
# ───────────────────────────────
# CPU MESI         ~10ns (사실상 0)
# V8 IC            ~1μs (다음 호출)
# Redis (단일)     ~1ms (네트워크)
# Redis Cluster    ~수십 ms
# CDN              ~30s (p99: 분 단위)
# @CacheEvict      ~1ms (단일 노드), 영원 (분산 누락 시)
# DB Query Cache   ~수 ms
```

---

## 📊 측정

### 6레이어 무효화 특성 매트릭스

```
지표                MESI    V8 IC   HTTP    CDN     Redis   @Cache  useMemo
─────────────────────────────────────────────────────────────────────────────
stale window p50    ns      μs      RTT     초       ms      ms      0
stale window p99    ns      μs      RTT     분       ms      ms      0
도달 보장           강       강      강      약      중      약      강
공간 범위           die     proc    web     글로벌  cluster cluster  컴포넌트
자동도              완전    완전    반자동  명시    명시    반자동  반자동
무효화 비용         낮음    낮음    중       높음    낮음    낮음    매우 낮음
이득 (캐시 hit)     매우 큼  큼      매우 큼  매우 큼 매우 큼 큼      중-큼
```

### 무효화 비용의 *기하급수적 증가*

```
범위                  같은 다이      웹             글로벌
                      (MESI)        (HTTP)         (CDN)
─────────────────────────────────────────────────────────
무효화 메시지 1개당    ~10ns         ~10ms (RTT)    ~10s (전파)
실패 확률            ~0             네트워크 일시    p99: 분 단위
보장 강도            강             ETag로 매번     eventual

비용은 *거리에 비례*하는 게 아니라 *거리에 기하급수적*
이게 "캐시 무효화가 어렵다"의 정량적 근거
```

### 같은 워크로드의 무효화 패턴별 비용 (가상 측정)

```
워크로드: 10k req/s, 핫 데이터 90%, 1분당 1회 변경

전략 1: TTL 60s (시간 기반)
  hit rate     : 99.97%
  stale window : 평균 30s
  stampede 위험: 높음 (만료 동시)
  운영 단순도  : 매우 단순

전략 2: 이벤트 기반 invalidate
  hit rate     : 99.99%
  stale window : ~10ms (정상)
  운영 복잡도  : 모든 쓰기 경로 추적
  실패 위험    : 누락 시 영원한 stale

전략 3: 하이브리드 (TTL 5분 + 이벤트)
  hit rate     : 99.99%
  stale window : ~10ms (정상), 최대 5분 (이벤트 분실)
  운영 복잡도  : 중간
  실패 안전망  : TTL

전략 4: cache key versioning
  hit rate     : 99.99%
  stale window : ~0 (atomic version)
  운영 복잡도  : version 관리
  특징        : 무효화 자체가 없음

→ 4번이 이상적이지만 *version을 어디서 관리*하느냐가 새 문제로 이동
→ 본질적 어려움은 사라지지 않음
```

---

## 🤔 트레이드오프

```
강한 일관성 (MESI 식):
  ✅ 정확성 보장
  ✅ 개발자가 무효화 의식 안 해도 됨
  ❌ 비용 큼 — 좁은 공간에서만 가능
  ❌ 분산되면 사실상 불가능

약한 일관성 + 안전망 (CDN, 분산 캐시):
  ✅ 확장 가능
  ✅ 부분 실패 견딤
  ❌ stale window 본질적
  ❌ "충분히 신선" 정의가 도메인마다 다름

versioning (무효화 우회):
  ✅ race 없음
  ✅ 분산 환경에 자연스러움
  ❌ version 관리가 새 문제
  ❌ 동적 데이터엔 적용 어려움

레이어별 적합한 전략
  하드웨어 (MESI):         강한 일관성 (자동)
  언어 런타임 (V8 IC):     lazy 강한 일관성
  웹 캐시 (HTTP):          ETag + max-age 하이브리드
  글로벌 분산 (CDN):       태그 purge + TTL + SWR
  분산 캐시 (Redis):       cache-aside + Pub/Sub + TTL
  애플리케이션:            도메인 지식 기반 invalidate + versioning
```

### 결정 트리 (총괄)

```
질문 1: 캐시가 *어디서 어디까지* 분산되어 있는가?
  같은 칩    → 하드웨어가 알아서 (MESI)
  같은 프로세스 → 런타임/라이브러리 (V8 IC, useMemo)
  여러 노드  → 분산 캐시 전략 (Redis, @Cacheable)
  글로벌    → CDN purge + 안전망

질문 2: 변경 경로가 *모두 식별 가능*한가?
  YES → 이벤트 기반 가능
  NO  → TTL 또는 versioning 필수

질문 3: 도달 보장이 얼마나 필요한가?
  강    → MESI식 동기 통신, 비용 감수
  약    → eventual + TTL 안전망

질문 4: 비용 vs 이득
  무효화 비용 > 캐시 이득 → 캐시 폐기 (MySQL Query Cache의 교훈)
```

---

## 📌 핵심 정리

```
모든 무효화는 *같은 세 질문*에 답한다
  Q1. 원본 변경을 어떻게 감지하는가
  Q2. 변경의 영향을 어떻게 식별하는가
  Q3. 영향받는 캐시에 어떻게 전파하는가

답이 6가지로 갈라진 *세 가지 축*
  공간: 같은 다이 → 글로벌
  자동도: HW 자동 → 개발자 명시
  도달 보장: 강함 → 약함 (TTL 안전망 필요)

핵심 패턴들의 동형
  MESI ≅ V8 IC ≅ useMemo ≅ ETag : 강한 일관성 (좁은 공간)
  CDN purge ≅ Redis ≅ @CacheEvict : 약한 일관성 (분산)
  cache versioning : 무효화 우회 (어디서나 적용 가능)
  TTL : passive 안전망 (모든 약한 일관성의 보완)

"컴퓨터 과학의 2대 난제"의 진짜 의미
  분산 시스템에서 완벽한 무효화는 *CAP에 의해 불가능*
  AP를 선택할 수밖에 없음 → eventual consistency
  "얼마나 빨리 도달하느냐"만 차이
  → 농담이 아니라 *정량적 사실*

무효화 비용 vs 캐시 이득
  무효화가 캐시 이득을 압도하면 캐시는 죽는다
  MySQL Query Cache의 죽음이 사례
  애플리케이션이 도메인 지식으로 선별 캐싱하는 게 효과적

레이어를 가로지르는 통찰
  모든 캐시 = "느린 저장소 앞의 빠른 작은 저장소" (Ch2)
  모든 캐시 = 4문제(지역성·축출·쓰기·무효화)의 답 (Ch1)
  무효화 = 4문제 중 *가장 어려운*
  → 이것이 6장의 주제

다음 챕터 (Ch7) 예고
  4문제 + 동형성 위에 *실전 패턴*
  cache-aside, read-through, write-back, write-around
  cache stampede, 부정 캐싱
  종합 실험: 6레이어를 한 시스템에서
```

---

## 🤔 생각해볼 문제

**Q1.** "MESI가 가장 강한 무효화 보장을 준다"는 명제가 *분산 시스템에서 흉내 낼 수 없는* 본질적 이유 셋을 들어라.

**Q2.** cache key versioning은 "무효화를 푸는 게 아니라 *우회*한다"고 했다. 이 우회가 사실은 *문제를 다른 곳으로 옮긴 것*인데 — 어디로 옮긴 것이고, 그곳에선 어떻게 해결되는가?

**Q3.** "캐시 무효화가 컴퓨터 과학의 2대 난제"라는 농담은 *분산 시스템의 어떤 정리*를 압축한 것인가? 이 정리에 비추어 "완벽한 무효화"가 본질적으로 어떤 의미에서 불가능한가? 또 — 그럼에도 우리가 *실용적으로 잘 살아가는* 방법은 무엇인가?

> 💡 **해설**
>
> **Q1.** (1) **물리적 거리와 시간**: MESI는 같은 다이 위에서 클럭 단위(ns)로 동작한다. 분산 시스템은 빛의 속도 한계로 km 단위에서 ms 단위 통신이 본질적. ns vs ms는 6자릿수 차이 — "동기 보장"의 의미가 다르다. (2) **메시지 분실/지연/순서 뒤집힘**: MESI는 bus가 메시지 분실 없고 순서 보장. 분산 시스템은 TCP라도 일부 패킷 손실 + 큐 지연 + 재정렬 가능. exactly-once는 본질적으로 어렵다(2PC 같은 합의 프로토콜 필요). (3) **부분 실패**: MESI는 한 코어가 죽으면 시스템 전체 다운(의미 있음). 분산 시스템은 일부 노드 죽고 나머지 살아 있음 → "어디까지가 무효화 도달인가" 정의 자체가 어려움. Byzantine fault tolerance가 별도 분야로 존재하는 이유. 추가로 (4) **시간 동기화**: MESI는 단일 클럭 도메인. 분산은 NTP 정확도 ms 수준 — "동시에"라는 개념이 약함. Lamport timestamp, vector clock, hybrid logical clock 같은 도구들이 이를 보완하지만 완전 해결은 불가.
>
> **Q2.** cache key versioning은 "어떤 캐시가 stale인지" 결정 문제를 *"버전 번호가 무엇인지" 결정 문제*로 옮긴다. 옮긴 후의 양상: (a) **버전을 결정하는 단일 권위(authority)가 필요** — 보통 원본(DB) 또는 별도 서비스. (b) 그 권위는 *작은 데이터*(버전 번호 하나)만 다루므로 *이번엔 일관성을 보장하기 쉽다*. atomic INCR(Redis), single-row write(DB), version vector 등. (c) 캐시는 단지 버전을 *키에 박는다* — 무효화 결정을 회피하고 *항상 새 버전을 fetch*하는 식. 옮긴 곳에서의 해결: (1) **권위가 단일 노드면 일관성 쉬움** — DB의 row update는 트랜잭션으로 atomic. (2) **권위가 분산이면 다시 같은 문제 발생** — 그러나 *작은 데이터*라 합의가 가능 (예: etcd, Consul, Raft). (3) **버전이 monotonic** — 한 번 증가하면 안 줄어들기에 순서 문제 단순화. (4) **옛 버전 캐시는 자연 사멸** — TTL 또는 LRU로 흘러나감, 명시 삭제 불필요. 결국 versioning은 *큰 데이터의 무효화 = 작은 데이터의 일관성*으로 환원하는 패턴이고, 작은 데이터는 분산에서도 다루기 쉽다. 단점은 (a) 권위 노드의 부하 (b) 옛 버전 캐시의 공간 낭비 (c) 버전 자체를 *어떻게 모든 캐시 클라이언트가 알 것인가*가 다시 작은 문제로 남음 (TTL로 짧게 버전 정보 캐싱하는 게 일반적).
>
> **Q3.** 농담의 정체는 **CAP 정리(Brewer)**의 압축이다: 네트워크 분할(P)이 일어날 수밖에 없는 분산 시스템에서, 강한 일관성(C)과 가용성(A)을 동시에 가질 수 없다. 캐시는 본질적으로 분산이고(같은 칩 안의 멀티코어조차 분산의 한 형태) 가용성이 핵심이므로(가용 안 한 캐시는 의미 없음) → 강한 일관성을 포기한다 → eventual consistency 모델. 더 깊이는 **FLP 불가능성 정리(Fischer-Lynch-Paterson)**: 비동기 네트워크에서 *결정론적 합의는 불가능*. 즉 "모든 캐시가 동시에 무효화되었음을 모든 노드가 합의하는 것"은 비동기 환경에서 본질적으로 불가능. 이게 "완벽한 무효화의 본질적 불가능성"의 이론적 근거. 그럼에도 실용적으로 잘 살아가는 방법: (1) **약한 일관성을 명시적으로 받아들임** — "5초 stale 허용"이라고 SLA에 적기. (2) **TTL 안전망** — 도달 못 한 invalidate를 시간이 자동 정정. 모든 분산 캐시의 기본. (3) **버전/세대 번호** — 큰 데이터 일관성을 작은 데이터 일관성으로 환원. (4) **stale-while-revalidate** — 사용자에게 stale 응답 + 백그라운드 갱신. 지연 0, 신선도는 시간이 정정. (5) **도메인 지식 기반 선별 캐싱** — *변경 적은 데이터만* 캐싱, 자주 변하는 건 그냥 원본 쳐. MySQL Query Cache의 죽음에서 배운 교훈. (6) **race를 *받아들이고* 멱등 디자인** — 어쩌다 stale을 받아도 사용자 작업이 무너지지 않게 (예: optimistic concurrency control). 결론: 농담은 *정량적 사실*이고, 우리는 *완벽한 무효화를 포기하고 충분히 좋은 무효화를 추구*하는 식으로 산다. 캐시 무효화가 어렵다는 인정 자체가 좋은 시스템의 출발점이다.

---

<div align="center">

**[⬅️ 이전: 애플리케이션 무효화](./05-application-invalidation.md)** | **[홈으로 🏠](../README.md)**

</div>
