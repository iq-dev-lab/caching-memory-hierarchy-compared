# 애플리케이션 무효화 — useMemo, @CacheEvict, MySQL Query Cache의 죽음

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- React의 `useMemo` 의존성 배열은 *정확히 무엇*을 비교하며 왜 그런가?
- Spring의 `@CacheEvict`가 "메서드 단위"라는 한계가 왜 본질적인 함정인가?
- MySQL Query Cache는 왜 *기능으로 추가됐다가 결국 제거*되었는가?
- 애플리케이션 레이어에서 *cache key versioning*이 자주 등장하는 이유는?
- 이 모든 사례가 어떻게 같은 "무효화 비용 vs 캐시 효과"의 트레이드오프 위에 있는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 비즈니스 로직 레이어에서도 캐시 무효화가 필요하다

```
하드웨어/네트워크 레이어:
  CPU MESI, V8 IC, CDN purge — 시스템이 자동 또는 인프라가 제공

애플리케이션 레이어:
  React 컴포넌트 메모이제이션
  Spring 메서드 결과 캐싱
  ORM의 second-level cache
  DB 쿼리 캐시
  → "이 계산 결과/조회 결과를 캐싱하고 *언제 무효화할까*?"
  → 개발자가 직접 결정해야 한다 (자동화 어려움)
```

이 레이어가 가장 까다로운 이유: *원본*이 무엇인지 자체가 불명확하다.

```
예: "장바구니 총합" 계산 결과 캐싱
  - 원본: 장바구니의 항목들? + 각 상품 가격? + 적용 쿠폰? + 사용자 등급?
  - 어떤 변경이 캐시를 무효화해야 하는가?
  - "장바구니 총합" 캐시는 어떤 이벤트들을 listen해야 하나?
  → 도메인 결합도가 무효화 복잡도를 결정
```

---

## 😱 잘못된 이해

### Before: useMemo의 deps는 깊은 비교를 한다

```javascript
// ❌ 잘못된 이해
const Profile = ({ user }) => {
    const formatted = useMemo(() => formatUser(user), [user]);
    return <div>{formatted}</div>;
};

// "user 객체의 *내용*이 같으면 캐시 hit이겠지"

// ✅ 실제:
// React는 deps를 *Object.is(=== 비슷)*로 비교 — referential equality.
// 부모가 user를 매 렌더 새 객체로 만들어 내려주면
// (예: const user = { name: 'a' } 같은 인라인)
// 매 렌더 user의 reference가 다름 → 매번 캐시 miss → useMemo 무의미.
```

### Before: @CacheEvict("user")는 모든 user 캐시를 비운다

```java
// ❌ 잘못된 이해
@Service
public class UserService {
    @Cacheable("user")
    public User get(Long id) { ... }

    @CacheEvict("user")
    public void update(User u) { ... }
}

// "update 호출 시 모든 user 캐시 비워지겠지"

// ✅ 실제:
// @CacheEvict("user")는 *전체 user 캐시*를 비울 수도 있고
// (allEntries=true), 특정 키만 비울 수도 있다.
// 디폴트는 *그 메서드 인자에 기반한 키* 하나만 비움.
// 또 *그 메서드가 호출되어야* evict 발생 — 다른 경로의 update가
// 같은 user를 변경해도 캐시는 stale로 남음.
// 분산 환경에서는 이 노드의 캐시만 비워짐 — 다른 노드들은 stale.
```

### Before: MySQL Query Cache가 켜져 있으면 빨라진다

```sql
-- ❌ 잘못된 이해
SET GLOBAL query_cache_type = ON;
SET GLOBAL query_cache_size = 256M;
-- "쿼리 캐시가 모든 SELECT를 빠르게 만든다"

-- ✅ 실제:
-- 1) SELECT 결과를 캐싱하지만, *해당 테이블에 INSERT/UPDATE/DELETE가
--    일어나면* 그 테이블 관련 모든 캐시가 invalidate됨.
-- 2) 동시 쓰기 워크로드에서는 *전역 mutex로 캐시 전체 락* → 병목.
-- 3) MySQL 8.0에서 완전히 제거됨 — 무효화 비용이 캐시 이득을 압도.
```

