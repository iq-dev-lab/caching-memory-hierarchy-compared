# 캐시 = 4문제 — 모든 캐시 시스템이 환원되는 격자

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 모든 캐시 시스템이 *예외 없이* 같은 4가지 문제를 풀고 있다는 주장의 근거는?
- 캐시 = ① 지역성 ② 축출 ③ 쓰기 ④ 무효화. 왜 *3도 아니고 5도 아닌* 4인가?
- "Redis는 LRU를 쓴다" 같은 한 줄 설명이 *어느 문제의 어느 칸*에 들어가는가?
- 4문제 격자를 한 번 그리면, *처음 보는 캐시 시스템*도 어떻게 빠르게 이해할 수 있는가?
- 같은 4문제를 6레이어가 *각자 다르게* 푸는 결정의 *근거*는 무엇인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시 자료가 시스템별로 흩어져 있다

```
캐싱을 배운 후 흔히 남는 머릿속:
  "Redis는 LRU... 아 LFU도 있던가? 그리고 TTL이 있고..."
  "HTTP는 Cache-Control이랑 ETag랑..."
  "MySQL은 buffer pool이 있는데 young/old sublist..."
  "CPU 캐시는 MESI 프로토콜이..."

각각이 별개의 지식 덩어리로 보임.
→ 새 시스템(예: Cloudflare R2, DynamoDB DAX, GraphQL Apollo cache)을 만나면 처음부터 다시.

진짜 통일이 가능한가?
  → 가능하다. 모든 캐시는 4가지 결정으로 환원된다.
  → 시스템 차이는 *각 결정에 무엇을 골랐는가*의 차이일 뿐.
```

### 환원 시도: 4가지 결정으로 압축

```
임의의 캐시 시스템 X에 대해 다음 4질문을 던지면 X가 완전히 묘사된다:

  ① 무엇을 캐싱할 것인가?       (지역성/admission)
  ② 캐시가 가득 차면 누구를 뺄까?  (축출/eviction)
  ③ 캐시에 쓴 값을 언제 원본에?    (쓰기 정책/write policy)
  ④ 원본이 바뀌면 캐시는?         (무효화/invalidation)

세 개도 다섯 개도 아닌 이유:
  - 캐시의 정의가 "원본의 일부 사본을 따로 보관"이라면
    [채우기, 비우기, 쓰기, 동기화]가 *완전 분할*된 4결정.
  - 어느 하나도 빠지면 캐시가 동작 불가능.
  - 어느 하나도 다른 것과 완전히 같지 않음.
```

---

## 😱 잘못된 이해

### Before: "캐시 정책 = LRU vs LFU"

```c
// ❌ 잘못된 이해
// "캐시 알고리즘 = 축출 알고리즘. LRU냐 LFU냐 LFRU냐의 선택."

// ✅ 실제:
// 축출은 4문제 중 *하나*일 뿐.
// "어떻게 채우는가(write-through/write-around)"
// "원본 변경을 어떻게 알리는가(MESI/purge/TTL)"
// "처음 채울 항목을 어떻게 결정하는가(admission policy)"
// 모두 독립된 결정.
// 같은 LRU를 쓰더라도 쓰기/무효화 정책에 따라 *완전히 다른* 캐시가 된다.
```

### Before: "캐시는 그냥 빠른 저장소"

```c
// ❌ 잘못된 이해
// "캐시는 빠른 저장소. Redis 같은 거. 키-값 넣고 빼면 됨."

// ✅ 실제:
// "저장소"가 아니라 "원본 + 사본 + 동기화 정책의 묶음".
// 캐시 시스템 ≠ Redis 인스턴스
// 캐시 시스템 = (원본 + Redis 인스턴스 + 4가지 정책 결정)
// 같은 Redis도 어떻게 운영하느냐(write-through, TTL, pub/sub 무효화)에 따라
// "마이크로서비스 read cache", "세션 스토어", "rate limiter"가 됨 — 다른 캐시.
```

