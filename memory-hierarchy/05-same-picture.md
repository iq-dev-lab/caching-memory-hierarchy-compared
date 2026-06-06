# 같은 그림 — 모든 캐시는 "느린 저장소 앞의 빠른 작은 저장소"

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- L1↔DRAM, Redis↔DB, CDN↔Origin, useMemo↔재계산이 *왜 같은 그림*인가?
- "느린 저장소 앞의 빠른 작은 저장소"라는 한 줄 정의가 어떻게 4문제(지역성·축출·쓰기·무효화)를 *자동으로* 만들어내는가?
- 같은 그림이 N층으로 반복되는 *재귀 구조*에서 각 레이어가 *4문제를 어떻게 다르게 푼다*는 말의 의미는?
- 이 챕터 5문서가 모두 *한 그림으로 수렴*한다는 통합 시각은?
- 다음 챕터(3~7)에서 4문제 각각을 깊이 파고들기 위한 "준비된 격자"는 무엇인가?

---

## 🔍 왜 이게 존재하는가 — 한 줄 그림

### 모든 캐시의 한 줄 정의

```
        ┌─────────┐         ┌─────────┐
요청 → │ 빠른 캐시 │ ← lazy ─│ 느린 원본 │
        │  (작음)  │  load   │  (큼)    │
        └─────────┘         └─────────┘
              │
        ┌─────┴─────┐
        │ HIT?      │
        ├ Yes → 반환 (빠름)
        └ No  → 원본 가서 가져옴, 캐시에 저장, 반환 (느림)

이 그림이 *모든* 캐시 시스템의 본질.
다른 모든 것은 이 그림의 *상세* (파라미터 선택).
```

### 한 줄 그림이 *자동으로 만들어내는* 4 문제

```
1. 무엇을 캐시할 것인가? (지역성)
   → 빠른 캐시가 *작기* 때문에 모든 데이터를 못 넣음
   → "다음에 또 요청될 가능성이 높은 것"만 넣어야 함
   → 통계적 가정 = 시간/공간/분기 지역성
   → Ch3에서 깊이 다룸

2. 캐시가 가득 차면 누구를 뺄 것인가? (축출)
   → 빠른 캐시가 작아서 새 데이터 들이려면 *낡은 데이터 빼야 함*
   → LRU / LFU / Clock / ARC / TinyLFU / 의사-LRU
   → Ch4에서 깊이 다룸

3. 캐시에 쓴 값을 언제 원본에 반영할 것인가? (쓰기)
   → 빠른 캐시에 쓰면 원본은 *순간 stale*
   → write-through / write-back / write-around
   → Ch5에서 깊이 다룸

4. 원본이 바뀌면 캐시는 어떻게 알 것인가? (무효화)
   → 원본을 다른 곳에서 바꾸면 캐시는 *자동으로* 모름
   → TTL / 이벤트 기반 / MESI / IC bust / CDN purge
   → Ch6에서 깊이 다룸 (가장 어려운 문제)
```

### 한 줄 그림이 *수직으로* 반복

```
요청
  ↓
L1 ← lazy load ← L2 ← lazy load ← L3 ← lazy load ← DRAM
                                                     ↓
                                                Page Cache ← SSD
                                                     ↓
                                                Buffer Pool ← SSD
                                                     ↓
                                                Redis ← DB
                                                     ↓
                                                CDN ← Origin
                                                     ↓
                                                useMemo ← 실제 계산

각 화살표가 같은 그림.
N층의 같은 패턴 = "재귀 캐싱" (Ch3에서 본).
```

---

## 😱 잘못된 이해

### Before: 각 캐시는 *다른 종류*다

```
❌ 잘못된 이해
"CPU 캐시는 하드웨어, Redis는 소프트웨어, CDN은 네트워크 — 셋은 완전히 다른 것"

✅ 실제
구현 매체는 다르지만 *모델*은 같다.
  - 빠른 저장소, 작은 사이즈
  - 느린 저장소, 큰 사이즈
  - lazy load
  - 4 문제 (지역성, 축출, 쓰기, 무효화)

→ 본질이 같으면 한 사람이 다 이해할 수 있다.
→ "Redis만 잘 아는 사람"과 "CDN만 잘 아는 사람"이
   같은 회의에서 *말이 안 통하는 이유*는 본질을 못 보기 때문.
```