---

## ✨ 올바른 이해와 패턴

### After: 세 사례의 핵심 비교

```
                  React useMemo        Spring @Cacheable       MySQL Query Cache
캐시 단위         컴포넌트 인스턴스      메서드 + 인자          쿼리 텍스트 (literal)
무효화 트리거     deps 배열 변경        @CacheEvict 호출        해당 테이블 변경
무효화 메커니즘   Object.is 비교         메서드 호출 시 evict   table → cached query 인덱스
정확도            정확 (deps 명시면)    개발자에 의존           정확 (자동)
스케일            단일 렌더 트리         분산 캐시 (Redis 등)   단일 MySQL 인스턴스
운명              여전히 표준           표준                   8.0에서 *제거됨*
```

### After: useMemo 의존성의 정체

```javascript
// React의 useMemo deps 비교:
// 매 렌더에서 prev_deps와 next_deps를 *index별로 Object.is*

// 내부 의사 코드:
function useMemoCheck(prevDeps, nextDeps) {
    if (prevDeps.length !== nextDeps.length) return false;
    for (let i = 0; i < prevDeps.length; i++) {
        if (!Object.is(prevDeps[i], nextDeps[i])) return false;
    }
    return true;
}

// Object.is: primitive는 값 비교, 객체/배열/함수는 *reference 비교*

// 따라서:
useMemo(() => compute(arr), [arr]);
// arr가 동일 reference면 hit, 새 배열이면 miss
// → 부모가 [1,2,3]을 인라인으로 매번 만들면 매 렌더 miss
```

### After: @CacheEvict의 함정 패턴

```java
// 함정 1: 메서드를 안 거치는 변경
@Cacheable("user")
public User get(Long id) { ... }

@CacheEvict(value="user", key="#u.id")
public void update(User u) { ... }

// 그러나 다른 경로의 변경:
@Transactional
public void migrateUsers() {
    jdbcTemplate.batchUpdate(
        "UPDATE users SET status='inactive' WHERE last_login < ?", ...
    );
    // ↑ @CacheEvict가 호출되지 않음 → 캐시 stale!
}

// 함정 2: 분산 환경의 캐시 노드들
// 한 노드의 @CacheEvict는 *로컬 메모리 캐시*만 비움.
// 다른 노드들은 stale → 사용자가 다른 노드 가면 옛 값.
// → 분산 캐시(Redis) + Pub/Sub 채널 필요.

// 함정 3: 트랜잭션 롤백
@Transactional
@CacheEvict("user")
public void update(...) {
    // evict는 메서드 진입 시? 종료 시?
    // 기본: 종료 후. 단 트랜잭션 commit 전에 evict됨.
    // 트랜잭션 롤백 시: DB는 옛 값, 캐시는 비워짐 → 다음 조회가 옛 값을 재캐싱
    // → 일관성 깨짐
}
```

### After: MySQL Query Cache가 죽은 이유

```
MySQL Query Cache의 메커니즘:
  - SELECT 텍스트(literal)와 결과를 해시맵에 저장
  - 같은 텍스트의 SELECT 들어오면 결과 즉시 반환
  - 해당 테이블에 INSERT/UPDATE/DELETE 시 *그 테이블 관련 모든 캐시 항목 무효화*

문제들:
  [1] 무효화 비용
      한 row INSERT만 해도 그 테이블의 *모든 캐시 쿼리* 다 비움
      → 캐시 추가 비용 + 무효화 비용 + 비용 둘 다 큼

  [2] 전역 mutex
      쿼리 캐시는 단일 mutex로 보호됨
      → 동시 쓰기 워크로드에서 캐시 mutex가 *직렬화 포인트*
      → 성능 향상은커녕 성능 *저하*

  [3] 정확도의 함정
      쿼리 텍스트 literal 매칭 — `SELECT * FROM t WHERE id=42`와
      `select * from t where id = 42`는 다른 캐시
      → 캐시 효과 적음

  [4] 분산 캐시와 비교 시
      애플리케이션이 직접 Redis에 *덜 자주 변하는 결과*만 캐싱하는 게 더 효과적

결론:
  MySQL 5.7에서 기본값 OFF
  MySQL 8.0에서 *완전 제거*

  교훈: "무효화 비용이 캐시 이득을 넘으면 캐시는 죽는다"
```