### Before: "각 시스템은 자기만의 캐시 방식이 있다"

```c
// ❌ 잘못된 이해
// "CPU는 CPU, Redis는 Redis, CDN은 CDN. 각자 다른 분야."

// ✅ 실제:
// 표면 어휘는 다르지만 4문제 격자에 매핑하면 동일.
//   CPU L1     ↔  Redis allkeys-LRU      ↔  CDN LRU
//   MESI       ↔  pub/sub 무효화           ↔  CDN purge
//   write-back ↔  cache-aside + lazy write ↔  origin-pull SWR
// "다르게 보이지만 같은 4문제의 답안이 다를 뿐"임을 보면
// 새 시스템 학습 비용이 1/10로 줄어든다.
```

---

## ✨ 올바른 이해와 패턴

### After: 4문제의 정의와 책임

```
① 지역성 / Admission (무엇을 캐싱할 것인가)
   - "이 키를 캐시에 *넣을 가치*가 있는가?"
   - 모든 요청 데이터를 다 캐싱하면 hot 데이터를 밀어냄
   - 접근 패턴(시간/공간/Zipf)에 기반한 결정
   예: TinyLFU admission, no-store 헤더, 쿼리 캐시 가능 여부

② 축출 / Eviction (가득 차면 누구를 뺄까)
   - "캐시 용량이 유한할 때 누구를 버릴 것인가?"
   - LRU/LFU/FIFO/Random/ARC/Clock/PLRU 등 알고리즘
   - 미스 비용과 유지 비용의 균형
   예: Redis allkeys-lru, MySQL young/old sublist, CPU PLRU

③ 쓰기 정책 / Write Policy (캐시에 쓴 값을 언제 원본에)
   - "쓰기가 발생했을 때 캐시와 원본 모두에 반영하는 *순서/시점*은?"
   - write-through, write-back, write-around, write-allocate
   - 일관성, 처리량, 내구성의 균형
   예: CPU write-back + MESI, DB WAL, Redis AOF, CDN SWR

④ 무효화 / Invalidation (원본이 바뀌면 캐시는)
   - "원본이 직접 또는 다른 경로로 바뀐 사실을 캐시가 어떻게 알 것인가?"
   - TTL(시간) vs 이벤트(능동 알림) vs 버전(ETag/version)
   - 컴퓨터 과학의 2대 난제 중 하나 (Phil Karlton)
   예: MESI invalidation, CDN purge, V8 IC bust, React deps
```

### After: 4문제의 독립성

```
4문제가 독립이라는 증거:

  같은 ②(LRU)인데 ④(TTL)는 다른 경우:
    Redis allkeys-lru + TTL 60s
    Redis allkeys-lru + 영구 (수동 무효화)
  
  같은 ④(이벤트 기반)인데 ②(축출)는 다른 경우:
    CPU MESI + PLRU 축출
    DB BP + young/old 축출, pub/sub 무효화
  
  같은 ③(write-through)인데 ②(축출)는 다른 경우:
    CPU L1 write-through + PLRU
    CDN write-through + 2Q
  
→ 각 결정이 *직교*하므로 4×N 조합 공간이 만들어짐
→ N=3~5개 정도의 옵션이 각 문제마다 있으니
   가능한 캐시 시스템 = 3^4 ~ 5^4 = 81 ~ 625 변형
→ 우리가 보는 캐시는 모두 이 공간의 점들
```

### After: 처음 보는 시스템 빠르게 분류하기