### Before: 캐시는 그냥 "더 빠르게 하는 트릭"

```
❌ 잘못된 이해
"캐시는 성능 최적화. 없어도 동작."

✅ 실제
캐시는 *6자릿수 지연 격차에 대한 강제 응답*.
없으면 CPU는 사실상 10MHz, 웹은 사실상 멈춤.
"트릭"이 아니라 *시스템의 1차 구성 요소*.

→ 캐시 이해 = 시스템 이해의 절반.
→ 캐시 무효화가 "컴퓨터 과학의 2대 난제"인 이유.
```

### Before: 한 곳의 캐시만 잘 알면 된다

```
❌ 잘못된 이해
"우리는 Redis만 쓰니까 Redis만 잘 알면 된다"

✅ 실제
한 사용자 요청이 7층 캐시를 통과한다 (Ch3).
어느 한 층에서 문제가 나면 *위/아래 층의 상태로* 결과가 결정.
한 층만 알면 "왜 가끔 느려지는지" 영원히 못 푼다.

→ 횡단 비교의 가치 = *나란히 두고 같은 격자에 매핑*
```

---

## ✨ 올바른 이해와 패턴

### After: 모든 캐시를 *같은 격자*에 매핑

```
"4 문제 × 6 레이어" 격자

         |     지역성      |    축출       |   쓰기 정책     |   무효화          |
─────────────────────────────────────────────────────────────────────────────────
CPU L1   | 시간/공간 (라인) | 의사-LRU 트리 | write-back     | MESI              |
CPU L3   | 시간/공간       | 의사-LRU      | write-back     | MESI              |
TLB      | 가상주소 지역성  | 의사-LRU      | -              | TLB shootdown     |
OS PC    | 시간/공간       | active/inactive| writeback queue| explicit drop     |
DB BP    | 시간 (페이지)    | young/old LRU | WAL + flush    | 트랜잭션 격리     |
Redis    | Zipf (키)       | allkeys-lru   | RDB/AOF        | TTL/explicit DEL  |
CDN      | URL 지역성      | LRU + TTL     | (정적, 거의 없음)| TTL/purge tag    |
Browser  | URL/리소스 지역성| LRU + TTL     | (보통 안 함)    | Cache-Control     |
useMemo  | 의존성 1슬롯    | 1슬롯 강제축출 | 항상 새값       | deps 비교          |
V8 IC   | 호출 지점 지역성 | mono->poly->mega| -            | hidden class 변경 |

→ 각 셀에 *해당 레이어가 4문제를 어떻게 풀었는가*가 들어 있음.
→ 이 격자가 Ch3-7의 전체 학습 지도.
```

### After: 각 셀의 결정에는 *이유*가 있다

```
왜 CPU는 *의사-LRU*인가? 진짜 LRU는?
  → 하드웨어 비용. 진짜 LRU는 N!개 순열을 추적해야 함 (8-way set이면 8!=40320)
  → 의사-LRU는 트리 비트 N-1개로 근사 → 회로 비용 1/100
  → 답: "정확한 LRU"가 좋지만 *하드웨어 비용*이 막았다

왜 OS Page Cache는 *Clock*(LRU 근사)인가?
  → 매 페이지 액세스마다 LRU 리스트 조작하면 락 경합
  → reference bit 한 비트만 두고 주기적으로 스캔
  → 답: 락 경합 비용

왜 Redis는 *샘플링 LRU*인가?
  → 키 N개의 정확한 LRU를 인메모리에 유지하면 메모리 +25%
  → 샘플 5개에서 가장 오래된 것 → 정확도는 LRU의 90%+
  → 답: 메모리 효율 vs 정확도 트레이드

왜 CDN은 *LRU + TTL*인가?
  → 콘텐츠가 정적, 일관성보다 신선도가 더 중요
  → TTL이 강제 축출 + 무효화 두 역할 동시
  → 답: 일관성 요구가 약함

왜 useMemo는 *1슬롯*인가?
  → 함수 호출은 보통 *직전 입력*만 캐싱해도 효과
  → 슬롯 N개 유지하면 메모리 비용 + 더티 추적 비용
  → 답: 가장 단순한 캐시 (memoization-of-one)

→ 모든 결정은 *그 레이어 고유의 제약*에서 나옴.
→ 격자의 각 셀은 *우연이 아닌 강제*.
```

