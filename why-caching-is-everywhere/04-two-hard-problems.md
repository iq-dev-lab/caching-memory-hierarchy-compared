# 컴퓨터 과학의 2대 난제 — "캐시 무효화"가 왜 본질적으로 어려운가

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시 무효화 + 이름 짓기 + off-by-one"이라는 농담이 왜 *진지한 명제*인가?
- 무효화가 어려운 *세 가지 본질적 원인*은 무엇인가? (분산, 동시성, 일관성 정의)
- "원본이 바뀌면 캐시를 버려라"라는 한 줄이 왜 모든 레이어에서 다 어려운가?
- MESI(하드웨어) ↔ CDN purge ↔ V8 IC bust ↔ React deps가 *같은 어려움의 다른 얼굴*인 이유는?
- 무효화 문제를 *완전히 해결*할 수 없다는 사실은 어떻게 받아들여야 하나?

---

## 🔍 왜 이게 존재하는가

### 문제: 원본과 사본의 동기화는 결정 불가능에 가깝다

```
Phil Karlton (Netscape의 엔지니어):
  "There are only two hard things in Computer Science:
   cache invalidation and naming things."

  → Jeff Atwood 변형:
   "...cache invalidation, naming things, and off-by-one errors."

이 농담의 진실:
  "캐시 무효화"는 "원본과 사본이 다를 때를 *모든 시점에서* 알아내고 처리하는 일".
  - 분산: 사본이 여러 곳, 원본도 여러 곳일 수 있음
  - 동시성: 쓰기와 읽기가 동시에 일어남
  - 정의: "올바른 상태"가 무엇인지 합의가 모호

  → 이 셋이 동시에 풀리는 알고리즘은 존재하지 않는다 (CAP, FLP)
  → 그래서 모든 캐시 시스템이 *어딘가에서 트레이드오프*를 한다
```

### 단순한 시나리오에서도 깨진다

```python
# 보기엔 너무 단순한 캐시
cache = {}

def get_user(user_id):
    if user_id in cache:
        return cache[user_id]
    user = db.query("SELECT * FROM users WHERE id = ?", user_id)
    cache[user_id] = user
    return user

def update_user(user_id, data):
    db.execute("UPDATE users SET ... WHERE id = ?", user_id)
    del cache[user_id]   # 무효화

# 여기서 발생 가능한 문제들:
# 1. 두 프로세스가 동시에 update_user를 호출하면? 
#    → 한쪽이 캐시에 쓴 사이 다른 쪽이 읽음
# 2. 캐시가 분산되어 있다면? (Redis 클러스터)
#    → del이 한 노드에만 적용, 다른 노드는 stale
# 3. update_user가 끝났는데 다른 서버가 get_user 호출 직후 죽으면?
#    → 죽은 서버의 메모리 캐시는 영원히 stale
# 4. 트랜잭션 격리 수준에 따라:
#    → READ COMMITTED라면 update_user 직후라도
#      이전 트랜잭션에 시작한 get_user는 옛 값을 봐야 함

# → "del cache[k]" 한 줄이 의외로 복잡한 결정의 묶음
```

---

## 😱 잘못된 이해

### Before: "TTL을 잘 설정하면 무효화 문제는 해결됨"

```python
# ❌ 잘못된 이해
cache.set("user:1", data, ttl=60)
# "60초 후 자동 만료. 무효화 해결!"

# ✅ 실제:
# TTL은 무효화를 "근사적으로 미루는" 전략이지 해결이 아님.
# - 60초 사이에 데이터가 바뀌면? → 60초 stale 응답
# - 60초가 충분히 짧으면 원본 부하 증가
# - 사용자 입장: "방금 바꿨는데 왜 안 보여요?"
# TTL은 일관성과 캐시 효율의 트레이드오프지 정답이 아님.
```

### Before: "이벤트 기반(pub/sub)으로 무효화하면 완벽"