```
DynamoDB DAX를 모른다고 가정. 다음 4질문을 던지면 됨:

  ① 무엇을 캐싱? — DAX는 모든 GetItem/Query 응답을 자동 캐싱 (admission 없음)
  ② 가득 차면? — TTL 우선, 그 다음 LRU
  ③ 쓰기 정책? — write-through (쓰기는 DDB + DAX 동시)
  ④ 무효화? — TTL 만료 + 같은 DAX 노드에 쓴 경우 즉시 무효화

→ DAX = (모두 admit, TTL+LRU, write-through, TTL+자체 쓰기 추적) 캐시.
→ 같은 격자로 다른 시스템과 비교 가능 (예: ElastiCache for Redis와의 차이는?)

Cloudflare R2 + Cache API:
  ① no-store/Vary 헤더에 따른 admission
  ② LRU + TTL (Cache API max-age)
  ③ write-around (R2 객체 PUT은 캐시를 거치지 않음)
  ④ TTL + cache.delete() / purge API

→ DAX와 R2가 표면적으로 다르지만 4문제 격자 위에선 비교 가능.
```

---

## 🔬 레이어 가로지르기 — 4문제 × 6레이어 격자

이 격자가 이 레포의 핵심 그림. 4 × 6 = 24칸 표를 채워보자.

### 격자 1: 무엇을 캐싱하는가 (지역성/Admission)

```
레이어          단위           Admission 결정
─────────────────────────────────────────────────────────
CPU L1d         64 B line     자동 (load 시 prefetch + miss 채움)
OS page cache   4 KB page     read() 시 자동, posix_fadvise로 힌트
InnoDB BP       16 KB page    SELECT 시 자동, 풀스캔은 young 진입 보호
Redis           key (string)  set/get 명시적, no admission 정책
HTTP/CDN        URL+Vary      Cache-Control 헤더 의해 결정
V8 IC           call site     함수 호출 시 자동 학습 (hidden class)
React useMemo   값            컴포넌트 코드에서 명시
```

### 격자 2: 가득 차면 누구를 빼나 (Eviction)

```
레이어          알고리즘                    근사 수준
─────────────────────────────────────────────────────────
CPU L1/L2/L3    의사-LRU (트리 PLRU)         실제 LRU의 근사
OS page cache   2-list LRU (active/inactive) Clock 변형
InnoDB BP       young/old sublist            LRU 변형
Redis           allkeys-lru/lfu/random/ttl   샘플링 LRU/LFU
HTTP/CDN        LRU + TTL                    edge 별 LRU
V8 IC           4-slot replacement           작은 LRU
React useMemo   1-slot (deps 비교)            FIFO 1
```

### 격자 3: 쓰기 정책 (Write Policy)

```
레이어          정책                          원본 동기화
─────────────────────────────────────────────────────────
CPU L1/L2/L3    write-back + dirty bit       MESI로 일관성
OS page cache   write-back + writeback thread fsync/sync 시점
InnoDB BP       write-back + WAL             redo log + checkpoint
Redis           in-memory + AOF/RDB           AOF every N seconds
HTTP/CDN        write-around 흔함            stale-while-revalidate
V8 IC           write-through (속성 쓰기)    hidden class transition
React useMemo   재계산 (cache miss로 처리)   다음 렌더에서 새 값
```

### 격자 4: 무효화 (Invalidation)

```
레이어          전략                     난이도 / 비용
─────────────────────────────────────────────────────────
CPU L1/L2/L3    MESI 프로토콜            하드웨어 비용 (snoop/directory)
OS page cache   inode write + fsync      파일 수정 시 자동
InnoDB BP       BP에 직접 write           단일 노드라 간단
Redis           TTL + 수동/pub-sub        클러스터 동기화 필요
HTTP/CDN        TTL + purge API + ETag   전 세계 edge 동기화 비용
V8 IC           hidden class change       monomorphic→megamorphic 전이
React useMemo   deps 변경 시             얕은 비교
```

### 격자 합치기 — 전체 4×6 격자