---

## 🔬 레이어 가로지르기

### 애플리케이션 무효화의 6가지 모습

```
도구                무효화 단위              트리거                  정확성
─────────────────────────────────────────────────────────────────────────
React useMemo       deps 배열                deps reference 변경      정확
React.memo          props                    props reference 변경     정확
TanStack Query      query key                invalidateQueries 호출   정확
Spring @CacheEvict  메서드+인자 키            메서드 호출              누락 위험
Hibernate L2 cache  엔티티 ID                트랜잭션 commit          정확 (자체)
MySQL Query Cache   쿼리 텍스트              INSERT/UPDATE/DELETE     정확하나 비쌈
Redis cache-aside    임의의 key               DEL 호출                 누락 위험
GraphQL 캐시        쿼리+변수                 mutation 후 refetch      구성에 따라
```

### 비교표: 무효화 비용 vs 캐시 이득

```
도구                     캐시 이득     무효화 비용     순효과
─────────────────────────────────────────────────────────────
useMemo (대형 compute)   매우 큼       작음 (deps)     ✅✅
useMemo (작은 compute)   매우 작음     작음            ❌ (오히려 추가 비용)
@Cacheable (자주 호출)    큼            중              ✅
@Cacheable (드물게 호출)  작음          중              ❌
TanStack Query           큼            중 (invalidate) ✅
Hibernate L2 (read-heavy) 큼           중              ✅
Hibernate L2 (write-heavy) 작음        큼              ❌
MySQL Query Cache        중            매우 큼 (mutex)  ❌❌

→ 무효화 비용이 캐시 이득을 압도하는 사례는 *없애야 함*
→ MySQL Query Cache가 죽은 이유의 본질
```

### 같은 패턴: cache key versioning

```javascript
// 무효화를 *피하기* 위한 패턴 — 키에 버전 박기

// 1) React Query
const { data } = useQuery({
    queryKey: ['user', userId, profileVersion],
    queryFn: () => fetchUser(userId),
});
// profileVersion이 바뀌면 *새 key* → 자동으로 새 fetch
// 옛 key의 캐시는 GC됨

// 2) Redis
const v = getProfileVersion(userId);
const cacheKey = `user:${userId}:v${v}`;
const cached = await redis.get(cacheKey);
// 버전 올리면 새 key → 옛 key는 TTL로 자연 사멸

// 3) URL 기반 (앞 챕터의 CDN versioning과 같은 패턴)
// /api/products/42?v=abc123

// 이 패턴의 본질:
// "무효화하지 않고 *새 키로 분기*한다"
// 옛 키의 캐시는 영원히 hit 가능 (어차피 옛 버전)
// CDN versioning과 동형
```

---

## 💻 실험으로 확인하기

### 실험 1: useMemo의 deps 함정 재현

```javascript
// 안 좋은 코드 — 부모가 매 렌더 인라인 객체 전달
function Parent() {
    const [count, setCount] = useState(0);
    return (
        <div>
            <button onClick={() => setCount(c => c + 1)}>+</button>
            <Child config={{ theme: 'dark' }} />
            {/* config가 매 렌더 새 객체 → Child의 useMemo 매번 miss */}
        </div>
    );
}

function Child({ config }) {
    const styled = useMemo(() => {
        console.log('recompute');
        return heavyCompute(config);
    }, [config]);
    return <div>{styled}</div>;
}

// 콘솔: "recompute"가 +버튼 누를 때마다 출력 → useMemo 무의미

// 좋은 코드
function Parent() {
    const [count, setCount] = useState(0);
    const config = useMemo(() => ({ theme: 'dark' }), []); // 한 번만
    // 또는 useState로 보관
    return (
        <div>
            <button onClick={() => setCount(c => c + 1)}>+</button>
            <Child config={config} />
        </div>
    );
}
```

