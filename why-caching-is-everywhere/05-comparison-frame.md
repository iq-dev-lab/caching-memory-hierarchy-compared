# 비교 프레임 — 4문제 × 6레이어 격자, 이 레포 전체의 zoo map

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 이 레포의 *모든 챕터*가 어떤 격자 위에 배치되는가?
- 4문제 × 6레이어 = 24칸 표를 *처음 그리면* 어떤 모양인가?
- 각 칸에 무엇이 들어가는지 *대표적 답안*을 한 번에 볼 수 있는가?
- 챕터 2~7이 이 격자의 *어느 행/열*을 깊이 파헤치는지 미리 보자.
- 같은 격자에 *새 시스템(예: GraphQL 캐시, Cloudflare R2)* 을 어떻게 배치하나?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시 자료가 시스템별로 흩어져 비교 불가능

```
전형적 학습 경로:
  Redis 가이드 읽음 → "Redis는 이렇구나"
  HTTP 캐시 책 읽음 → "HTTP는 또 다르네"
  CPU 캐시 강의 들음 → "이건 너무 다른 세계"
  
각각이 별개의 지식 덩어리 → 비교 불가능 → 새 시스템 만나면 처음부터.

진짜 통일이 가능한가?
  → 가능하다. 4문제 격자 위에 모든 시스템을 배치하면
     "다르게 보이지만 같은 4질문의 답안 차이"가 명확해진다.
  → 이 문서가 그 격자를 *명시적으로 제시*한다.
```

### 이 레포의 정체: 격자 위의 6레이어 비교

```
다른 캐싱 책 / 자료:
  "한 시스템(예: Redis)을 깊이 파헤침"
  ↓
  세로축 깊이 (한 점)

이 레포:
  "6레이어를 4문제로 가로지름"
  ↓
  가로축 비교 (24칸 표)

→ "한 점의 깊이"는 선행 레포에서 (computer-arch, redis-deep-dive 등)
→ 이 레포는 "점들 사이의 패턴"
```

---

## 😱 잘못된 이해

### Before: "각 캐시는 자기 도메인의 특수성이 너무 강해 비교 무의미"

```
// ❌ 잘못된 이해
// "CPU 캐시는 하드웨어, Redis는 소프트웨어, CDN은 분산. 비교가 무리."

// ✅ 실제:
// 구현 매체와 *논리적 결정*은 다른 축이다.
// 같은 논리(LRU)가 트랜지스터(PLRU), 소프트웨어(Redis), 분산(CDN)에서 구현됨.
// 매체의 차이는 *비용 함수*만 바꾸고, 논리적 4문제는 동일.
// → 격자 비교는 매체를 추상화하고 *결정을 비교*함.
```

### Before: "격자가 너무 추상적이어서 실용성 없다"

```
// ❌ 잘못된 이해
// "표만 보면 무슨 의미인지 모르겠다. 실제로 도움 안 됨."

// ✅ 실제:
// 격자는 *처음 보는 시스템 분류 도구*.
// 새 캐시(DAX, R2, Apollo, Service Worker)를 만나면
//   4질문으로 1분 내 분류 → 비교 가능
// 운영 사고 났을 때 "어느 칸이 깨졌나" 1차 분류
// 설계할 때 "이 칸의 결정을 명시했나" 체크리스트
// → 추상이 아니라 *공구상자*
```

### Before: "격자에 안 맞는 시스템도 있을 것"

```
// ❌ 잘못된 이해
// "예외 케이스가 많아서 격자 자체가 불완전"

// ✅ 실제:
// 격자에 *안 맞는 시스템*은 흔히 "그 결정을 안 풀었을" 뿐.
//   예: 단순 메모이제이션은 ④ 무효화를 안 풀고 응용에 위임
//   예: CDN의 일부는 ① admission을 외부 헤더에 위임
// 빈 칸도 정보 — "이 시스템은 이 결정을 다른 시스템에 위임" 사실
// → 격자는 완전성 아닌 *명시성*의 도구
```

---

## ✨ 올바른 이해와 패턴

### After: 핵심 격자 — 4 × 6 = 24칸