```python
# ❌ 잘못된 이해
# "원본 변경 시 메시지 큐로 알린다. 모든 캐시 노드가 즉시 무효화. 끝!"

# ✅ 실제:
# (1) 메시지 손실 — 큐가 죽거나 노드가 잠시 끊겼다면?
# (2) 순서 보장 — 두 update가 빠르게 오면 순서가 뒤집힐 수 있음
# (3) 메시지 도착 전에 읽기 발생 — race condition
# (4) 글로벌 동시성 — 모든 노드에 *동시에* 메시지가 도착하는 건 불가능
#     (빛의 속도 + 시계 동기화 한계)
# (5) 새로 합류한 노드는 과거 무효화 메시지를 못 받음
# → 이벤트 기반은 더 빠르지만 더 복잡함. TTL을 *보완*하지 대체 못 함.
```

### Before: "원자적 트랜잭션 안에서 캐시 갱신하면 됨"

```python
# ❌ 잘못된 이해
with transaction:
    db.update(user_id, data)
    cache.set(user_id, data)
# "둘 다 한 트랜잭션. 완벽!"

# ✅ 실제:
# 캐시는 보통 DB의 트랜잭션 범위 밖이다.
# - DB UPDATE가 커밋 전에 cache.set이 일어나면 다른 트랜잭션이 stale 캐시를 봄
# - DB는 커밋했는데 cache.set이 실패하면 캐시 stale
# - 분산 트랜잭션(2PC)으로 묶으면 성능 + 가용성 폭망
# - 결국 "최종 일관성"으로 타협
# → 트랜잭션 격리와 캐시 일관성은 *다른 차원*의 문제
```

---

## ✨ 올바른 이해와 패턴

### After: 무효화의 본질적 어려움 — 세 축

```
무효화가 어려운 세 본질적 원인:

  [축 1] 분산 (Distribution)
    - 사본이 여러 곳, 원본도 여러 곳일 수 있음
    - 모든 사본을 *동시에* 갱신하는 건 빛의 속도 한계
    - "동시"의 정의가 모호 (벡터 시계, 인과 순서)
    
  [축 2] 동시성 (Concurrency)
    - 쓰기와 읽기가 동시에 일어남
    - 무효화 메시지가 도착하기 *전*에 읽기가 발생 가능
    - 두 쓰기의 순서를 보장하는 비용 큼
    
  [축 3] 일관성 정의의 자의성 (Semantics)
    - "올바른 상태"가 무엇인지 합의가 모호
    - strong consistency, eventual, causal, monotonic read 등 여러 수준
    - 응용마다 다른 정의 → 일반 해법 불가능

→ 세 축이 모두 0인 단순 경우(단일 노드, 동기, 명확)에서만 무효화가 쉽다
→ 현실 시스템은 셋 다 0이 아니므로 *근본적으로 어려움*
```

### After: 모든 무효화 전략은 트레이드오프

```
TTL (시간 기반):
  ✅ 구현 단순, 분산에 강함
  ❌ 정확도 낮음 (TTL 길이만큼 stale 가능)
  → Redis, HTTP, DNS

이벤트 기반 (능동 알림):
  ✅ 정확도 높음
  ❌ 분산 + 순서 + 메시지 손실 복잡
  → MESI, pub/sub, CDN purge API

버전/ETag (확인 기반):
  ✅ stale을 자동 검출
  ❌ 매 요청마다 확인 비용 (작긴 하지만)
  → HTTP ETag, MVCC, CAS

Snoop/Directory (하드웨어):
  ✅ 매우 빠름
  ❌ 하드웨어 비용, 확장성 한계 (코어 수)
  → CPU L1/L2/L3

수동 무효화:
  ✅ 의도 명확
  ❌ 인간 실수 가능, 누락 시 영원히 stale
  → cache.delete(), CDN purge 수동
```

### After: 무효화는 "줄이는 문제"지 "푸는 문제"가 아니다

```
완벽한 무효화 = "원본 변경과 동시에 모든 사본이 갱신"
  → 분산 + 동시성 + 정의의 자의성 때문에 *이론적으로 불가능*

현실의 목표:
  "stale 시간을 *충분히 짧게*"
  "stale로 인한 영향을 *제한*"

전략:
  1. stale을 허용 (eventual consistency) — Redis cache, CDN
  2. stale 가능성을 *감지* (ETag, version, CAS)
  3. stale을 *방지* (strong consistency, 비싼 동기화) — CPU MESI
  4. stale에 *무관한* 응용 설계 (CRDT, immutable data)

→ "무효화 = 트레이드오프 공간에서의 위치 선택"
```