### After: 같은 그림의 *변주(variation)*

```
변주 1 — Direct-mapped vs Set-associative vs Fully associative
  Direct: 한 슬롯 하나에 매핑 (CPU L1 일부)
  Set: 슬롯 그룹 안에서 자유 (CPU L1-L3 대부분)
  Full: 모든 슬롯 자유 (TLB 일부, Redis)
  → 각각 trade-off: 회로 비용 vs 충돌 비율

변주 2 — Inclusive vs Exclusive
  Inclusive: 아래층이 위층의 슈퍼셋 (Intel L3)
  Exclusive: 아래층은 위층에 없는 것만 (AMD L3)
  → 일관성 vs 용량 trade-off

변주 3 — Write-through vs Write-back
  Through: 캐시 쓰면 즉시 원본도 (안전, 느림)
  Back: 캐시만 쓰고 나중에 원본 (빠름, 일관성 어려움)
  → 모든 레이어가 둘 중 하나 선택

변주 4 — Push vs Pull invalidation
  Push: 원본 변경 시 캐시에 알려줌 (MESI, CDN purge)
  Pull: 캐시가 만료 후 다시 확인 (TTL, ETag revalidation)
  → 일관성 강도와 비용 trade-off

→ 변주들은 *같은 기본 그림에 다른 파라미터를 끼운 것*.
→ "한 변주만 봐 온 사람"이 다른 변주를 만나면 혼란.
→ 격자가 답을 준다.
```

---

## 🔬 레이어 가로지르기 — 한 워크로드, 모든 레이어의 *같은 그림*

### 시나리오: 사용자가 "베스트셀러" 페이지를 본다

```
[useMemo (React)]
  빠른: useMemo 슬롯 (메모이즈된 displayList)
  느린: formatBestseller(rawData) 재계산
  지역성: deps == [rawData.id]
  축출: 1슬롯
  쓰기: 항상 새 값 덮어쓰기
  무효화: deps 변경

[HTTP/Browser cache]
  빠른: 디스크/메모리 캐시 (3MB JSON)
  느린: 네트워크 fetch
  지역성: URL + Vary 헤더
  축출: 디스크 capacity LRU
  쓰기: 보통 안 함 (read-only)
  무효화: Cache-Control max-age

[CDN edge]
  빠른: edge cache (예: 500GB SSD per PoP)
  느린: origin 응답 (NYC → 도쿄)
  지역성: URL hash
  축출: LRU + TTL
  쓰기: read-only (가끔 push purge)
  무효화: TTL + tag purge

[App Redis]
  빠른: Redis (인메모리)
  느린: DB 쿼리 결과
  지역성: key:bestseller:2026-06
  축출: allkeys-lru
  쓰기: write-aside (앱이 직접)
  무효화: TTL 60s + 명시적 DEL

[DB Buffer Pool]
  빠른: BP page (DRAM)
  느린: SSD 페이지
  지역성: B+Tree 페이지의 시간 지역성
  축출: young/old sublist LRU
  쓰기: write-back + WAL
  무효화: 트랜잭션 isolation MVCC

[OS Page Cache]
  빠른: kernel page (DRAM)
  느린: SSD 블록
  지역성: 파일 오프셋 + readahead
  축출: active/inactive Clock
  쓰기: writeback (dirty pages)
  무효화: 직접 호출 없음, drop_caches로 강제

[CPU L1/L2/L3]
  빠른: SRAM (L1 32KB, L3 32MB)
  느린: DRAM
  지역성: 64B 라인의 공간 지역성
  축출: 의사-LRU
  쓰기: L1/L2 보통 write-back
  무효화: MESI (M/E/S/I)

→ 7층 모두 *같은 그림*의 변주.
→ 4문제 격자에 각자의 답이 매핑.
→ 한 요청이 7번 같은 패턴을 통과.
```