```
이 레포 전체에서 사용할 비교 프레임:

                ① Admission       ② Eviction         ③ Write Policy        ④ Invalidation
─────────────────────────────────────────────────────────────────────────────────────────
1. CPU 캐시      자동 (load+
                  prefetcher)     PLRU (트리 의사-LRU) write-back + dirty   MESI snoop/directory
                                                       bit
─────────────────────────────────────────────────────────────────────────────────────────
2. OS Page       read()/mmap/      2-list LRU          write-back +         inode write +
   Cache         posix_fadvise     (active/inactive)    pdflush/writeback   fsync/msync
─────────────────────────────────────────────────────────────────────────────────────────
3. InnoDB        SELECT/INSERT     young/old sublist   WAL (redo log) +     단일 노드 자동 +
   Buffer Pool   자동 + 풀스캔     LRU                  체크포인트           복제는 binlog
                  보호 (old 진입)
─────────────────────────────────────────────────────────────────────────────────────────
4. Redis (캐시   클라이언트         allkeys-LRU/LFU/    in-memory + AOF/    TTL (EXPIRE) +
   패턴)         명시적 SET         random/ttl/         RDB (write-behind)   pub/sub +
                  (no admission     volatile-*           매뉴얼 DEL
                  policy)
─────────────────────────────────────────────────────────────────────────────────────────
5. HTTP/CDN      Cache-Control,     edge별 LRU + TTL    write-around         TTL (max-age) +
                  Vary 헤더에       (Akamai ARC 변형도   (origin에 PUT)       ETag/If-None-     
                  의한 결정          있음)               + stale-while-       Match +
                                                         revalidate           purge API
─────────────────────────────────────────────────────────────────────────────────────────
6. V8 IC /       함수 call site     4-slot LRU         write-through        hidden class 변경
   useMemo       자동 (mono/poly/   (poly의 한계)       (속성 쓰기 즉시)      자동 감지 → IC bust
                  mega 분류)        / useMemo는 1슬롯  / useMemo는 재계산   / useMemo는 deps 비교
─────────────────────────────────────────────────────────────────────────────────────────
```

### After: 격자 읽기 — 각 셀이 말하는 것

```
한 셀(레이어, 문제) = "이 시스템이 이 문제에 어떤 답을 골랐는가"

읽기 예: (Redis, ② Eviction)
  → "allkeys-LRU/LFU/random/ttl/volatile-* 중 하나"
  → 6레이어 중 *옵션이 가장 많은* 시스템 = 운영자에게 선택 부담
  → 다른 셀(CPU, ② Eviction = PLRU)은 옵션 없음 = 하드웨어 고정

가로 읽기 (한 시스템의 모든 결정):
  CPU 캐시 = (자동, PLRU, write-back+MESI, MESI)
  → 모두 자동, 운영자 개입 없음
  → 단점: 워크로드 튜닝 불가

  Redis = (명시 SET, 정책 선택, AOF/RDB 선택, TTL+pub/sub)
  → 모두 운영자 결정
  → 장점: 워크로드 맞춤, 단점: 잘못된 결정 비용

세로 읽기 (한 결정의 6레이어):
  ④ Invalidation 세로 =
    MESI snoop → inode write → 단일 노드 → TTL+pub/sub → TTL+purge+ETag → class 변경
  → 매체와 분산 정도에 따라 *비용/정확도 트레이드오프*가 변함
  → 같은 결정이 자릿수 비용 차이를 만듦
```

### After: 4문제 × 6레이어의 *대각선* 의미

```
같은 시스템의 4결정이 서로 *직교*인지 *얽혀있는지* 격자가 노출.

CPU 캐시 가로:
  PLRU(②)와 MESI(④)는 *물리적으로 같은 라인 상태*에 함께 있음
  → 한 결정이 다른 결정에 영향
  → 격자상 인접 칸이 *물리적으로 묶여 있음*

Redis 가로:
  allkeys-LRU(②)와 TTL(④)는 독립 메커니즘
  → 한 결정 바꿔도 다른 결정 영향 없음
  → 격자가 진짜 직교

→ 같은 격자라도 *시스템마다 셀 간 결합도가 다름*
→ 이게 운영의 복잡도를 만든다
```

---

## 🔬 레이어 가로지르기 — 격자에 새 시스템 배치하기

