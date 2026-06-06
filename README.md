<div align="center">

# 🧬 Caching & Memory Hierarchy Compared

**"캐시 무효화가 컴퓨터 과학의 2대 난제다 — 그 말의 정체"**

<br/>

> *"한 시스템의 캐시를 쓰는 것과, 모든 캐시가 같은 4문제(지역성·축출·쓰기·무효화)를 다르게 푼 것임을 아는 것은 다르다"*

CPU L1/L2/L3부터 InnoDB Buffer Pool, OS Page Cache, V8 Inline Cache, HTTP/CDN, Redis, React useMemo까지
**같은 4문제가 스택의 모든 레이어에서 어떻게 반복되는가** 라는 질문으로 캐싱의 본질을 끝까지 파헤칩니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-dev--book--lab-181717?style=flat-square&logo=github)](https://github.com/dev-book-lab)
[![Synthesis](https://img.shields.io/badge/Type-Synthesis-FF6B35?style=flat-square)](./README.md)
[![Layers](https://img.shields.io/badge/Layers-CPU→CDN-7F52FF?style=flat-square)](./README.md)
[![Docs](https://img.shields.io/badge/Docs-37개-blue?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

캐싱 자료는 넘쳐납니다. 하지만 대부분은 **"한 시스템(Redis만, 혹은 HTTP만)"** 에서 멈춥니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "Redis는 LRU로 축출합니다" | CPU 의사-LRU, InnoDB young/old sublist, Redis 샘플링 LRU, HTTP/CDN LRU+TTL, React useMemo 1슬롯이 *같은 아이디어의 변형*임을 나란히 본다 |
| "캐시 무효화가 어렵습니다" | MESI(하드웨어) ↔ V8 IC bust ↔ CDN purge ↔ DB 쿼리 캐시 ↔ React useMemo 의존성이 모두 *같은 일관성 문제*임을 매핑 |
| "메모리는 빠르고 디스크는 느립니다" | 레지스터 0 → L1 ~4 → DRAM ~200 → SSD ~100µs → 네트워크 ~ms — 6자릿수 지연 격차를 perf·DB·CDN으로 실측 |
| "캐시 만료에 주의하세요" | Cache Stampede / Thundering Herd 재현 — TTL 만료 순간 동시 요청이 원본으로 몰리는 패턴이 *모든 레이어*에서 동일함을 확인 |
| "HTTP 캐시 헤더를 쓰세요" | stale-while-revalidate가 DB의 더티 페이지·CPU의 write-back과 *같은 비동기 갱신 패턴*임을 본다 |
| "캐시는 빠르게 만듭니다" | 캐시는 *지역성의 활용 + 재계산 회피*라는 한 아이디어. 메모이제이션·JIT 코드 캐시·DNS 캐시까지 같은 원리 |
| 한 시스템 깊이 파기 | 4문제로 환원 + 스택 6레이어를 *나란히* + 같은 워크로드를 6레이어에서 측정 |

> **선행 학습 권장**: `computer-architecture-deep-dive`(CPU 캐시·MESI·false sharing), `linux-for-backend-deep-dive`(Page Cache), `database-internals`(InnoDB Buffer Pool), `redis-deep-dive`(캐시 그 자체), `v8-engine-deep-dive`(Inline Cache), `web-performance-deep-dive`(HTTP/CDN), `network-deep-dive`(HTTP 캐시 의미론). 이 레포는 그것들을 *가로지르는* 5번째 횡단 렌즈입니다.

---

## 🧬 이 레포의 정체 — 5번째 횡단 렌즈

```
4-Layer Stack을 가로지르는 횡단 비교(Synthesis) 5종:

  1. concurrency-models-compared   — 코루틴 ↔ 고루틴 ↔ async/await (언어 가로)
  2. memory-management-compared    — GC ↔ ARC ↔ RAII (메모리 회수 가로)
  3. type-systems-compared         — Kotlin ↔ Rust ↔ TypeScript (타입 가로)
  4. error-handling-compared       — 예외 ↔ Result ↔ option (오류 가로)
  5. caching-and-memory-hierarchy  ← 여기. 스택 레이어 가로 (CPU→OS→DB→Redis→CDN→앱)

다른 4개가 "언어/플랫폼"을 가로질렀다면,
이 레포는 "스택 레이어"를 가로지른다.
```

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![Why Cache](https://img.shields.io/badge/🔹_Ch1-캐싱이_어디에나-FF6B35?style=for-the-badge)](./why-caching-is-everywhere/01-memory-hierarchy.md)
[![Memory Hierarchy](https://img.shields.io/badge/🔹_Ch2-메모리_계층-7F52FF?style=for-the-badge)](./memory-hierarchy/01-latency-numbers.md)
[![Locality](https://img.shields.io/badge/🔹_Ch3-지역성-00C896?style=for-the-badge)](./locality-what-to-cache/01-temporal-locality.md)
[![Eviction](https://img.shields.io/badge/🔹_Ch4-축출-0052CC?style=for-the-badge)](./eviction-who-to-evict/01-eviction-universality.md)
[![Write Policy](https://img.shields.io/badge/🔹_Ch5-쓰기_정책-F7B500?style=for-the-badge)](./write-policy-and-consistency/01-write-policies.md)
[![Invalidation](https://img.shields.io/badge/🔹_Ch6-무효화-DC143C?style=for-the-badge)](./invalidation-the-hardest/01-ttl-vs-event.md)
[![Patterns](https://img.shields.io/badge/🔹_Ch7-패턴_실전-181717?style=for-the-badge)](./patterns-and-pitfalls/01-cache-patterns.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 🔹 Chapter 1: 캐싱이 어디에나 있는 이유

> **핵심 질문:** 왜 모든 컴퓨터 시스템이 결국 캐시를 만드는가?

<details>
<summary><b>메모리 계층, 지역성, 4문제 프레임, 비교 프레임까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 메모리 계층](./why-caching-is-everywhere/01-memory-hierarchy.md) | 레지스터→L1/L2/L3→DRAM→SSD→네트워크의 *6자릿수 지연 격차*, 왜 이 격차가 캐싱을 *강요*하는가 |
| [02. 지역성의 보편성](./why-caching-is-everywhere/02-universality-of-locality.md) | 시간·공간·분기 지역성, 하드웨어 분기 예측부터 사람의 행동 패턴까지 — 같은 통계적 가정 |
| [03. 캐시 = 4문제](./why-caching-is-everywhere/03-four-problems.md) | ① 무엇을 캐싱(지역성) ② 가득 차면 누구를(축출) ③ 쓰기는 어떻게(쓰기) ④ 원본 바뀌면(무효화) — 이 4문제가 모든 캐시를 환원한다 |
| [04. 컴퓨터 과학의 2대 난제](./why-caching-is-everywhere/04-two-hard-problems.md) | "캐시 무효화·이름짓기·off-by-one"이라는 *농담의 진실* — 무효화가 왜 본질적으로 어려운가 |
| [05. 비교 프레임](./why-caching-is-everywhere/05-comparison-frame.md) | 이 레포 전체에서 쓰는 *4문제 × 6레이어* 표 — 모든 캐시 사례를 같은 격자에 배치 |

</details>

<br/>

### 🔹 Chapter 2: 메모리 계층 — 지연 격차가 만드는 강요

> **핵심 질문:** 매 단계 ~10배 느려지는 계층이 왜 캐싱을 만드는가?

<details>
<summary><b>지연 숫자, 워킹 셋, 재귀 캐싱, 측정, 같은 그림까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 알아야 할 지연 숫자](./memory-hierarchy/01-latency-numbers.md) | 레지스터 0 → L1 ~4ns → L2 ~12ns → L3 ~40ns → DRAM ~200ns → SSD ~100µs → 네트워크 ~ms (Norvig/Dean) |
| [02. 워킹 셋](./memory-hierarchy/02-working-set.md) | 자주 쓰는 데이터가 캐시에 *맞으면 빠름*, 넘으면 *절벽*, 워킹 셋 크기가 만드는 cliff 그래프 |
| [03. 계층 간 재귀 캐싱](./memory-hierarchy/03-recursive-caching.md) | 각 층이 *바로 아래 층을 캐싱*하는 재귀 구조 — useMemo ← Redis ← DB BP ← Page Cache ← SSD |
| [04. 측정](./memory-hierarchy/04-measurement.md) | `perf`로 L1/LLC 미스율, MySQL Buffer Pool 히트율, CDN hit ratio — 같은 지표를 6레이어에서 |
| [05. 같은 그림](./memory-hierarchy/05-same-picture.md) | "느린 저장소 앞의 빠른 작은 저장소" — 모든 캐시가 이 한 줄 그림의 변형임을 본다 |

</details>

<br/>

### 🔹 Chapter 3: 지역성 — 무엇을 캐싱할 것인가

> **핵심 질문:** 캐시가 효과적인 *통계적 가정*은 무엇인가?

<details>
<summary><b>시간/공간/분기 지역성, 워크로드, 측정까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 시간 지역성](./locality-what-to-cache/01-temporal-locality.md) | "최근 본 건 또 본다" — LRU의 통계적 가정, 핫 키·핫 페이지·핫 함수가 *같은 현상* |
| [02. 공간 지역성](./locality-what-to-cache/02-spatial-locality.md) | "옆 것도 같이" — 캐시라인 64B, DB 페이지 16KB, HTTP 청크, CDN edge bundle이 *같은 prefetch* |
| [03. 분기 지역성](./locality-what-to-cache/03-branch-locality.md) | "같은 길로 갈 가능성" — CPU 분기 예측, V8 inline cache, HTTP request coalescing의 공통점 |
| [04. 워크로드 의존성](./locality-what-to-cache/04-workload-dependency.md) | 분석(스트리밍)·OLTP(랜덤)·웹(긴 꼬리)이 *각자 다른 지역성*을 요구 — 캐시 정책 선택의 근거 |
| [05. 측정](./locality-what-to-cache/05-measurement.md) | 같은 데이터의 *작업 순서를 바꿔* 히트율이 어떻게 바뀌는지 — 행 우선 vs 열 우선의 perf 비교 |

</details>

<br/>

### 🔹 Chapter 4: 축출 — 누구를 뺄 것인가

> **핵심 질문:** 같은 LRU 아이디어가 왜 6레이어에서 모두 다르게 구현되는가?

<details>
<summary><b>LRU·Clock·LFU·ARC·2Q·TinyLFU·의사-LRU, 매핑까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 축출의 보편성](./eviction-who-to-evict/01-eviction-universality.md) | 캐시는 *유한*하다 — 매번 누구를 뺄지 결정해야 하는 문제가 모든 레이어에 존재 |
| [02. LRU](./eviction-who-to-evict/02-lru.md) | "최근 안 쓴 것부터" — 가장 흔한 답, 이중 연결 리스트 구현, 그 *비용*과 락 경합 |
| [03. Clock](./eviction-who-to-evict/03-clock.md) | LRU의 *근사* — reference bit 한 비트로, OS Page Cache가 LRU 대신 Clock을 쓰는 이유 |
| [04. LFU·ARC·2Q·TinyLFU](./eviction-who-to-evict/04-lfu-arc-2q-tinylfu.md) | Redis(allkeys-lfu), MySQL(young/old), CDN(2Q 변형)이 LRU 한계를 *다르게* 보완 |
| [05. CPU 캐시 의사-LRU](./eviction-who-to-evict/05-pseudo-lru.md) | set-associative + 의사-LRU — *하드웨어 비용*이 진짜 LRU를 막은 이유 (트리 PLRU) |
| [06. 같은 알고리즘 매핑 표](./eviction-who-to-evict/06-mapping-table.md) | CPU/InnoDB/Redis/HTTP/CDN/React useMemo가 *각자 고른 축출 정책*을 한 표로 |

</details>

<br/>

### 🔹 Chapter 5: 쓰기 정책과 일관성

> **핵심 질문:** 캐시에 쓴 값을 *언제* 원본에 반영할 것인가?

<details>
<summary><b>write-through·write-back, CPU MESI, DB WAL, CDN SWR, Redis 영속성까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 쓰기 정책](./write-policy-and-consistency/01-write-policies.md) | write-through(즉시 원본) vs write-back(나중에) vs write-around(우회), 셋의 트레이드오프 |
| [02. CPU 캐시 쓰기](./write-policy-and-consistency/02-cpu-write-back.md) | write-back + dirty bit, MESI 프로토콜로 *멀티코어 캐시라인 일관성* (computer-arch 연결) |
| [03. DB Buffer Pool](./write-policy-and-consistency/03-db-buffer-pool.md) | 더티 페이지 + WAL의 *write-ahead* 원리, 체크포인트로 디스크 반영, fsync 비용 |
| [04. HTTP/CDN — SWR](./write-policy-and-consistency/04-http-cdn-swr.md) | stale-while-revalidate — 만료된 캐시를 *일단 응답하고 비동기로 갱신*, 지연-신선도 트레이드 |
| [05. Redis 영속성](./write-policy-and-consistency/05-redis-persistence.md) | RDB(스냅샷) / AOF(append-only) — 메모리 캐시를 *디스크로* 영속화하는 쓰기 정책의 변형 |

</details>

<br/>

### 🔹 Chapter 6: 무효화 — 가장 어려운 문제

> **핵심 질문:** "원본이 바뀌었으니 캐시를 버려라" — 이 한 문장이 왜 모든 레이어에서 어려운가?

<details>
<summary><b>TTL vs 이벤트, MESI, V8 IC bust, CDN purge, 앱 무효화, 동형성까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. TTL vs 이벤트 기반](./invalidation-the-hardest/01-ttl-vs-event.md) | 두 전략의 본질 — *시간 기반*(틀려도 곧 신선해짐) vs *이벤트 기반*(정확하지만 복잡함) |
| [02. MESI — 하드웨어 무효화](./invalidation-the-hardest/02-mesi-hardware.md) | 한 코어 쓰기 → 다른 코어의 *캐시라인 무효화*, M/E/S/I 4상태 전이 (computer-arch 연결) |
| [03. V8 Inline Cache bust](./invalidation-the-hardest/03-v8-ic-bust.md) | 객체 *hidden class* 변경 → IC 무효화, mono → poly → megamorphic 전이 (v8 연결) |
| [04. CDN purge](./invalidation-the-hardest/04-cdn-purge.md) | 원본 변경 → 엣지 무효화, *URL 기반* vs *태그 기반* purge, 전 세계 엣지 동기화 비용 |
| [05. 애플리케이션 무효화](./invalidation-the-hardest/05-application-invalidation.md) | React useMemo 의존성, MySQL 쿼리 캐시가 *폐기된 이유*, Spring `@CacheEvict`의 함정 |
| [06. 같은 문제, 다른 답](./invalidation-the-hardest/06-isomorphism.md) | MESI ↔ CDN purge ↔ IC bust ↔ useMemo deps가 *모두 같은 일관성 문제*임을 정렬 |

</details>

<br/>

### 🔹 Chapter 7: 패턴·안티패턴·실전

> **핵심 질문:** 캐시를 *제대로* 쓰는 패턴은 무엇이고, *어떻게* 고장 나는가?

<details>
<summary><b>cache-aside·read-through·write-back·write-around, stampede, 부정 캐시, 측정, 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 캐시 패턴](./patterns-and-pitfalls/01-cache-patterns.md) | cache-aside(가장 흔함)·read-through·write-back·write-around — 4가지 패턴의 *결정 트리* |
| [02. Cache Stampede](./patterns-and-pitfalls/02-cache-stampede.md) | TTL 만료 순간 *동시 요청 폭주* — singleflight, 확률적 조기 갱신, 락으로 해결 (모든 레이어 공통) |
| [03. 부정 캐싱](./patterns-and-pitfalls/03-negative-cache.md) | "없음"을 캐싱 — DNS, CDN 404, 앱의 *null 캐싱*, 잘못된 부정 캐시가 만드는 일관성 문제 |
| [04. 메트릭](./patterns-and-pitfalls/04-metrics.md) | 히트율·미스율·축출률·평균 지연 — *어디서나 같은 지표*, 6레이어에서 동시 관찰하는 법 |
| [05. 종합 실험](./patterns-and-pitfalls/05-end-to-end.md) | 같은 워크로드를 *6레이어(CPU/OS/DB/Redis/CDN/앱)*로 측정, 전체 히트율 = 각 층의 누적 |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "캐시 무효화가 왜 어렵나"의 본질을 알고 싶다 — 면접/실무 의문 해소 (2주)</b></summary>

<br/>

**Week 1 — 4문제 프레임과 무효화의 동형성**
```
Ch1-03  캐시 = 4문제
Ch1-04  컴퓨터 과학의 2대 난제
Ch6-01  TTL vs 이벤트 기반
Ch6-02  MESI — 하드웨어 무효화
```

**Week 2 — 다른 레이어가 같은 문제를 푸는 방식**
```
Ch6-03  V8 Inline Cache bust
Ch6-04  CDN purge
Ch6-05  애플리케이션 무효화
Ch6-06  같은 문제, 다른 답  (동형성 정리)
```

</details>

<details>
<summary><b>🔵 스택 전체의 캐싱을 원리로 이해하고 싶은 개발자 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 4문제 프레임 정착
Week 2  Chapter 2 전체 — 메모리 계층과 지연 격차
Week 3  Chapter 3 전체 — 지역성의 통계적 가정
Week 4  Chapter 4 전체 — 축출 알고리즘 동물원
Week 5  Chapter 5 전체 — 쓰기 정책과 일관성
Week 6  Chapter 6 전체 — 무효화의 동형성
Week 7  Chapter 7 전체 — 패턴, 안티패턴, 종합 실험
```

</details>

<details>
<summary><b>🔴 Cache Stampede·운영 사고를 만나본 백엔드/SRE (집중 코스)</b></summary>

<br/>

```
핵심 경로 (실측 위주)

Step 1  Ch1-03    4문제 — 어디가 어떤 문제인지 분류
Step 2  Ch4-02~04 LRU 변형들 — Redis/MySQL/CDN의 차이
Step 3  Ch5-01    쓰기 정책 — write-through vs write-back 결정
Step 4  Ch5-04    SWR — 신선도 vs 지연 트레이드
Step 5  Ch6-01    TTL vs 이벤트 — 무효화 전략 선택
Step 6  Ch7-01    cache-aside 결정 트리
Step 7  Ch7-02    Cache Stampede — 재현 후 singleflight로 해결
Step 8  Ch7-05    종합 — 6레이어 측정

각 문서의 "📊 측정" 섹션에서 perf·MySQL·Redis·curl의 실측 결과를 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식

모든 문서는 동일한 구조로 작성됩니다. 비교가 핵심이라 🔬 / 📊 섹션에서 *항상 여러 레이어를 나란히* 둡니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서를 읽고 나면 답할 수 있는 질문 |
| 🔍 **왜 이게 존재하는가** | 문제 상황과 4문제 중 어느 자리에 속하는가 |
| 😱 **흔한 오해** | Before — 한 레이어 경험만으로 일반화한 오류 |
| ✨ **올바른 이해** | After — 4문제 격자에서 위치를 보는 시각 |
| 🔬 **레이어 가로지르기** | CPU / OS / DB / Redis / HTTP / 앱을 *같은 표*에 |
| 💻 **실전 실험** | 같은 데이터·워크로드를 여러 계층에서 측정 (perf·MySQL·Redis·curl·DevTools·node --trace-ic) |
| 📊 **측정** | 히트율·미스율·축출률·지연 — 같은 지표로 비교 |
| 🤔 **트레이드오프** | 이 정책/패턴의 장단점, 다른 레이어 선택의 근거 |
| 📌 **핵심 정리** | 한 화면 요약 + 4문제 격자 채우기 |
| 🤔 **생각해볼 문제** | 개념을 더 깊이 이해하기 위한 질문 + 해설 |

---

## 🔬 검증 환경

> **스택 전체**에서 캐시를 동시 관찰. 멀티 도구 — `perf` / MySQL / Redis / `curl` / Chrome DevTools / `node --trace-ic`.

```yaml
# docker-compose.yml — 다층 캐시 실험
services:
  mysql:
    image: mysql:8.0
    environment: { MYSQL_ROOT_PASSWORD: root }
    command: --innodb-buffer-pool-size=128M
  redis:
    image: redis:7
    command: redis-server --maxmemory 100mb --maxmemory-policy allkeys-lru
  nginx:
    image: nginx:1.27          # HTTP 캐시 헤더 + 정적 캐싱
    ports: ["8080:80"]
```

```bash
# 같은 데이터를 각 레이어에서 캐시 동작 관찰 — 이 레포의 핵심 실험

# 1) CPU 캐시 (computer-arch 연결)
perf stat -e L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses ./app
# 행 우선 vs 열 우선 → 미스율 차이로 공간 지역성 증명

# 2) OS Page Cache (linux 연결)
free -h                                  # buff/cache 관찰
echo 3 > /proc/sys/vm/drop_caches        # 캐시 비우기
# 파일 읽기 1차(디스크) vs 2차(page cache) 시간 비교

# 3) DB Buffer Pool (database 연결)
SHOW ENGINE INNODB STATUS;               # buffer pool hit rate
SELECT * FROM information_schema.INNODB_BUFFER_POOL_STATS;

# 4) Redis (redis 연결)
redis-cli INFO stats | grep -E 'hits|misses|evicted'
# --maxmemory-policy 변경하며 히트율 변화 관찰

# 5) V8 Inline Cache (v8 연결)
node --trace-ic app.js                   # IC 상태 전이(mono → poly → mega)
# 같은 함수에 다른 형태 객체 전달 → IC bust 관찰

# 6) HTTP/CDN 캐시 (web-performance 연결)
curl -I https://...                      # Cache-Control / Age / X-Cache
# DevTools Network: from cache · from memory cache · from disk cache · CDN

# 7) Cache Stampede 재현
# Redis TTL 만료 순간 동시 요청 100개 → DB로 몰림 관찰
# → singleflight · 확률적 조기 갱신으로 해결

# 핵심: 같은 워크로드를 6레이어로 측정해 *각자의 히트율*과 *전체 히트율* 비교
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습 (이 비교의 입력 — 각 캐시의 깊이는 해당 레포로)
  computer-architecture-deep-dive    → CPU L1/L2/L3 · MESI · false sharing
  linux-for-backend-deep-dive        → Page Cache · vm.dirty_ratio · drop_caches
  database-internals                 → InnoDB Buffer Pool · WAL · 체크포인트
  redis-deep-dive                    → 캐시 그 자체 · 축출 정책 · 영속성
  elasticsearch-deep-dive            → filter cache · fielddata
  v8-engine-deep-dive                → Inline Cache · hidden class · IC bust
  web-performance-deep-dive          → HTTP 캐시 · CDN · SWR
  network-deep-dive                  → HTTP 캐시 의미론 · Vary · ETag

🤝 시너지
  react-internals-deep-dive          → useMemo / useCallback / React.memo
  compiler-deep-dive                 → 메서드 캐시 · JIT 코드 캐시 · 메모이제이션
  memory-management-compared         → 메모리 회수 ↔ 캐싱 (자원 경쟁의 양면)

🧬 수렴 (다른 횡단 비교들)
  concurrency-models-compared        → 언어를 가로 (코루틴 ↔ 고루틴 ↔ async/await)
  type-systems-compared              → 타입을 가로 (Kotlin ↔ Rust ↔ TS)
  error-handling-compared            → 오류를 가로 (예외 ↔ Result ↔ option)
  →  이 레포는 *스택 레이어*를 가로지른다
```

---

## 🙏 Reference

- ["Latency Numbers Every Programmer Should Know"](https://gist.github.com/jboner/2841832) — Peter Norvig · Jeff Dean
- *Computer Systems: A Programmer's Perspective* — Bryant & O'Hallaron (메모리 계층 chap 6)
- *Designing Data-Intensive Applications* — Martin Kleppmann (캐싱 패턴)
- ["ARC: A Self-Tuning, Low Overhead Replacement Cache"](https://www.usenix.org/conference/fast-03/arc-self-tuning-low-overhead-replacement-cache) — Megiddo & Modha
- ["TinyLFU: A Highly Efficient Cache Admission Policy"](https://arxiv.org/abs/1512.00727) — Einziger et al.
- [web.dev — HTTP 캐시 가이드](https://web.dev/articles/http-cache)
- [Redis Eviction Policies](https://redis.io/docs/latest/develop/reference/eviction/)
- [MySQL :: Buffer Pool](https://dev.mysql.com/doc/refman/8.0/en/innodb-buffer-pool.html)
- [V8 Blog — Inline Caches](https://v8.dev/blog/ic-megamorphic)
- 각 선행 레포의 참고자료

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with ❤️ by [Dev Book Lab](https://github.com/dev-book-lab)

<br/>

**"한 시스템의 캐시를 쓰는 것과, 모든 캐시가 같은 4문제(지역성·축출·쓰기·무효화)를 다르게 푼 것임을 아는 것은 다르다"**

</div>