---

## 💻 실험으로 확인하기 — 한 워크로드, 7층 공통 측정

### 통합 실험: 같은 그림이 정말 같은 식으로 동작하나

```bash
#!/bin/bash
# unified-experiment.sh
# 한 요청이 7층 캐시를 통과할 때 *공통 패턴*을 검증

# 1) 모든 캐시 cold
echo 3 | sudo tee /proc/sys/vm/drop_caches
mysql -e "FLUSH TABLES;"
redis-cli FLUSHDB
curl -X PURGE https://cdn.example.com/api/bestseller

# 2) 첫 요청 — 모든 캐시 miss (=원본까지 lazy load)
echo "=== Cold request ==="
time curl -sI https://cdn.example.com/api/bestseller | grep -E 'X-Cache|Age'
# X-Cache: MISS
# Age: 0
# real 0m0.180s

# 3) 두 번째 요청 — *위에서 본 캐시들에 lazy loaded*
echo "=== Warm 1 ==="
time curl -sI https://cdn.example.com/api/bestseller | grep -E 'X-Cache|Age'
# X-Cache: HIT
# Age: 5
# real 0m0.015s

# 4) 백엔드 각 층의 hit rate 확인
echo "=== Backend layers ==="
redis-cli INFO stats | grep -E 'hits|misses'
mysql -e "SELECT HIT_RATE FROM information_schema.innodb_buffer_pool_stats;"
# 모두 hit으로 잡힘 (이미 채워졌으므로)

# 5) 동일 요청 100회 → 평균 응답 측정
echo "=== Stress (100 req) ==="
for i in {1..100}; do
  curl -sw '%{time_total}\n' -o /dev/null https://cdn.example.com/api/bestseller
done | awk '{sum+=$1} END {print "avg:", sum/NR*1000, "ms"}'
# avg: 13.5 ms

# 6) "같은 그림"의 정량 증거
# 모든 캐시 hit 평균 13ms
# 모든 캐시 miss 평균 180ms
# 13배 차이 = 같은 그림이 7번 누적된 효과
```

### 실험: 4 문제가 *자동으로* 등장함을 확인

```python
# minimal-cache.py — "느린 저장소 앞의 빠른 작은 저장소" 모델
# 단순한 LRU 캐시를 만들고 4 문제가 자동 등장하는지 확인

from collections import OrderedDict
import time
import random

class Cache:
    def __init__(self, capacity, source):
        self.capacity = capacity      # 빠른 캐시 (작음)
        self.source = source          # 느린 원본 (큼)
        self.data = OrderedDict()
        self.stats = {'hits':0, 'misses':0, 'evictions':0}

    def get(self, key):
        # 문제 1: 지역성 — 어떤 키를 캐싱?
        if key in self.data:
            self.data.move_to_end(key)   # LRU 업데이트
            self.stats['hits'] += 1
            return self.data[key]
        
        # cache miss → 원본 가서 lazy load
        self.stats['misses'] += 1
        time.sleep(0.01)   # 느린 원본 시뮬레이션
        value = self.source[key]
        
        # 문제 2: 축출 — 가득 차면 누구를?
        if len(self.data) >= self.capacity:
            evicted = self.data.popitem(last=False)   # LRU
            self.stats['evictions'] += 1
        
        self.data[key] = value
        return value
    
    def put(self, key, value):
        # 문제 3: 쓰기 정책 — write-through?
        self.source[key] = value         # write-through
        self.data[key] = value
        self.data.move_to_end(key)
    
    def invalidate(self, key):
        # 문제 4: 무효화
        if key in self.data:
            del self.data[key]

# 사용
source = {i: f"value-{i}" for i in range(10000)}    # 큰 원본
cache = Cache(capacity=100, source=source)          # 작은 빠른 캐시

# Zipf 분포로 액세스
for _ in range(10000):
    key = int(random.paretovariate(1.5)) % 1000
    cache.get(key)

print(cache.stats)
# {'hits': 8421, 'misses': 1579, 'evictions': 1479}
# 워킹 셋(Zipf) > capacity(100) 이지만 hot set이 fit 되어 ~84% hit
```