### 사례 1: DynamoDB DAX

```
새 시스템도 4질문이면 격자에 들어간다.

① Admission       : 모든 GetItem/Query 응답 자동 (no admission policy)
② Eviction        : TTL 우선, 그 다음 LRU
③ Write Policy    : write-through (쓰기는 DDB + DAX 동시)
④ Invalidation    : TTL + 같은 DAX 노드에 쓴 경우 즉시 무효화

→ Redis와 비슷한 행, 그러나 ③은 write-through (Redis는 application-level cache-aside)
→ ②는 TTL 우선 (Redis는 maxmemory-policy 우선)
→ 격자 위에서 *Redis의 변형*임이 명확
```

### 사례 2: Cloudflare R2 + Cache API

```
① Admission       : Cache-Control / Vary / no-store에 의한 결정 (HTTP와 유사)
② Eviction        : LRU + TTL (edge별)
③ Write Policy    : write-around (R2 PUT은 캐시를 거치지 않음)
④ Invalidation    : TTL (max-age) + cache.delete() / purge API

→ HTTP/CDN 행과 거의 동일
→ 새로운 시스템이지만 격자 위에선 "HTTP/CDN의 한 구현"
```

### 사례 3: GraphQL Apollo Client Cache

```
① Admission       : 자동 정규화 (모든 응답을 entity ID 단위로 진입)
                    fetchPolicy=no-cache로 비활성화 가능
② Eviction        : 명시적 한도 없음 (페이지 메모리 의존)
                    cache.evict(), cache.gc()로 수동
③ Write Policy    : optimistic UI (즉시 캐시 갱신, 서버 응답으로 reconcile)
④ Invalidation    : refetchQueries / cache.modify / cache.writeFragment /
                    subscription server-push

→ React useMemo 행과 가깝지만 더 풍부
→ 무효화 옵션이 매우 다양 (TTL은 거의 없고 이벤트 위주)
```

### 사례 4: Service Worker Cache (PWA)

```
① Admission       : 개발자가 명시 (caches.put / addAll)
② Eviction        : 브라우저 quota 기반 LRU + 명시 cache.delete
③ Write Policy    : write-around (네트워크 응답을 캐시에 쓰는 패턴)
④ Invalidation    : 명시 cache.delete + 새 SW 활성화 시 정리

→ HTTP 행에 가까우나 *클라이언트 측 명시 제어*
→ 같은 격자에서 "CDN과 useMemo 사이"
```

### 사례 5: 격자 위의 모든 시스템 정렬

```
④ Invalidation의 정밀도 ↑   ↑↑↑
                              MESI (~3ns, 코어 단위)
                              ↑
                              InnoDB BP (단일 노드, 자동)
                              ↑
                              V8 IC (함수 단위, 자동)
                              ↑
                              Apollo subscription (~10ms)
                              ↑
                              Redis pub/sub (~ms)
                              ↑
                              CDN purge (~초~분)
                              ↑
                              DNS TTL (~분~시간)
                              ↑
                              CDN TTL (~분~일)
④ Invalidation의 정밀도 ↓

→ "정밀도 vs 분산도 vs 비용"의 트레이드오프가 한 축에 정렬됨
→ 새 시스템 배치 시 이 축 위에 위치를 잡으면 빠르게 이해 가능
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 워크로드의 6레이어 측정

```bash
# 같은 데이터 접근을 6레이어에서 동시 관찰
# (Chapter 7-05 종합 실험의 예고)

# 워크로드: 1000명 사용자가 동시 GET /api/users/{id}
# id는 Zipf 분포 (상위 1%가 50% 요청)

# 1) HTTP/CDN 레이어
ab -n 100000 -c 100 https://cdn.example.com/api/users/1
# X-Cache hit ratio: 95%

# 2) Origin app → Redis
redis-cli INFO stats | grep -E 'keyspace_hits|keyspace_misses'
# hit ratio: 85% (CDN miss만 Redis까지 옴)

# 3) Redis miss → DB BP
mysql -e "SHOW STATUS LIKE 'Innodb_buffer_pool_read%'"
# BP hit ratio: 98% (Redis miss 중에서)