### 실험 2: @CacheEvict 누락 시나리오

```java
@Service
public class UserService {
    @Cacheable("user")
    public User get(Long id) { return repo.findById(id).orElseThrow(); }

    @CacheEvict(value="user", key="#u.id")
    public void update(User u) { repo.save(u); }
}

// 다른 서비스에서 직접 변경
@Service
public class AdminMigration {
    @Autowired JdbcTemplate jdbc;

    public void migrate() {
        // 100만 user의 status 변경
        jdbc.update("UPDATE users SET status='archived' WHERE id > 1000000");
        // ← @CacheEvict 호출 없음 → 캐시 stale 영구!
    }
}

// 실험:
// 1. user 100을 get → 캐시 저장됨 (status='active')
// 2. AdminMigration.migrate() 실행 → DB는 status='archived'
// 3. user 100을 다시 get → 캐시 hit → status='active' (stale!)

// 해결책:
//   a) 모든 변경 경로를 @CacheEvict 메서드를 거치게 강제
//   b) TTL 안전망 추가 (Cacheable(..., maximumSize=..., expireAfterWrite=10m))
//   c) cache key versioning (스키마 변경 시 prefix 바꾸기)
```

### 실험 3: MySQL Query Cache의 성능 저하 (5.7 이하)

```sql
-- query_cache 켜고 끄고 측정

-- 1) 켜기
SET GLOBAL query_cache_type = ON;
SET GLOBAL query_cache_size = 268435456;  -- 256MB

-- 2) 읽기 전용 워크로드 — 같은 쿼리 반복
-- sysbench --table-size=1000000 oltp_read_only run
-- → throughput ~50,000 qps
-- → cache hit rate 90%, hit 시 매우 빠름

-- 3) 동시 쓰기 추가 — sysbench oltp_read_write
-- → throughput ~5,000 qps (10배 저하!)
-- → 쓰기마다 query cache mutex 잡음 + 무효화
-- → query cache가 *병목*

-- 4) 끄기
SET GLOBAL query_cache_type = OFF;
-- → read_write throughput ~30,000 qps (6배 향상)

-- 결론: 쓰기 있는 워크로드에서 query cache는 *해롭다*
-- MySQL 8.0에서 완전 제거된 이유
```

### 실험 4: cache key versioning

```python
# 옛 패턴: invalidate 호출
def get_product(pid):
    cached = redis.get(f'product:{pid}')
    if cached: return json.loads(cached)
    p = db.query(...)
    redis.set(f'product:{pid}', json.dumps(p), ex=600)
    return p

def update_product(p):
    db.update(...)
    redis.delete(f'product:{p.id}')  # invalidate
    # 누락 위험, 분산 race 위험

# 새 패턴: versioning
def get_product(pid):
    v = redis.get(f'product:{pid}:version') or '0'
    cached = redis.get(f'product:{pid}:v{v}')
    if cached: return json.loads(cached)
    p = db.query(...)
    redis.set(f'product:{pid}:v{v}', json.dumps(p), ex=86400)  # 긴 TTL
    return p

def update_product(p):
    db.update(...)
    redis.incr(f'product:{p.id}:version')
    # 옛 version 캐시는 자연 사멸 (TTL)
    # 새 version은 자동으로 miss → 다시 캐싱

# 장점:
#   - 무효화 race 없음 (atomic INCR)
#   - 분산 환경에서 모든 노드가 새 version 보면 새 캐시 사용
#   - 옛 캐시 명시적 삭제 불필요
```

---

## 📊 측정

### useMemo 효과 측정

```
컴포넌트: 1000개 항목 정렬 + 필터

useMemo 미사용:
  매 렌더 ~15ms
  렌더 50회 → 750ms

useMemo 사용 + deps 안정:
  첫 렌더 ~15ms
  이후 ~0.05ms (참조 비교만)
  렌더 50회 → 17ms

useMemo 사용 + deps 불안정 (인라인 객체):
  매 렌더 ~15.5ms (캐시 비교 비용 + 계산)
  렌더 50회 → 775ms
  → useMemo가 *오히려 손해*

교훈: useMemo의 효과는 *deps 안정성*에 90% 달려 있다
```