---

## 🔬 레이어 가로지르기 — 같은 어려움의 6가지 얼굴

### 1. MESI (CPU 캐시) — 하드웨어가 푸는 무효화

```
Core 0이 주소 X를 쓴다 → Core 1, 2, 3의 L1에 있는 X 사본을 모두 무효화

상태 4가지: Modified, Exclusive, Shared, Invalid

  M (Modified)  : 나만 가짐 + 변경됨 (dirty)
  E (Exclusive) : 나만 가짐 + 깨끗함
  S (Shared)    : 여러 코어가 가짐 + 깨끗함
  I (Invalid)   : 무효 (다음 접근 시 다시 가져와야)

쓰기 시:
  - 다른 코어에 invalidate 메시지 브로드캐스트
  - 그들의 상태를 I로 전이
  - 내 상태를 M으로
  
어려움:
  - 코어 수 N이 늘수록 snoop 트래픽 O(N²)
  - 같은 라인을 두 코어가 동시에 쓰면 → false sharing
  - 직접 통신은 빠르지만 라인 단위라 작은 변경도 라인 전체 무효화

→ 하드웨어가 *매 명령 단위로* 푸는 무효화
→ 자릿수 빠르지만 코어 확장의 근본 한계
```

### 2. CDN purge — 전 세계 엣지 동기화

```
오리진의 자원이 바뀜 → 전 세계 200개 PoP의 캐시를 무효화

Cloudflare 예:
  POST /zones/{id}/purge_cache
  body: { files: ["https://example.com/a.html"] }
  
어려움:
  - 200개 PoP에 메시지 전파 (수초 ~ 1분)
  - 그 사이 도착하는 요청은 stale 응답
  - 잘못된 purge는 같은 자원의 모든 사본을 캐시 미스 → origin 부하 폭증
  - tag-based purge (e.g., "purge all /products/*")가 더 어려움
  
→ MESI의 분산 버전
→ 빛의 속도가 한계 (대륙 간 RTT ~150ms)
```

### 3. V8 IC bust — 동적 타입의 무효화

```
function getName(user) { return user.name; }

// monomorphic — IC가 "오프셋 8에서 읽기"로 캐싱
getName({name: 'A', age: 1});

// 다른 hidden class — IC bust
getName({age: 1, name: 'A'});  // 필드 순서 다름 → 다른 클래스

→ "이 객체의 모양이 바뀌었다"가 무효화 트리거
→ monomorphic(1슬롯) → polymorphic(2~4슬롯) → megamorphic(일반 lookup) 전이

어려움:
  - hidden class 변경을 *모든 IC site*에 알려야 함
  - 객체 그래프가 깊으면 transitive하게 무효화
  - 함수 안의 핫 루프에서 IC bust 발생 시 deopt + re-jit 비용 큼

→ 동적 타입 언어에서 *값의 형태 변경*이 무효화
```

### 4. React useMemo — deps 변경 감지

```javascript
const result = useMemo(() => expensiveCalc(a, b), [a, b]);

// 다음 렌더에서 deps의 얕은 비교
// a나 b가 Object.is로 다르면 → 재계산
```

```
어려움:
  - 얕은 비교만 함 → 객체 내부 변경 감지 못함
  - deps 배열을 잘못 작성하면 영원히 stale (eslint-plugin-react-hooks)
  - 클로저로 캡처된 변수가 deps에 빠지면 stale closure
  - 1슬롯 캐시라 모든 무효화가 "전체 재계산"

→ deps 비교가 사실상 "이벤트 기반 무효화"의 형태
→ 그러나 deps 자체가 인간이 작성한 *수동 무효화 트리거*
```

### 5. DB 쿼리 캐시 (폐기됨) — 왜 죽었나

```
MySQL은 8.0에서 쿼리 캐시를 *제거*했다.

이유:
  - 같은 SQL 결과를 캐시 → 어떤 테이블이 바뀌면 *해당 테이블을 참조하는 모든 쿼리* 무효화
  - 테이블 1개 변경 → 캐시의 1000개 쿼리 무효화
  - 무효화 비용 > 캐시 효과
  - 멀티 코어에서 캐시 락 경합이 병목

→ 무효화가 너무 어려워서 *기능 자체를 폐기*한 사례
→ "캐시 무효화가 2대 난제"의 실재하는 결과
```