# 4) DB miss → OS page cache
free -h     # buff/cache 관찰

# 5) OS miss → SSD
iostat -x 1   # 디스크 IOPS

# 6) CPU 레벨 (각 응용 코드)
perf stat -e cache-misses,L1-dcache-load-misses ./app

# → 같은 요청이 6레이어 각각에서 다른 히트율
# → "전체 히트율 = 각 층의 누적"
# → 격자가 *측정 차원*도 됨
```

### 실험 2: 격자 채우기로 시스템 분류

```python
# classify_cache.py
SYSTEMS = ["DAX", "Apollo", "R2", "Varnish", "Service Worker"]
QUESTIONS = [
    "① Admission (무엇을 캐싱?)",
    "② Eviction (가득 차면?)",
    "③ Write Policy (쓰기는?)",
    "④ Invalidation (원본 변경 추적?)",
]

for sys in SYSTEMS:
    print(f"\n== {sys} ==")
    for q in QUESTIONS:
        ans = input(f"{q}: ")
    
# 표 출력
# | 시스템 | ① | ② | ③ | ④ |
# 채워보면 각 시스템의 본질이 한 표로 정렬됨
```

### 실험 3: 같은 결정의 6레이어 측정 — 무효화 지연

```bash
# ④ Invalidation의 6레이어 측정
# "원본을 바꾸고, 캐시가 깨끗해지기까지의 시간"

# CPU MESI
# 측정 도구 없음 (하드웨어 자동) — 보통 ~10ns

# OS Page Cache
echo "data" > /tmp/file
echo "new data" > /tmp/file
# 같은 프로세스의 read는 즉시 새 데이터 (inode 갱신)

# InnoDB BP
mysql -e "UPDATE users SET name='B' WHERE id=1; SELECT name FROM users WHERE id=1"
# 같은 트랜잭션 즉시 (1ns 수준)

# Redis
redis-cli SET user:1 A
redis-cli DEL user:1
# 같은 노드 즉시, 클러스터 다른 노드는 ~ms (pub/sub)

# CDN
curl -X POST https://api.cdn.com/purge ...
# 평균 1초, p99 30초

# 같은 결정(무효화)이지만 자릿수가 9단계 차이
```

### 실험 4: 격자 직교성 확인

```bash
# Redis에서 ②와 ④를 독립적으로 변경 가능한지 확인

# 같은 ②(allkeys-lru), 다른 ④
redis-cli CONFIG SET maxmemory-policy allkeys-lru
redis-cli EXPIRE user:1 60      # TTL 60s
redis-cli EXPIRE user:2 0       # 영구

# 같은 ④(TTL), 다른 ②
redis-cli CONFIG SET maxmemory-policy allkeys-lru
redis-cli CONFIG SET maxmemory-policy allkeys-lfu

# → ②와 ④가 진짜 직교
# → 격자가 분해 가능한 증거
```

---

## 📊 측정

### 격자 채워진 비교 표 (확장판)

```
                  ① Admission                ② Eviction              ③ Write Policy        ④ Invalidation
─────────────────────────────────────────────────────────────────────────────────────────────────
CPU L1d/L2/L3    자동 (64B line)             PLRU (트리)              write-back + dirty   MESI/MOESI/
                                                                       bit                  Directory
─────────────────────────────────────────────────────────────────────────────────────────────────
OS page cache    read/mmap/                 2-list LRU              write-back +         inode 변경
                  posix_fadvise                                       writeback thread     자동 + fsync
─────────────────────────────────────────────────────────────────────────────────────────────────
InnoDB BP        SELECT/INSERT 자동;         young/old sublist       WAL (redo log) +     단일 노드 자동;
                  old 진입으로 풀스캔보호       (LRU 변형)               체크포인트;            복제는 binlog
                                                                       fsync 비용
─────────────────────────────────────────────────────────────────────────────────────────────────
Redis            SET 명시; 옵션 NX/XX        allkeys-lru/lfu/        in-memory + AOF      TTL (EXPIRE) +
                                              random/ttl;            (always/everysec)    pub/sub keyspace
                                              샘플링 LRU(N=5)          RDB 스냅샷            notif + DEL