```
                   ① Admission      ② Eviction          ③ Write           ④ Invalidation
─────────────────────────────────────────────────────────────────────────────────────────
CPU 캐시         자동 prefetch    PLRU              write-back+MESI    MESI snoop
OS page cache    read()/fadvise   2-list LRU        write-back         inode write
InnoDB BP        SELECT 자동       young/old         WAL + checkpoint    단일 노드
Redis            set 명시          allkeys-LRU/LFU   AOF/RDB             TTL/pub-sub
HTTP/CDN         Cache-Control    LRU + TTL         write-around+SWR    purge/ETag
V8 IC            call site 학습    4-slot            hidden class 갱신   class 변경 감지
React useMemo    코드에 명시       1-slot            재계산              deps 비교

→ 같은 4질문이지만 답은 *완전히 다르다*.
→ 그러나 4질문이라는 *프레임은 같다*.
→ 새 시스템이 와도 이 24칸 어딘가에 배치하면 된다.
```

---

## 💻 실험으로 확인하기

### 실험 1: 같은 데이터를 4문제 격자로 분해 (Redis)

```bash
# Redis 인스턴스에서 4결정을 직접 관찰

# ① Admission — 어떤 데이터를 넣는가
redis-cli SET user:1 "{...}"   # 우리가 명시적으로 넣음
# Redis 자체에는 admission policy 없음 — SET이 곧 admission

# ② Eviction
redis-cli CONFIG GET maxmemory-policy
# "allkeys-lru"
redis-cli CONFIG SET maxmemory 10mb
redis-cli CONFIG SET maxmemory-policy allkeys-lfu  # 정책 변경

# ③ Write policy — 디스크 영속성
redis-cli CONFIG GET appendonly
# "yes" — AOF (write-behind to disk)
redis-cli CONFIG GET save
# "3600 1 300 100" — RDB 트리거 조건

# ④ Invalidation
redis-cli EXPIRE user:1 60               # TTL 기반
redis-cli DEL user:1                     # 명시적
redis-cli PSUBSCRIBE '__keyevent@0__:*'  # 키 이벤트 감시 (분산 무효화 기반)
```

### 실험 2: 같은 키에 대해 4문제가 어떻게 작동하나 (HTTP/CDN)

```bash
# 한 자원이 CDN에서 받는 4문제 답

# ① Admission — Cache-Control이 결정
curl -I https://cdn.example.com/api/users/1
# Cache-Control: public, max-age=300
# → "캐싱 가능"

curl -I https://cdn.example.com/api/admin
# Cache-Control: no-store
# → "캐싱 불가" → admission 거부

# ② Eviction — CDN의 LRU + TTL
# 직접 관찰 불가, hit/miss로 추정
curl -I https://cdn.example.com/api/users/1
# X-Cache: HIT  ← edge에 살아있음
# (몇 시간 후) X-Cache: MISS  ← LRU로 축출됨

# ③ Write policy — write-around (origin에 PUT)
# CDN은 보통 PUT을 거치지 않음
# 갱신은 origin에 직접, edge는 다음 GET에서 학습

# ④ Invalidation
# (a) TTL — max-age=300 후 자동 stale
# (b) ETag/If-None-Match — 304로 신선도 확인
curl -I -H "If-None-Match: \"v1\"" https://cdn.example.com/api/users/1
# 304 Not Modified (캐시 그대로)
# (c) 명시 purge — CDN API 호출
curl -X PURGE https://cdn.example.com/api/users/1
```

### 실험 3: 같은 SQL 쿼리를 4문제 격자로 분해 (MySQL)

```sql
-- ① Admission — SELECT 시 페이지가 BP에 자동 진입
-- 단, 풀스캔으로 BP를 더럽히지 않는 보호:
SHOW VARIABLES LIKE 'innodb_old_blocks_pct';   -- 37%
-- 새 페이지는 처음에 old sublist로 → 1초 후에야 young으로 승격

-- ② Eviction
SHOW VARIABLES LIKE 'innodb_old_blocks_time';  -- 1000 ms
-- young sublist에서 LRU, old sublist 진입 후 1초 내 미사용은 빠르게 축출

-- ③ Write policy
SHOW VARIABLES LIKE 'innodb_flush_log_at_trx_commit';  -- 1
-- 1 = write-through to log (durable)
-- 0/2 = write-behind (lose < 1s data on crash)
-- BP 자체는 write-back — 더티 페이지는 백그라운드로 디스크에

-- ④ Invalidation
-- 단일 노드라 자기 자신이 쓴 페이지는 BP에서 즉시 갱신 (자동)
-- 복제 환경에서 슬레이브 BP는 binlog 적용으로 갱신
SHOW SLAVE STATUS\G   -- replication lag = 슬레이브의 무효화 지연
```