### 6. DNS — TTL의 명시적 트레이드오프

```bash
dig example.com
;; ANSWER SECTION:
;; example.com.    300    IN    A    93.184.216.34
;;                  ^^^
;;                  TTL 300초 — 5분간 stale 가능

# 짧은 TTL: 신선하지만 DNS 서버 부하 ↑
# 긴 TTL: 부하 적지만 IP 변경 시 5분~수시간 stale
# → 도메인 마이그레이션 며칠 전부터 TTL을 60초로 낮추는 운영 패턴
```

### 7. 6가지 얼굴의 동형성

```
                    트리거            전파 매체         어려움의 원인
─────────────────────────────────────────────────────────────────────
CPU MESI         쓰기 명령           snoop 버스        O(N²) 트래픽
CDN purge        purge API           메시지 큐         빛의 속도
V8 IC bust       hidden class 변경   IC 슬롯 교체       transitive 전파
React useMemo    deps 변경            얕은 비교         얕은 비교 한계
DB 쿼리 캐시      테이블 쓰기         캐시 락           무효화 폭발
DNS              TTL 만료             자동 만료         정확도 vs 부하

같은 본질:
  "원본 변경을 모든 사본이 알게 하라" + 분산/동시성/정의의 한계
  → 6레이어가 *다른 어려움*을 풀고 있는 게 아니라
    *같은 어려움*을 자기 도메인의 제약에서 풀고 있다
```

---

## 💻 실험으로 확인하기

### 실험 1: 무효화 race condition 재현 (Redis)

```python
# stale_read.py — Redis + DB 캐시 패턴의 race 재현
import redis, threading, time, random
from sqlite3 import connect

r = redis.Redis()
db = connect("test.db")
db.execute("CREATE TABLE IF NOT EXISTS users (id INT PRIMARY KEY, name TEXT)")
db.execute("INSERT OR REPLACE INTO users VALUES (1, 'Alice')")
db.commit()

def get_user(uid):
    cached = r.get(f"user:{uid}")
    if cached:
        return cached.decode()
    row = db.execute("SELECT name FROM users WHERE id=?", (uid,)).fetchone()
    if row:
        r.setex(f"user:{uid}", 60, row[0])
        return row[0]
    return None

def update_user(uid, name):
    db.execute("UPDATE users SET name=? WHERE id=?", (name, uid))
    db.commit()
    r.delete(f"user:{uid}")

# 시나리오: 한 스레드가 update, 다른 스레드가 동시 get
# 1) get_user가 DB에서 'Alice' 읽음
# 2) 같은 순간 update_user가 'Bob'으로 변경 + cache.delete
# 3) get_user가 cache.set('Alice')로 stale 값을 캐시에 넣음
# → 캐시에 'Alice' 영구 stale (TTL 60초간)

def race():
    threading.Thread(target=lambda: r.delete("user:1") or get_user(1)).start()
    threading.Thread(target=lambda: update_user(1, "Bob")).start()
    threading.Thread(target=lambda: get_user(1)).start()
    time.sleep(0.1)
    print(r.get("user:1"))   # 'Alice' or 'Bob' or None — 비결정적

for _ in range(100):
    race()
# → 약 5~10%의 확률로 'Alice'가 캐시에 남음
```

### 실험 2: CDN purge 전파 지연

```bash
# Cloudflare에 자원 업로드 후 purge
curl -X POST "https://api.cloudflare.com/client/v4/zones/$ZONE/purge_cache" \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  --data '{"files":["https://example.com/test.html"]}'

# 즉시 여러 지역에서 확인
for region in us-east eu-west asia-east; do
  curl -s -H "CF-IPCountry: $region" -I https://example.com/test.html \
    | grep -E '(Age|X-Cache)'
done

# 결과 예:
#   us-east  : Age: 2     X-Cache: HIT     ← 아직 stale (전파 안 됨)
#   eu-west  : Age: 0     X-Cache: MISS    ← 전파됨
#   asia-east: Age: 600   X-Cache: HIT     ← 아직 stale

# → "글로벌 동시 무효화"는 fiction
```