─────────────────────────────────────────────────────────────────────────────────────────────────
HTTP/CDN         Cache-Control,             edge LRU + TTL;          write-around;        TTL (max-age) +
                  Vary, no-store              일부 ARC/TinyLFU         SWR (stale-while-    ETag/If-None-
                                                                       revalidate)           Match + purge
─────────────────────────────────────────────────────────────────────────────────────────────────
V8 IC            함수 call site             4-slot LRU              hidden class 갱신    hidden class
                  자동 학습                   (mono/poly/mega)         (속성 쓰기)           변경 감지 →
                                                                                            IC bust
─────────────────────────────────────────────────────────────────────────────────────────────────
React useMemo    컴포넌트 코드에 명시        1-slot                  재계산                deps 얕은 비교
                                              (FIFO 1)
─────────────────────────────────────────────────────────────────────────────────────────────────
DynamoDB DAX     자동 (모든 응답)            TTL > LRU               write-through        TTL + 같은
                                                                                           노드 자동
─────────────────────────────────────────────────────────────────────────────────────────────────
Apollo Client    자동 정규화 (entity        명시 cache.evict/         optimistic UI        refetch/modify/
                  단위)                       cache.gc                 (write-through)      subscription
─────────────────────────────────────────────────────────────────────────────────────────────────
Service Worker   caches.put 명시            quota LRU + 명시         write-around         명시 delete +
                                              cache.delete                                 SW 활성화 정리
─────────────────────────────────────────────────────────────────────────────────────────────────
```

### 격자에서 발견되는 패턴

```
패턴 1 — 매체별 ② Eviction 선택
  하드웨어:    PLRU (논리는 단순, 비용 최저)
  단일 노드:   LRU 정확 (메모리 메타데이터 감당 가능)
  분산 캐시:   LRU 근사 (샘플링, 글로벌 락 회피)
  매우 큰 캐시: TinyLFU 등 admission policy 추가

패턴 2 — 분산도별 ④ Invalidation 선택
  단일 코어 :  Snoop bus  (즉시, ns)
  단일 노드 :  자동 (즉시, ~ns)
  같은 DC   :  pub/sub (~ms)
  글로벌    :  TTL + purge (~초~분)

패턴 3 — 비용 함수별 ③ Write Policy 선택
  내구성 요구 :  WAL/AOF (write-ahead)
  처리량 요구 :  write-back (지연 쓰기)
  단순성 요구 :  write-through
  비용 최소화 :  write-around (캐시 안 더럽힘)

→ 격자가 *시스템 설계의 결정 공간*을 노출
```

### 챕터 매핑 — 이 레포의 격자 vs 챕터

```
Chapter             격자의 어느 부분
──────────────────────────────────────
Ch1 (이 챕터)       전체 격자 프레임 정착
Ch2 메모리 계층      세로 축 (6레이어)의 *지연 격차*
Ch3 지역성          ①의 *통계적 가정*
Ch4 축출            ②의 6레이어 비교 (가로축)
Ch5 쓰기 정책        ③의 6레이어 비교 (가로축)
Ch6 무효화          ④의 6레이어 비교 (가로축)
Ch7 패턴            격자 셀들의 *결합 사용*

→ Ch4~6은 격자의 *세로 한 열을 6레이어로 비교*
→ Ch2~3은 격자의 *축* 자체를 깊이 다룸
→ 모든 챕터가 격자 위 어딘가에 정착
```

---

## 🤔 트레이드오프

```
격자 프레임 채택:
  ✅ 6레이어 비교가 한 표로 가능
  ✅ 새 캐시 시스템도 4질문이면 분류
  ✅ 운영 사고 / 설계 / 면접 모두에 활용
  ✅ 시스템 학습 비용 5~10배 절감
  ❌ 일부 시스템은 셀 간 결합이 강해 직교성이 약함
     (예: WAL는 ③과 ④를 동시에)
  ❌ 격자가 모든 본질을 잡지는 못함
     (물리적 구현 비용, 워크로드 적응 등)

격자에 *과의존*하지 말 것:
  - 격자는 *분류 도구*지 *설계 알고리즘*이 아님
  - 각 셀의 *깊이*는 선행 레포에서 보충
    (computer-arch, redis-deep-dive 등)
  - 격자 외 차원 (비용, 운영 부담, 생태계)도 결정에 들어감