```
이 33줄 코드에 4 문제가 *전부* 등장:
  - get(): 지역성 (어떤 키를 캐싱)
  - get() 내 if len: 축출
  - put(): 쓰기 정책
  - invalidate(): 무효화

→ "느린 저장소 앞의 빠른 작은 저장소" 모델이
  *자동으로* 4 문제를 만들어냈다.
→ 모든 캐시는 이 33줄의 *변주*.
```

### 실험: 한 그림의 다른 *언어 구현*

```javascript
// JavaScript의 동일한 그림
class Cache {
  constructor(cap, source) {
    this.cap = cap;
    this.source = source;
    this.data = new Map();   // JS Map은 insertion order 유지 = LRU 가능
  }
  get(k) {
    if (this.data.has(k)) {
      const v = this.data.get(k);
      this.data.delete(k); this.data.set(k, v);   // LRU 업데이트
      return v;
    }
    const v = this.source.get(k);
    if (this.data.size >= this.cap) {
      const oldest = this.data.keys().next().value;
      this.data.delete(oldest);
    }
    this.data.set(k, v);
    return v;
  }
}

// Rust
struct Cache<K, V> { cap: usize, source: Box<dyn Source<K,V>>, data: LruMap<K,V> }
impl<K: Eq+Hash+Clone, V: Clone> Cache<K,V> {
    fn get(&mut self, k: K) -> V {
        if let Some(v) = self.data.get(&k) { return v.clone(); }
        let v = self.source.fetch(k.clone());
        if self.data.len() >= self.cap { self.data.pop_lru(); }
        self.data.insert(k, v.clone());
        v
    }
}

// 모두 같은 그림. 언어 차이는 표현만.
```

---

## 📊 측정 — 한 그림의 *수직* 분포

### "느린 저장소 / 빠른 캐시" 격차의 자릿수

```
| 캐시 → 원본            | 빠른 (캐시)  | 느린 (원본)   | 격차    | hit rate |
|------------------------|--------------|---------------|---------|----------|
| L1 → L2               | 1 ns         | 4 ns          | 4×      | 95%      |
| L2 → L3               | 4 ns         | 15 ns         | 4×      | 80%      |
| L3 → DRAM             | 15 ns        | 100 ns        | 7×      | 70%      |
| TLB → Page Table walk | 1 ns         | 50 ns         | 50×     | 99%      |
| Page Cache → SSD      | 100 ns       | 100 µs        | 1000×   | 99%      |
| BP → SSD              | 100 ns       | 100 µs        | 1000×   | 99%      |
| Redis → DB            | 500 µs       | 5 ms          | 10×     | 95%      |
| CDN → Origin          | 15 ms        | 150 ms        | 10×     | 85%      |
| Browser → Network     | 0 ms         | 100 ms        | ∞       | 50%      |
| useMemo → compute     | 0            | 가변          | -       | 가변     |

평균 격차: ~100× (자릿수 차이 큼 = 캐시 가치 큼)
평균 hit rate: 80%+

→ 10층의 *같은 그림*이 시스템 안에 동시에 존재.
→ 각 층이 *자기 격차*에 대해 *자기 답*을 가짐.
```

### 모든 캐시가 *동시에* 작동했을 때 효과

```
가상 요청: 사용자가 "베스트셀러" 페이지 새로고침

모든 캐시 비활성화:
  CPU → DRAM 매번 → 100배 느림
  앱 → DB 매번 → 50배 느림
  HTTP → 항상 origin → 30배 느림
  곱하면: 100 × 50 × 30 = 150,000배 느림 (이론)
  실제로는 *시스템이 안 동작*함.

모든 캐시 활성화:
  CPU 캐시 95% hit
  Page Cache 99% hit
  Buffer Pool 99% hit
  Redis 95% hit
  CDN 85% hit
  Browser 60% hit
  
  실제 응답: 15 ms (모두 hit)
  이론 응답 (캐시 없음): 150 ms+
  → 10배 차이
  
→ 같은 그림이 *10층 누적*되어 사용자 체감 결정
```