### 실험 3: V8 IC bust 측정

```javascript
// ic-bust.js
function getX(o) { return o.x; }

function bench(label, factory) {
    const N = 1e7;
    const t = process.hrtime.bigint();
    for (let i = 0; i < N; i++) {
        const o = factory(i);
        getX(o);
    }
    const ms = Number((process.hrtime.bigint() - t) / 1000000n);
    console.log(`${label}: ${ms}ms`);
}

bench("monomorphic", i => ({x: i, y: i}));
// 같은 hidden class 반복 → IC monomorphic
// → ~50ms

bench("megamorphic", i => {
    const o = {};
    o["k" + (i % 10)] = i;
    o.x = i;
    return o;
});
// 매번 다른 hidden class → IC bust
// → ~500ms (10배)

// node --trace-ic ic-bust.js | grep 'getX'
// monomorphic 단계: [LoadIC ... uninitialized -> monomorphic]
// megamorphic 단계: [... -> megamorphic]
```

### 실험 4: React useMemo 무효화 누락

```jsx
function Component({ items }) {
    const userId = items[0].userId;
    
    // 버그: items의 정렬이 바뀌어도 userId 동일하지만,
    // expensiveCalc은 items 전체에 의존하는데 deps에 userId만 넣음
    const result = useMemo(() => expensiveCalc(items), [userId]);
    
    return <div>{result}</div>;
}

// items가 [{id:1,...}, {id:2,...}] → [{id:2,...}, {id:1,...}]로 바뀌어도
// userId는 그대로라 useMemo가 재계산 안 함 → stale result

// 올바른 deps:
const result = useMemo(() => expensiveCalc(items), [items]);
// (단 items가 매 렌더 새 배열이면 매번 재계산)

// → "deps를 잘못 쓰면 영원한 stale"의 실례
```

---

## 📊 측정

### 무효화 비용 (시스템별)

```
시스템         무효화 비용 / 총 캐시 비용
─────────────────────────────────────────
CPU MESI       50~80% (코어 수에 따라 ↑)
CDN purge      40~60% (글로벌 전파)
Redis pub/sub  30~50% (클러스터 노드 수)
V8 IC bust     60~80% (재컴파일 비용 포함)
React useMemo  10~20% (deps 비교 자체는 가벼움)
DB 쿼리 캐시   100% (MySQL이 폐기한 이유)

→ "캐시 = 빠른 저장소"의 직관과 달리
   많은 시스템에서 무효화가 *최대 비용*
→ "캐시 무효화가 어렵다"의 정량적 증거
```

### 무효화 지연 (글로벌 시스템)

```
시스템              평균 무효화 전파 시간   99%ile
─────────────────────────────────────────────────
CPU MESI            ~10 cycles (~3ns)       ~30ns
같은 DC Redis pub/sub  ~1ms                   ~10ms
같은 리전 CDN purge   ~1초                    ~10초
글로벌 CDN purge     ~10초                   ~수분
DNS TTL 만료         TTL 시간                TTL × 2 (캐싱 응답)

→ 글로벌 무효화는 본질적으로 분 단위
→ 빛의 속도 + 메시지 큐 + ack 대기 누적
```

### 일관성 수준별 비용

```
수준                     쓰기 지연      읽기 지연    가용성
──────────────────────────────────────────────────────────
Linearizability          높음 (RTT)    낮음         낮음 (네트워크 분할 시 실패)
Sequential Consistency   중간          낮음         중간
Causal Consistency       낮음 (지역)   낮음         중간
Eventual Consistency     낮음          낮음         높음

→ 강한 일관성을 원하면 무효화 비용 폭발
→ 캐시 시스템은 거의 다 eventual + 응용 수준 보강
```

---

## 🤔 트레이드오프