### @Cacheable 성능 비교

```
Spring Boot + Hibernate + PostgreSQL
워크로드: getUser(id) 10000 호출 (id 분포 zipf)

설정                       p50      p99      DB 쿼리 수
─────────────────────────────────────────────────────────
no cache                  3.2ms    8.1ms    10000
@Cacheable + ConcurrentHashMap  0.1ms    1.2ms    1200 (hit 88%)
@Cacheable + Redis        1.4ms    5.3ms    1200 (hit 88%)
@Cacheable + Caffeine     0.08ms   0.9ms    1200 (hit 88%)

→ ConcurrentHashMap/Caffeine은 in-memory라 매우 빠름
→ Redis는 network RTT 있어 느리지만 분산 가능
→ DB 부하는 10배 감소
```

### MySQL Query Cache vs 애플리케이션 캐시

```
워크로드: 70% read, 30% write, 핫 키 zipf 분포

전략                            throughput   p99 read
─────────────────────────────────────────────────────
no cache                        20k qps     50ms
MySQL Query Cache (5.7)         12k qps     120ms   ← *저하*
App-level Redis cache-aside     45k qps     8ms     ← 3배 향상

→ MySQL Query Cache는 무효화 비용 > 캐시 이득
→ 애플리케이션이 *명시적으로* 캐싱하는 게 효과적
→ 무효화 정책을 도메인 지식에 맞춰 세밀 조정 가능
```

---

## 🤔 트레이드오프

```
useMemo (React):
  ✅ 비용 큰 계산을 메모이즈
  ✅ deps 명시로 무효화 의도 명확
  ❌ deps 안정성에 효과가 좌우됨
  ❌ 작은 계산엔 캐시 비용이 더 큼
  사용 기준: heavyCompute > 0.5ms 정도

@Cacheable / @CacheEvict (Spring):
  ✅ AOP로 침투적이지 않음
  ✅ 분산 캐시 어댑터 (Redis, Hazelcast 등)
  ❌ 메서드 경계가 자연스러운 무효화 단위가 아닐 수 있음
  ❌ "다른 경로의 변경"이 캐시를 모름 (누락 위험)
  ❌ 트랜잭션 롤백과의 미묘
  사용 기준: read-heavy + 명확한 invalidate 경로

DB Query Cache:
  ✅ 자동 (앱 변경 없음)
  ❌ 무효화 비용이 *모든 쓰기*에 부과
  ❌ 전역 락이 동시성 죽임
  → MySQL 8에서 제거된 이유
  대안: 애플리케이션 캐시 (선별적, 도메인 지식 기반)

cache key versioning:
  ✅ 무효화 race 없음
  ✅ 분산 환경에 자연스러움
  ❌ version 관리 필요 (한 군데서 결정)
  ❌ 옛 캐시가 메모리 차지 (TTL 도움)
  사용 기준: invalidate 누락 위험이 크고 정확성 중요할 때
```

### 결정 트리

```
질문 1: 계산/조회 비용이 캐시 비용보다 큰가?
  NO → 캐시하지 마라
  YES → 다음 질문

질문 2: 원본 변경 경로가 *모두 식별 가능*한가?
  YES → @CacheEvict 가능
  NO → TTL 또는 versioning

질문 3: 분산 환경인가?
  YES → 분산 캐시 + Pub/Sub invalidate 또는 versioning
  NO → in-memory ok

질문 4: 정확성 vs 신선도 트레이드?
  정확성 중요 → versioning + 짧은 TTL
  신선도 약간 허용 → TTL만 (가장 단순)
```

---

## 📌 핵심 정리