### 격자 채우기 (4 문제 × 6 레이어)

```
              | 지역성        | 축출          | 쓰기          | 무효화          |
─────────────────────────────────────────────────────────────────────────────────
CPU L1       | 64B 라인       | 의사-LRU      | write-back    | MESI            |
CPU L3       | 64B 라인       | 의사-LRU      | write-back    | MESI            |
TLB          | 4KB 페이지     | LRU          | -             | TLB shootdown   |
OS PageCache | 4KB 페이지     | active/inactive| writeback   | drop_caches     |
DB BP        | 16KB 페이지    | young/old LRU | WAL + flush  | MVCC isolation  |
Redis        | 키 단위        | allkeys-lru   | RDB/AOF      | TTL + DEL       |
CDN          | URL          | LRU + TTL     | (read-only)   | TTL + purge     |
Browser      | URL          | LRU + TTL     | (보통 no)    | Cache-Control   |
useMemo      | deps         | 1 슬롯        | 항상 새       | deps 비교        |
V8 IC       | 호출 지점     | mono→poly→mega| -           | hidden class     |

→ Ch3 (지역성) = 첫 컬럼 깊이
→ Ch4 (축출) = 둘째 컬럼 깊이
→ Ch5 (쓰기) = 셋째 컬럼 깊이
→ Ch6 (무효화) = 넷째 컬럼 깊이
→ Ch7 (패턴) = 전체 격자의 실전 적용

이 격자가 Ch3-7의 *학습 지도*.
```

---

## 🤔 트레이드오프

```
"같은 그림"이라는 통합 시각의 *이점*:
  ✅ 한 캐시를 이해하면 다른 캐시도 *빠르게* 이해
  ✅ 새 캐시 시스템(예: LLM KV cache)을 만나도 즉시 4문제로 분해
  ✅ 다른 팀과 같은 언어로 대화 (네트워크 ↔ DB ↔ 프론트엔드)
  ✅ 운영 사고를 *어느 레이어의 어느 문제*로 즉시 분류

통합 시각의 *함정*:
  ❌ 미세한 차이를 *못 보고* 일반화하기 쉬움
    예: CPU MESI와 CDN purge가 "같은 무효화"라 해도
       구현 비용이 자릿수 단위로 다름
  ❌ 한 레이어의 *고유한 최적화*를 놓침
    예: BP의 young/old sublist는 "scan-resistant"라는 고유 기능
  ❌ "모든 캐시는 같다"는 오해 → 잘못된 일반화로 운영 사고
  ❌ 격자를 외우는 것이 *답*이 아님 — *왜 그 답*인지 알아야 응용 가능

올바른 사용:
  → 격자는 *프레임*, 셀은 *해당 레이어의 답*
  → 새 문제를 만나면 격자에 *어디에 속하는지* 먼저 분류
  → 그 후 그 레이어의 *고유 제약*을 봐서 답을 도출

다음 단계 (Ch3-7):
  Ch3 — 지역성: 4문제 격자의 첫 컬럼을 *모든 레이어*에서 깊게
  Ch4 — 축출:   둘째 컬럼 깊게 (LRU 변주 동물원)
  Ch5 — 쓰기:   셋째 컬럼 깊게 (MESI, WAL, SWR)
  Ch6 — 무효화: 넷째 컬럼 깊게 (가장 어려운 문제)
  Ch7 — 패턴:   격자 전체의 *실전 적용* (cache-aside, stampede 등)
```

---

## 📌 핵심 정리