격자를 무기로 쓰는 법:
  ✅ 새 시스템 만나면 즉시 4질문으로 분류
  ✅ 운영 사고 분류: "어느 셀이 깨졌나"
  ✅ 설계 시 체크리스트: "이 셀의 결정을 명시했나"
  ✅ 시스템 간 비교: "같은 셀의 다른 답을 비교"
  ❌ 격자가 모든 답을 준다고 믿지 말 것
```

---

## 📌 핵심 정리

```
이 레포의 단 하나의 그림: 4문제 × 6레이어 격자
  세로:  CPU / OS / DB / Redis / HTTP/CDN / V8(JS)
  가로:  ① Admission / ② Eviction / ③ Write Policy / ④ Invalidation
  24칸의 각 답이 시스템의 본질

격자 위에서 모든 캐시 시스템 분류
  CPU L1, OS page cache, InnoDB BP, Redis, HTTP/CDN, V8 IC, React useMemo,
  DAX, R2, Apollo, Service Worker, Varnish — 모두 같은 격자

격자가 노출하는 패턴
  ② 매체별 : PLRU(HW) → LRU 정확(단일) → 샘플링(분산) → TinyLFU(거대)
  ④ 분산별 : Snoop(코어) → 자동(노드) → pub/sub(DC) → TTL+purge(글로벌)
  ③ 비용별 : WAL(내구) / write-back(throughput) / write-through(단순)

이 레포의 챕터 매핑
  Ch1 → 격자 프레임 정착 (이 챕터)
  Ch2 → 세로축(레이어)의 지연 격차
  Ch3 → ①의 통계적 가정
  Ch4 → ②의 6레이어 비교 (한 가로행)
  Ch5 → ③의 6레이어 비교
  Ch6 → ④의 6레이어 비교 (가장 어려운 행)
  Ch7 → 격자 셀들의 결합 사용 (패턴)

격자의 한계도 명시
  셀 간 결합이 강한 시스템 (WAL = ③ + ④)
  물리적 비용은 격자가 안 잡음
  운영/조직/비용은 다른 차원

격자는 *추상*이 아니라 *공구*
  새 시스템 분류, 사고 분류, 설계 체크리스트로 일상 사용