```
애플리케이션 레이어 = 무효화가 *가장 까다로운* 곳
  원본이 도메인 객체 — 변경 경로 다양
  무효화 = 개발자 결정 (자동화 어려움)
  비용 vs 이득의 함정 — 종종 캐시가 *해롭다*

세 사례
  useMemo: deps reference 비교 — 단순하지만 안정성에 90% 좌우
  @CacheEvict: 메서드 경계 무효화 — 누락 함정
  MySQL Query Cache: 자동 무효화의 한계 — 죽음

대안 패턴: cache key versioning
  무효화하지 않고 *새 키로 분기*
  분산 환경에 자연스럽고 race 없음
  옛 캐시는 TTL로 자연 사멸

함정 모음
  useMemo: 인라인 객체 deps → 매 렌더 miss
  @CacheEvict: 다른 경로의 변경 → 영원한 stale
  분산 환경: 한 노드의 invalidate가 다른 노드에 안 감
  트랜잭션 롤백: DB는 옛 값, 캐시는 비워짐 → 옛 값 재캐싱

MySQL Query Cache의 교훈
  "자동 무효화의 비용이 캐시 이득을 압도하면 캐시는 죽어야 한다"
  애플리케이션이 *도메인 지식으로 선별 캐싱*하는 게 효과적

6레이어와의 연결
  CPU MESI: 하드웨어 자동
  V8 IC: 런타임 lazy 자동
  CDN purge: 인프라 (개발자 명시)
  애플리케이션: 개발자 100% (가장 어려움)
  → 레이어가 추상화될수록 무효화 결정이 *개발자 손에* 넘어옴

다음 챕터 예고
  06 → 모든 무효화를 한 표에: 6레이어가 같은 문제를 다르게 푸는 것
```

---

## 🤔 생각해볼 문제

**Q1.** `useMemo`의 deps를 *항상 안정시키는* 패턴 4가지를 제시하고, 각 패턴이 어떤 함정을 회피하는지 설명하라.

**Q2.** Spring `@CacheEvict`의 분산 환경 함정을 해결하기 위해 Redis Pub/Sub로 invalidate를 broadcast하는 패턴이 있다. 이 패턴이 MESI와 어떻게 닮았으며, 어디서 MESI의 보장에 미치지 못하는가?

**Q3.** MySQL Query Cache의 죽음은 "자동 무효화가 어려우면 인간이 명시한다"라는 교훈을 준다. 이 교훈을 거꾸로 — *자동 무효화의 성공 사례*는 어디인가? 그 사례들의 공통 조건은?