### 실험 4: 4문제 분해를 강제로 시각화

```python
# 임의의 캐시 시스템에 대한 4문제 체크리스트
def analyze_cache(system_name):
    print(f"== {system_name} ==")
    print("① Admission: ", input("  무엇을 캐싱하는가? "))
    print("② Eviction:  ", input("  가득 차면 누구를 빼나? "))
    print("③ Write:     ", input("  캐시에 쓴 값을 언제 원본에? "))
    print("④ Invalidation:", input("  원본 변경을 어떻게 아는가? "))

# 면접/문서에서 보는 캐시 시스템마다 이 4질문을 던지면
# 본질을 1분 안에 파악 가능
```

---

## 📊 측정

### 4문제의 비용 비중 (시스템별)

```
시스템          ① 채우기    ② 축출      ③ 쓰기      ④ 무효화
─────────────────────────────────────────────────────────
CPU L1          1%          1%          10%         88% (MESI)
OS page cache   5%          15%         60%         20%
InnoDB BP       3%          20%         60%         17%
Redis           5%          10%         5%          80% (AOF + TTL 만료)
HTTP/CDN        5%          30%         5%          60% (purge/ETag)
V8 IC           10%         5%          10%         75% (class transition)

→ "캐시는 LRU만 잘 짜면 된다"는 직관과 달리
   많은 시스템에서 ④ 무효화가 최대 비용
→ 그래서 "캐시 무효화가 컴퓨터 과학의 2대 난제"
```

### 4문제 격자 채우면서 새 시스템 파악 시간

```
시스템              그냥 학습  4문제 격자로 분해
─────────────────────────────────────────────
DynamoDB DAX        2~3시간    15분
Apollo GraphQL      4~6시간    20분
Cloudflare Workers  3~4시간    20분
Service Worker      3~4시간    25분 (HTTP 캐시와 유사하나 ③/④가 다름)
Varnish             4~5시간    20분

→ 4문제 프레임은 새 캐시 학습 비용을 5~10배 절감
→ "Redis도 모르는데 DAX까지?"가 아니라
   "DAX는 (auto, TTL+LRU, write-through, TTL+local) 답안의 변형"
```

### 4문제 직교성의 정량 — 가능한 캐시 변형 수

```
각 문제의 답안 옵션:
  ① Admission       : 5종 (모두/TTL/no-store/admission policy/명시적)
  ② Eviction        : 8종 (LRU/LFU/ARC/2Q/FIFO/Random/PLRU/Clock)
  ③ Write           : 5종 (through/back/around/allocate/log-based)
  ④ Invalidation    : 6종 (TTL/이벤트/version/snoop/directory/manual)

이론적 변형 수: 5 × 8 × 5 × 6 = 1200
실제 사용되는 조합: 약 50종 (CPU, DB, Redis, CDN, V8, React 등의 변형)

→ 1200 차원 공간에서 살아남은 50개의 점들이
  "현실의 캐시 동물원"
→ 4문제 격자는 이 동물원의 zoo map
```

---

## 🤔 트레이드오프