```

---

## 🤔 생각해볼 문제

**Q1.** 본 격자를 사용해 *처음 보는 캐시 시스템*을 분류해보자: **Kafka의 page cache 사용 패턴**. Kafka는 자체 캐시를 두지 않고 OS page cache를 적극 활용한다. 4문제 격자에서 어떻게 배치되는가? 그리고 그 선택의 *근거*는 무엇인가?

**Q2.** "격자가 노출하는 패턴 — ② 매체별: PLRU → LRU 정확 → 샘플링 → TinyLFU"의 *발견적 가치*는 무엇인가? 새 시스템(예: edge compute 캐시, RISC-V CPU의 L4)을 설계할 때 이 패턴이 어떤 결정의 *기본값*을 제안하는가?

**Q3.** 격자의 한계 — *셀 간 결합*이 강한 시스템을 만나면 4문제 분해가 부자연스러울 수 있다. WAL 외에 또 어떤 예가 있는가? 격자 프레임을 *확장*하거나 *대체*해야 할 시점은 언제인가?

> 💡 **해설**
>
> **Q1.** Kafka는 흥미로운 경우다 — *자체 캐시를 안 두고* OS page cache에 위임한다. 격자 분해: ① Admission: 별도 정책 없음. 메시지를 append-only 로그에 쓰면 OS가 자동으로 page cache에 진입(write를 통해). 컨슈머의 read도 OS가 자동 readahead로 prefetch. ② Eviction: OS의 2-list LRU에 위임. Kafka 자신은 시간 기반 또는 크기 기반 *세그먼트 폐기* (log retention)만 함. ③ Write Policy: write-through to page cache (즉시), page cache는 write-back to disk(커널이 결정). Kafka가 fsync를 제어하는 옵션(acks=all + min.insync.replicas + log.flush.interval.ms)이 ③의 튜닝점. ④ Invalidation: Kafka는 *append-only immutable log*라 무효화 자체가 거의 없음 — 세그먼트 폐기가 유일. 이게 천재적인 부분: ④를 *데이터 모델로 회피*. 근거: Kafka의 워크로드는 (a) sequential read/write가 압도적, (b) 같은 데이터를 *여러 컨슈머가 다른 속도로* 읽음(공유 캐시가 효과적), (c) immutability로 무효화 회피. 자체 캐시를 만들면 page cache와 중복 → 두 번 메모리 차지. OS에 위임하면 zero-copy(`sendfile`)로 디스크→네트워크 직송 가능. 격자에서 보면 "Kafka는 ①②③을 OS에 위임하고 ④를 데이터 모델로 회피한 캐시 시스템"이라는 본질이 한 줄로 드러난다.
>
> **Q2.** 패턴의 발견적 가치는 "캐시의 *물리적 제약*이 어떤 알고리즘을 강요하는가"의 휴리스틱. **새 시스템 설계 시 기본값 제안**: (a) edge compute 캐시(예: Cloudflare Workers KV) — 분산도가 글로벌이고 노드당 메모리가 GB급 → 패턴에 따르면 "샘플링 LRU + TinyLFU admission"가 자연스러운 기본값. 실제 Cloudflare는 LRU + 인기도 기반 admission을 씀. (b) RISC-V L4 캐시(가상) — 하드웨어, 매우 큼(예: 1GB) → 패턴 상 "PLRU는 너무 정밀도 떨어짐, 그렇다고 정확 LRU는 비용 폭발" → 중간 답으로 set-associative + 인기도 카운터(LFU의 하드웨어 변형) 제안. 실제 일부 server-class CPU의 LLC가 이 방향. (c) 분산 인메모리 DB 캐시 — 단일 노드 1TB → "정확 LRU + 글로벌 락"은 불가, "샘플링 LRU(N=5)"가 Redis 사례에서 검증됨. 이 패턴은 알고리즘 선택의 *복잡도-비용 곡선*을 미리 그려준다 → 새 시스템에서 "어디쯤에 있을지" 직관 제공. 또 "왜 우리 시스템에서 정확 LRU가 안 되는가"의 *반증 없이는 정확 LRU를 시도하지 말라*는 메타 휴리스틱.
>
> **Q3.** 셀 간 결합이 강한 다른 예: (1) **CRDT 기반 캐시** — ②와 ④가 같은 메커니즘. 각 노드의 캐시는 자체 evict하고, 다른 노드의 update를 *병합*으로 흡수(무효화 = 병합). ②와 ④가 사실상 한 알고리즘. (2) **Event-sourcing의 read model** — ③ write가 곧 ④ invalidation. 이벤트가 도착하면 read model 갱신, 따로 무효화 메시지 없음. (3) **MVCC** — ④ invalidation이 ②와 합쳐짐. 옛 버전은 무효화되지 않고 *살아있되 가시성에서 제외*. VACUUM(②)이 ④를 함께 처리. (4) **Bloom filter + 캐시** — ① admission이 ④ invalidation의 기능을 일부 수행("이 키는 *없을 가능성*이 0이 아니면 캐시 미스로 처리"). **격자 확장 시점**: (a) 셀 간 결합이 너무 강해 분해가 *오해를 만들 때* — 격자가 "각자 풀어야 할 4문제"라고 암시하는데 실제는 *통합 풀이*. (b) 새 차원이 결정적으로 중요해질 때 — 예: 캐시의 *프라이버시*(GDPR, 다른 사용자에게 누설 금지)는 4문제로 안 잡힘. (c) 워크로드 적응이 결정의 일부일 때 — 정적 결정이 아니라 동적 자동 조정(예: ARC). 격자 *대체*보다는 *추가 축*으로 보완하는 게 자연스럽다 — "결합도", "프라이버시", "적응성"을 격자 옆에 추가하면 더 풍부한 분류. 결국 모든 추상화는 새는 것이지만, 격자는 *출발점*으로 여전히 강력하다.

---

<div align="center">

**[⬅️ 이전: 컴퓨터 과학의 2대 난제](./04-two-hard-problems.md)** | **[홈으로 🏠](../README.md)**

</div>