```
모든 캐시의 한 줄 정의
  "느린 저장소 앞의 빠른 작은 저장소"
  + lazy load 메커니즘

이 정의가 *자동으로* 만드는 4 문제
  ① 지역성    — 무엇을 캐싱?
  ② 축출      — 가득 차면 누구를?
  ③ 쓰기 정책 — 캐시 갱신을 언제 원본에?
  ④ 무효화    — 원본 바뀌면 캐시는 어떻게 알지?

같은 그림의 *재귀*
  요청 → L1 → L2 → L3 → DRAM → Page Cache → BP → Redis → CDN → useMemo
  N층의 *같은 패턴*이 메모리 계층을 형성 (Ch3에서 본 "재귀 캐싱")

레이어마다 *다른 답*인 이유
  각 레이어 고유의 제약:
  - 하드웨어 비용 (CPU 의사-LRU)
  - 락 경합 (OS Clock)
  - 메모리 효율 (Redis 샘플링 LRU)
  - 일관성 요구 (Browser, CDN: TTL)
  - 단순성 (useMemo 1슬롯)

4 문제 × 6 레이어 격자
  Ch3-7의 학습 지도
  새 캐시 시스템도 즉시 격자에 매핑 가능

이 챕터의 한 줄 요약
  6자릿수 지연 격차 (01번)
  → 워킹 셋이 캐시를 강요 (02번)
  → 한 층으로 부족해 재귀 캐싱 (03번)
  → 같은 지표를 6 도구로 측정 (04번)
  → 모두 *같은 그림*의 변주 (05번 = 지금 문서)
  → 4 문제 격자가 Ch3-7로 이어지는 다리

다음 챕터 예고 (Ch3-7)
  Ch3 지역성        — 첫 컬럼 깊이
  Ch4 축출          — 둘째 컬럼 깊이
  Ch5 쓰기 정책     — 셋째 컬럼 깊이
  Ch6 무효화        — 넷째 컬럼 깊이 (제일 어려운)
  Ch7 패턴과 안티패턴 — 격자 전체의 실전 적용

마지막 한 줄
  "한 시스템의 캐시를 쓰는 것과,
   모든 캐시가 같은 4문제를 다르게 푼 것임을 아는 것은 다르다"
```

---

## 🤔 생각해볼 문제

**Q1.** "느린 저장소 앞의 빠른 작은 저장소" 한 줄 정의에 *맞지 않는* 시스템을 한 가지 들어보라. 그게 정말 캐시가 *아닌지*, 아니면 *변형된 캐시*인지 분석하라.

**Q2.** Ch3-7로 들어가기 전에, *어떤 새로운 캐시 시스템*(예: LLM의 KV cache, RDBMS의 Plan Cache, JIT 코드 캐시 등)을 골라 4문제 격자에 매핑해보라. 매핑 결과 중 *어느 문제가 가장 까다로운지*, 그 이유는?

**Q3.** "캐시는 컴퓨터 과학의 2대 난제 중 하나(무효화)와 직결된다"는 명제가 사실이라면, 캐시를 *추가*하는 결정을 할 때 가장 먼저 물어야 할 질문은 무엇이며, 어떤 시그널이 "이 캐시는 *추가하지 말아야* 한다"를 가리키는가?