```
TTL 기반 (Redis, HTTP, DNS):
  ✅ 구현 단순, 노드 추가/제거 강건
  ✅ 분산 환경에서 잘 작동
  ❌ 정확도 = TTL의 역수
  ❌ "방금 바꿨는데 안 보여요" 문제

이벤트 기반 (MESI, pub/sub):
  ✅ 정확도 자릿수 높음
  ❌ 메시지 손실/순서/지연 처리 복잡
  ❌ 노드 수에 따라 트래픽 폭증

ETag/버전 기반 (HTTP, MVCC):
  ✅ stale 자동 검출
  ❌ 매 요청 추가 비용 (작긴 함)
  ❌ "내용은 같은데 버전이 다른" 케이스 처리

수동 무효화 (API 호출):
  ✅ 의도 명확
  ❌ 인간 실수 → 영원한 stale
  ❌ 호출 누락 검출 어려움

언제 무엇을 쓸까:
  CPU 캐시         : MESI (정확도 최우선, 비용 감수)
  Redis 캐시       : TTL + pub/sub 조합
  HTTP/CDN         : TTL + purge + ETag 3중
  React useMemo    : deps (수동, 단순)
  DB BP            : 단일 노드는 자동, 복제는 binlog

근본 명제:
  "완벽한 무효화는 없다"
  → "어디서 타협할지" 결정이 시스템 설계 그 자체
```

---

## 📌 핵심 정리

```
무효화가 어려운 세 본질적 원인
  [1] 분산        — 사본이 여러 곳, 동시 갱신 불가능
  [2] 동시성       — 쓰기/읽기/무효화가 교차
  [3] 정의의 자의성 — "올바른 상태"의 합의 불가능

농담의 진실
  "There are only two hard things in CS: cache invalidation and naming things"
  → 무효화는 분산/동시성/정의 *모두* 풀어야 함
  → 그래서 어떤 시스템도 완벽히 풀지 못함

모든 전략은 트레이드오프
  TTL          : 단순 ↔ 정확도
  이벤트       : 정확도 ↔ 복잡도
  ETag         : 자동 검출 ↔ 매 요청 비용
  Snoop        : 빠름 ↔ 확장성
  수동         : 명확 ↔ 누락 위험

같은 어려움의 6가지 얼굴
  MESI (CPU)        — O(N²) snoop
  CDN purge         — 빛의 속도
  V8 IC bust        — transitive 전파
  React useMemo     — 얕은 비교 한계
  DB 쿼리 캐시      — 무효화 폭발 (폐기됨)
  DNS               — TTL의 정확도 vs 부하

무효화는 "줄이는 문제"
  완벽한 해결은 이론적으로 불가능
  목표: stale 시간 단축, stale 영향 제한
  CRDT, immutable, eventual 등 우회 패턴

다음 챕터 예고
  05 → 4문제 × 6레이어 비교 프레임 (이 레포의 격자)
  Ch6 → 무효화만 깊이 파헤치는 한 챕터
  Ch7 → 캐시 패턴: cache-aside, stampede, 부정 캐시
```

---

## 🤔 생각해볼 문제

**Q1.** "캐시 무효화가 어렵다"는 명제와 "분산 시스템에서 강한 일관성이 어렵다"는 명제는 본질적으로 같은가, 다른가? CAP 정리의 관점에서 정리하라.

**Q2.** MySQL이 8.0에서 쿼리 캐시를 *제거*했다. 같은 어려움(테이블 변경 → 다수 캐시 항목 무효화)이 다른 시스템(예: ElasticSearch 결과 캐시, GraphQL 응답 캐시)에서는 어떻게 다루어지는가? 그들은 왜 폐기하지 않았는가?

**Q3.** "stale 데이터가 응용에 미치는 영향이 *없도록* 응용을 설계하라"는 조언이 있다. 예를 들어 immutable data, CRDT, version-aware UI 등. 이런 *응용 수준 우회*가 무효화 문제를 *완전히 회피*할 수 있는가? 한계는?