> 💡 **해설**
>
> **Q1.** 패턴 1: **useMemo로 객체/배열을 안정화**. `const config = useMemo(() => ({ theme: 'dark' }), [])`. 함정 회피: 인라인 객체로 매 렌더 새 reference 만드는 것. 패턴 2: **useCallback으로 함수 안정화**. `const handler = useCallback(() => doSomething(id), [id])`. 함정 회피: 자식의 `onClick={() => ...}` 인라인이 자식 useMemo deps를 깨는 것. 패턴 3: **primitive로 추출**. 객체가 deps에 있는 대신 `[user.id, user.name]`처럼 primitive로 분해. 함정 회피: 객체 reference 비교의 불안정성을 *값 비교*로 대체. 패턴 4: **useRef로 mutable 상태 보존**. 자주 바뀌지만 렌더에 영향 없는 값은 ref에 — deps에서 빼고 ref.current로 읽음. 함정 회피: 변경 잦은 값이 deps에 들어가 무효화 폭풍을 일으키는 것. 보너스 패턴 5: **useState로 한 번만 초기화** — `const [config] = useState(() => ({ theme: 'dark' }))`. 객체를 한 번 만들고 영원히 같은 reference 유지. 함정 회피: 매 렌더 객체 생성 비용 + reference 변동.
>
> **Q2.** Redis Pub/Sub invalidate 패턴: 한 노드가 `cache.evict("user:42")`를 호출하면 Redis Pub/Sub 채널에 "invalidate user:42" 메시지 발행. 모든 노드가 그 채널을 구독, 메시지 받으면 로컬 캐시에서 user:42 삭제. MESI와의 유사성: (a) *broadcast 형태로 다른 캐시들에 invalidate 신호 전송* — MESI의 bus snoop와 같은 모양. (b) *각 캐시가 신호 받으면 해당 항목을 Invalid 상태로* — MESI의 I 전이와 같음. (c) *동기 의도 + 비동기 도달 모델* — 둘 다 "다른 캐시도 invalidate되었다고 가정"하지만 실제 도달은 다름. 미치지 못하는 점: (1) **도달 보장 없음** — Redis Pub/Sub는 *at-most-once* — 구독자가 잠시 disconnect되면 메시지 분실. MESI는 하드웨어 보장. 해결: Pub/Sub 대신 Streams (consumer group + ACK) 사용, 또는 TTL 안전망. (2) **순서 보장 없음** — 빠르게 연속된 invalidate들이 다른 노드에 다른 순서로 도달 가능. MESI는 bus의 단일 직렬화로 순서 보장. (3) **race window** — 노드 A의 invalidate 메시지가 노드 B에 도달하기 전, B에 새 GET 요청 들어와 stale을 받아 응답함. MESI는 클럭 단위라 race window가 사실상 0. (4) **부분 실패** — 일부 노드가 Pub/Sub 연결 끊김 → 그 노드만 stale 영원. MESI는 끊김 = CPU 자체 다운이라 의미 없음. 결론: Pub/Sub invalidate는 MESI의 *분산 시뮬레이션*이지만 분산 시스템 본질의 불완전성을 가짐. 그래서 TTL 안전망과 versioning을 같이 쓴다.
>
> **Q3.** 자동 무효화의 성공 사례들: (1) **CPU MESI** — 하드웨어가 모든 메모리 store를 가로채 자동 invalidate. 성공 조건: *변경 경로가 단일* (모든 메모리 쓰기가 cache controller를 거침) + *비용이 클럭 단위로 작음*. (2) **V8 IC bust** — hidden class 변경이 곧 IC 무효화. 성공 조건: *원본(hidden class)이 명확*하고 *lazy invalidation 허용* (호출 시 확인). (3) **HTTP ETag 304** — 서버가 ETag 생성, 클라가 조건부 GET. 성공 조건: *클라가 매번 확인할 의지*가 있고 *서버가 ETag를 안정적으로 생성*. (4) **Hibernate L2 cache** — 트랜잭션 commit 시 자동 invalidate. 성공 조건: *모든 변경이 ORM을 거침* (raw SQL 우회 없음). (5) **컴파일러의 메서드 캐시** — 코드 변경 시 .class 파일 timestamp로 invalidate. 성공 조건: *원본(소스 파일)이 단일*이고 *파일시스템이 신뢰할 수 있는 mtime 제공*. 공통 조건: (a) **단일 변경 경로** — 원본을 바꾸는 길이 하나여야 한다. MySQL Query Cache가 죽은 이유는 *모든 DML이 무효화 트리거*인 것은 OK였지만 그 비용이 컸음. 즉 "단일 경로"는 필요조건이지 충분조건이 아님. (b) **무효화 단위가 작음** — MESI는 캐시라인(64B), V8 IC는 IC slot 1개. 무효화가 다른 캐시 항목을 영향 주지 않음. MySQL Query Cache는 한 테이블 변경이 *수많은 캐시 쿼리*를 비움 — 단위가 너무 큼. (c) **무효화 비용 < 캐시 이득** — 자동화의 정당화. MySQL Query Cache는 이게 깨졌다. (d) **도달 보장이 강함** — MESI(하드웨어), V8 IC(동일 프로세스), Hibernate(트랜잭션). 분산되면 어려움. 결론: 자동 무효화는 *변경 경로가 단일이고, 단위가 작고, 비용이 이득보다 작고, 도달이 보장되는* 닫힌 시스템에서 성립한다. 분산/도메인 결합 복잡도가 커지면 인간이 명시해야 한다 — 그게 6장의 주제다.

---

<div align="center">

**[⬅️ 이전: CDN purge](./04-cdn-purge.md)** | **[다음: 같은 문제, 다른 답 ➡️](./06-isomorphism.md)**

</div>