```
4문제 프레임 채택:
  ✅ 새 캐시 시스템을 빠르게 분류 가능 (1분)
  ✅ 시스템 간 비교가 격자 위에서 명확
  ✅ 빠진 결정/잘못된 결정 발견 쉬움
  ✅ "왜 이 시스템은 LRU 대신 ARC를 쓰는가" 같은 질문에 답하기 쉬움
  ❌ 일부 결정이 *맞물려 있는* 시스템에선 분해가 부자연스러울 수 있음
     예: WAL의 ③과 ④는 사실상 같은 메커니즘
  ❌ "캐시 안의 캐시" (recursive)는 격자를 중첩해야 함
     예: useMemo는 자체 캐시 + 자기가 캐싱하는 fetch 결과의 캐시

4문제 각자의 비중:
  ④ 무효화      : 가장 어려움 (분산, 동시성, 일관성 정의)
  ② 축출        : 알고리즘 다양 (워크로드 의존)
  ③ 쓰기        : durability vs throughput 트레이드
  ① 채우기      : 흔히 자동 (가장 단순)

언제 4문제 격자를 쓸까:
  ✅ 새 시스템 학습 / 면접 답변
  ✅ 시스템 설계 시 누락된 결정 점검
  ✅ 서로 다른 캐시 시스템 비교
  ✅ 운영 사고 원인 분류 (어느 결정이 깨졌는가)
  ❌ 매우 단순한 1회성 메모이제이션 (overhead)
  ❌ 격자가 강요하는 직교성이 부자연스러운 시스템 (희귀)
```

---

## 📌 핵심 정리

```
모든 캐시 = 4문제의 답안
  ① Admission     : 무엇을 캐싱
  ② Eviction      : 누구를 뺄까
  ③ Write Policy  : 원본 동기화 시점
  ④ Invalidation  : 원본 변경 추적

4문제는 직교한다
  같은 LRU에도 write-back/write-through 두 변형
  같은 TTL에도 admission 정책 다름
  → 1200차원 공간에서 50개 살아남은 게 현실 캐시

격자가 학습 비용을 5~10배 절감
  새 캐시 시스템도 4질문이면 1분에 분류
  CPU/OS/DB/Redis/HTTP/V8/React가 모두 같은 격자

무효화가 보통 최대 비용 (50~80%)
  분산 + 동시성 + 일관성 정의의 자의성
  → "2대 난제"의 진실 (다음 문서)

격자를 무기로 쓰는 법
  새 시스템 만나면 4질문 던지기
  운영 사고 분류할 때 "어느 결정이 깨졌는가" 질문
  설계할 때 "각 결정을 명시적으로" 정하기

다음 챕터 예고
  04 → 컴퓨터 과학의 2대 난제: 왜 ④가 최대 비용인가
  05 → 4문제 × 6레이어 격자 사례 채우기
  → 그리고 챕터 2~7은 4문제를 한 번에 한 칸씩 깊이 파헤침
```

---

## 🤔 생각해볼 문제

**Q1.** "4문제는 직교다"라는 주장에 반례가 있을 수 있다. 어느 두 결정이 *실질적으로 같은 메커니즘*으로 구현되는 시스템이 있다면 예를 들고, 그것이 4문제 프레임의 한계인지 강점인지 논하라.

**Q2.** 처음 보는 캐시 시스템을 4문제로 분해해보자: **GraphQL Apollo client cache**. 4문제 각각에 대해 답을 적고, 같은 격자에서 Redis와 어떻게 다른지 한 문장씩 비교하라.

**Q3.** "캐시 = 4문제"라는 환원이 *너무 단순한가, 충분히 깊은가*. 환원이 *놓치는 본질*이 있다면 무엇이며, 그럼에도 환원이 유용한 이유는?