> 💡 **해설**
>
> **Q1.** 본질적으로 *겹친다*. CAP 정리는 분산 시스템에서 네트워크 분할(P) 발생 시 일관성(C)과 가용성(A) 둘 중 하나를 포기해야 한다는 정리. 캐시 무효화는 정확히 이 문제의 변형 — 캐시 노드와 원본 사이에 분할이 생기면(메시지 손실, 노드 다운, 네트워크 지연), 강한 일관성을 유지하려면 캐시를 막거나(가용성 포기), 가용성을 유지하려면 stale을 허용해야(일관성 포기). 그러나 *완전히 같지는 않다*. (1) CAP는 동기적 합의 모델을 가정하는데 캐시는 보통 비동기적 알림. (2) CAP의 "일관성"은 linearizability, 캐시 문제는 보통 더 약한 수준(read-your-writes, monotonic read 등). (3) FLP 정리는 비동기 모델에서 합의의 불가능성을 말하는데, 캐시 무효화도 비슷한 의미에서 "완벽 동기화는 비동기 모델에서 불가능". 결론: 캐시 무효화는 CAP/FLP가 부과하는 근본 한계의 *실제적 구현 문제*고, 같은 수학적 한계 안에 있다. 그래서 "캐시 무효화 = 분산 합의 = 같은 어려움의 다른 표현"이라는 시각이 더 정확하다. Phil Karlton의 농담이 실은 깊은 진리인 이유.
>
> **Q2.** MySQL 쿼리 캐시 폐기의 직접 원인은 (a) 무효화 폭발 — INSERT/UPDATE 하나가 같은 테이블 참조 쿼리 수천 개를 무효화. (b) 멀티코어 캐시 락 경합 — 캐시 자체가 글로벌 락. (c) 효과 한계 — 쓰기 빈도가 높은 OLTP에선 거의 항상 stale. ElasticSearch는 다르게 푼다: (1) *세그먼트 불변성* — Lucene 세그먼트는 한 번 쓰면 immutable. 쓰기는 새 세그먼트로, 캐시는 세그먼트 단위라 무효화 폭발이 없음. (2) *Refresh interval* — 기본 1초마다 새 세그먼트 가시화, TTL과 비슷한 효과. (3) *Filter cache가 세그먼트 단위* — 무효화의 단위가 작음. GraphQL Apollo는 *정규화된 엔티티 단위 캐시* — 한 엔티티 변경은 그 엔티티만 무효화, 쿼리 전체 재계산 불필요. mutation 결과로 직접 cache.modify 가능. 즉 같은 어려움을 *데이터 모델 수준*에서 해결(불변 세그먼트, 정규화) → 무효화 단위를 작게 만들어 폭발 회피. MySQL 쿼리 캐시는 "텍스트 쿼리 → 결과"라 단위가 너무 커서 작은 단위로 쪼갤 수 없었던 게 폐기의 본질. 시사점: 무효화 문제는 *알고리즘이 아닌 데이터 모델*로 푸는 경우가 많다.
>
> **Q3.** 부분적으로 회피 가능하지만 *완전*하지는 않다. **회피의 메커니즘**: (a) immutable data — 새 버전을 새 키로 (예: `user:1:v123`), 옛 버전은 그대로 살아있음. 무효화 = "새 버전 키 발행". (b) CRDT — 동시 수정이 자동 병합되는 자료구조. 무효화 = "다른 노드의 update를 흡수". (c) version-aware UI — `<Cached version={v}>` 같은 컴포넌트가 버전 기반 갱신. (d) event sourcing — 상태가 아닌 이벤트를 저장하면 stale 상태가 의미 없어짐. **한계**: (1) immutable + 새 키 패턴은 "어느 버전이 *최신*인가"를 알려주는 인덱스가 필요 — 그 인덱스는 다시 무효화 문제. (2) CRDT는 특정 자료구조(counter, set, register)에만 자연스럽고, 일반 비즈니스 로직(예: "재고 ≥ 0")엔 안 맞음. (3) version-aware UI는 클라이언트가 *어느 버전을 보여줄지* 결정해야 하고, 그 결정은 결국 동기화 정보 — 무효화의 변형. (4) event sourcing은 read model이 다시 캐시가 됨 → 같은 문제 재발. **결론**: 응용 수준 우회는 무효화의 *형태*를 바꾸고 *영향*을 제한하지 *제거*하지 못한다. 그러나 영향 제한 자체가 큰 가치 — "stale 가능성을 응용 로직이 견딜 수 있게 만든다"는 게 분산 시스템 설계의 현실적 목표. 완벽 회피는 fiction, 영향 제한은 가능.

---

<div align="center">

**[⬅️ 이전: 캐시 = 4문제](./03-four-problems.md)** | **[다음: 비교 프레임 ➡️](./05-comparison-frame.md)**

</div>