> 💡 **해설**
>
> **Q1.** 후보 시스템: (a) *프리페칭 (prefetching)* — CPU가 *예측해서 미리* DRAM 데이터를 L1으로 가져옴. lazy load의 *반대* (eager load). 그러나 본질은 "빠른 저장소(L1)에 느린 저장소(DRAM)의 일부를 둠"이라 같은 그림. *접근 정책*(lazy vs eager)만 변형. 답: 변형된 캐시. (b) *Logging system (write-only)* — 로그 파일은 *쓰기만* 받고 *읽기 일관성을 요구하지 않음*. "빠른 저장소"가 없음, 그냥 append. 답: 캐시 아님 (캐시의 특징인 "느린 원본의 부분 집합 보관"이 없음). (c) *Database Index* — 인덱스는 테이블의 *부분 집합*을 *다른 자료구조*로 보관. 빠른 검색을 위해. 캐시인가? 미묘함 — 인덱스는 *항상 일관성 보장*(쓰기 시 즉시 갱신), lazy load 아님(*항상* 있음). 그러나 본질은 "느린 풀스캔 vs 빠른 인덱스 룩업". 답: 캐시의 *극단적 변종* (write-through + 100% capacity + 0 eviction). (d) *Content-Addressable Storage* — 해시로 데이터 저장. 캐시인가? 보통 캐시 아님 (모든 데이터 영속 저장). 결론: "빠른 작은 저장소 + 느린 큰 원본 + lazy load"는 *전형적* 캐시 정의이고, prefetching/index 같은 변형들은 이 정의를 *완화 또는 강화*한 것이지 *다른 것이 아님*. "캐시 아닌" 시스템은 보통 *영속성 자체가 주 목적*인 시스템 (로그, 영구 저장소).
>
> **Q2.** 예: LLM의 KV cache (트랜스포머 추론에서 attention의 K, V를 시퀀스 길이만큼 캐싱). (1) *지역성*: 시퀀스의 시간 지역성 — 이전 토큰의 K, V는 *항상* 다음 토큰 생성에 쓰임. 100% 지역성. (2) *축출*: 컨텍스트 윈도우가 넘으면? sliding window attention의 경우 *FIFO*(가장 오래된 토큰 K/V 버림). Mistral 같은 일부 모델은 sink token + sliding을 함께 씀. 보통 *capacity = 컨텍스트 윈도우*. (3) *쓰기 정책*: 매 토큰 생성마다 새 K, V 추가. write-through (텍스트 토큰이 그대로 캐시에 들어감). (4) *무효화*: 시스템 prompt가 바뀌면? 새 대화 시작이면? *전체 KV cache 폐기*. 매번 새 대화는 cold start. 부분 prefix sharing(같은 시스템 prompt 공유)이 최근 최적화 주제 (PagedAttention, vLLM의 prefix cache). 가장 까다로운 문제: *무효화 (4)*. 이유: prompt가 1토큰만 달라도 그 이후 모든 K, V가 *다른 값* — partial invalidation 불가, 전체 폐기. 그래서 LLM 서빙 인프라가 "비슷한 prompt를 그룹화해서 prefix를 공유"하는 매우 정교한 무효화/공유 전략을 만듦. 이는 Ch6의 무효화 문제와 정확히 같은 패턴 (push vs pull, granularity). 4 문제 격자에 새 시스템을 매핑하면 *어디가 위험한지 즉시 식별*되는 좋은 예시.
>
> **Q3.** 가장 먼저 물어야 할 질문: "이 데이터의 *원본이 바뀔 때* 캐시를 어떻게 무효화할 것인가?" 그 답이 분명하지 않으면 *캐시를 만들지 말아야 함*. "이 데이터는 자주 안 바뀌니까 TTL만 길게 잡으면 됨"이라는 답이라면 안전. "원본이 자주 바뀌고 강한 일관성 필요"라면 캐시가 사고를 만들 가능성 큼. 추가 시그널들 (캐시를 *추가하지 말아야* 한다는 신호): (a) *데이터 변경 빈도가 높음*: write 비율이 read의 10% 이상 — 무효화 비용이 캐시 이득 잠식. (b) *강한 일관성 요구*: 금융 잔고, 재고, 권한 — stale 데이터가 *사용자 피해*나 *법적 문제*를 만들면 캐시 위험. (c) *데이터 크기가 작거나 액세스 패턴이 무작위*: 캐시가 의미 있는 hit rate를 못 줌. (d) *원본이 이미 빠름*: DB 쿼리가 평균 1ms인데 Redis 캐시 추가 → 0.5ms로 줄이는 *이득*이 일관성 비용보다 작음. (e) *디버깅 인력 제한*: 한 명의 엔지니어가 6 레이어 stale 추적할 수 없는 조직이라면 깊이 줄여야. (f) *비용 제약*: Redis 인스턴스 운영비가 캐시 이득을 상쇄. (g) *데이터의 freshness 요구*: "주가는 1초 이내 신선"이라면 캐시 TTL 1초 = 거의 캐시 안 됨. 결론: 캐시는 *기본값이 No*여야 한다 — 추가의 이유가 명확하고, 무효화 전략이 *처음부터* 설계됐을 때만 추가. "성능 위해 일단 캐시 두자"는 가장 자주 후회의 원인. Ch3-7이 답하는 것: *언제 캐시를 추가하고, 어떻게 4문제를 모두 풀 것인가*. 답을 모두 알 때 비로소 캐시 추가 결정이 안전해진다.

---

<div align="center">

**[⬅️ 이전: 측정](./04-measurement.md)** | **[홈으로 🏠](../README.md)**

</div>