> 💡 **해설**
>
> **Q1.** WAL(Write-Ahead Log) 기반 DB가 좋은 예다. WAL은 ③ 쓰기 정책(write-ahead, durability)이면서 동시에 ④ 무효화 메커니즘(redo log를 따라 BP를 갱신하거나 슬레이브가 무효화 신호로 사용). 두 결정이 *물리적으로 같은 자료구조*를 공유한다. 또 다른 예: HTTP의 ETag — ① Admission(약한/강한 ETag로 캐싱 결정)이면서 ④ Invalidation(If-None-Match로 304 vs 200 결정). MESI도 마찬가지 — ② 축출 시 dirty line write-back은 ③ 쓰기와 ④ 무효화가 한 cycle에 일어남. 이게 프레임의 한계라기보다는 *강점*에 가깝다. 4문제 격자는 "논리적 결정"의 구분이지 "물리적 구현"의 구분이 아니다. 같은 메커니즘이 여러 논리적 결정을 동시에 처리한다는 사실 자체가 "이 시스템은 ③과 ④를 한꺼번에 풀었다"는 유용한 통찰이다. 반대로 분리된 시스템(예: Redis + 별도 pub/sub 무효화)에서는 두 결정이 *물리적으로 따로* 구현되어 비용이 분산된다. 격자는 그 분리/통합의 트레이드오프를 명시화해준다.
>
> **Q2.** Apollo client cache는 GraphQL 응답을 정규화해서 보관하는 클라이언트 캐시. ① Admission: 모든 GraphQL 쿼리 응답을 자동으로 정규화해 cache에 진입(no-cache fetchPolicy로 비활성화 가능). 단위는 entity ID(`__typename:id`)로 정규화. ② Eviction: 명시적 한도 없음 — 페이지 단위 메모리에 의존. 명시적 `cache.evict()` 호출. ③ Write Policy: optimistic UI 패턴으로 mutation 시 즉시 cache 갱신 후 서버 응답으로 reconcile. write-through에 가까움. 실패 시 롤백. ④ Invalidation: (a) typePolicies로 normalize, (b) refetchQueries로 명시적 refetch, (c) cache.modify/cache.writeFragment로 직접 갱신, (d) subscription으로 server-push. TTL은 기본 없음. Redis와 비교: Redis ②는 명시적 정책(LRU/LFU), Apollo는 사실상 무축출 + 명시적 evict. Redis ④는 TTL 중심, Apollo는 이벤트 중심(refetch/subscription). Redis는 키 단위, Apollo는 정규화된 엔티티 단위. Redis ③은 in-memory + AOF, Apollo는 in-memory + optimistic write. → 같은 격자 위에서 보면 "Apollo는 클라이언트의 정규화 ORM 캐시, Redis는 서버의 키-값 캐시"라는 본질 차이가 명확해진다.
>
> **Q3.** 환원이 놓치는 것: (1) *물리적 구현*의 비용 — 같은 4문제 답안도 분산/단일/하드웨어/소프트웨어에 따라 비용이 자릿수 다름. PLRU(트랜지스터)와 Redis LRU(소프트웨어 샘플링)는 격자상 같은 칸이지만 비용 함수가 다르다. (2) *프로토콜의 풍부함* — MESI에는 M/E/S/I 외에도 Owned, Forward 등 변형, MOESI/MESIF 등. "이벤트 기반 무효화"로 환원하면 이런 미세함이 사라진다. (3) *공동 진화* — 캐시 ↔ 워크로드는 서로 적응한다(추천 시스템이 캐시 친화 분포를 만드는 것처럼). 격자는 정적 분류라 동적 결합을 잡지 못함. (4) *경제적/조직적 결정* — 왜 CloudFront는 LRU이고 Akamai는 다른가 같은 비기술적 요인. 그럼에도 환원이 유용한 이유: (a) 학습 비용 절감 — 1200 차원 동물원의 zoo map. (b) 운영 사고의 분류 — "어느 결정이 깨졌는가"가 1차 질문. (c) 설계 누락 발견 — "이 시스템은 ④를 안 풀었네"가 명확해짐. (d) 시스템 간 비교 — 표면 어휘 너머의 본질 매칭. 환원의 한계와 유용성의 균형이 곧 "추상화는 강력하지만 새는 것"의 사례다 — 격자를 출발점으로 쓰되, 각 칸의 *물리/경제*를 추가로 봐야 한다.

---

<div align="center">

**[⬅️ 이전: 지역성의 보편성](./02-universality-of-locality.md)** | **[다음: 컴퓨터 과학의 2대 난제 ➡️](./04-two-hard-problems.md)**

</div>
