# 지역성의 보편성 — 캐시가 효과적인 단 하나의 통계적 가정

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 시간 지역성/공간 지역성/분기 지역성이 *왜 같은 가정의 변형*인가?
- 캐시가 효과적인 이유는 "왜 세상이 *균등 분포*가 아닌가"라는 질문과 어떻게 같은가?
- CPU 분기 예측, V8 IC, HTTP request coalescing, 사람의 검색 패턴이 *모두 같은 통계*에 의지하는가?
- 캐시가 *완전히 실패하는 워크로드*는 어떤 모양인가?
- Zipf 분포가 캐시 설계자에게 왜 선물인가?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시는 "다음에 또 볼 것"을 가정해야 한다

```
캐시의 본질:
  "원본에서 한 번 가져온 데이터를 *재사용*할 수 있다고 믿고" 보관한다.
  
  만약 모든 접근이 균등 분포라면 (각 항목이 동일한 확률로 접근):
    캐시 크기 C, 전체 항목 N
    임의의 접근이 캐시에 있을 확률 = C/N
    N >> C 일 때 히트율 ≈ 0
    → 캐시는 의미 없음

  현실은 균등 분포가 아니다.
    소수 항목이 다수 접근을 받는다 (Zipf, Power law)
    최근 접근한 항목이 다시 접근될 가능성이 높다 (시간 지역성)
    옆 주소가 함께 접근된다 (공간 지역성)
    분기 패턴이 비슷하게 반복된다 (분기 지역성)
  
  → 이 *비균등성*이 캐시의 존재 근거.
```

### 균등 분포에서 캐시는 무력하다

```c
// 균등 분포 워크로드 — 캐시가 효과적이지 않은 예
#define N (1024 * 1024 * 1024)  // 1GB
char* huge = malloc(N);
srand(time(0));

for (int i = 0; i < 1000000; i++) {
    int idx = rand() % N;  // 완전히 랜덤
    sum += huge[idx];
}

// L1 32KB, L2 1MB, L3 32MB, DRAM 64GB
// 1GB 중 랜덤 인덱스 → 어느 캐시에도 들어맞을 확률 ≈ C/1GB
//   L1 히트율 ≈ 32K/1G   = 0.003%
//   L2 히트율 ≈ 1M/1G    = 0.1%
//   L3 히트율 ≈ 32M/1G   = 3%
// → 거의 모든 접근이 DRAM, 캐시 사실상 무력

// 반대로 지역성 있는 워크로드
for (int i = 0; i < 1000000; i++) {
    sum += huge[i % 8192];  // 8KB만 반복 접근
}
// L1 히트율 ≈ 99% → DRAM 거의 안 침
```

---

## 😱 잘못된 이해

### Before: "지역성은 CPU 캐시 얘기일 뿐"

```c
// ❌ 잘못된 이해
// "공간 지역성, 시간 지역성은 학교에서 배운 CPU 캐시 개념. 응용 개발자는 몰라도 됨"

// ✅ 실제:
// 지역성은 "통계적 가정"이지 특정 하드웨어의 특성이 아니다.
// 같은 가정이 작동하는 곳:
//   - CPU L1/L2/L3 (캐시라인 prefetch)
//   - OS page cache (readahead)
//   - DB buffer pool (page-level)
//   - Redis (hot key, key prefix)
//   - HTTP/CDN (인기 URL, 같은 path 반복 요청)
//   - V8 IC (같은 hidden class)
//   - 사람의 행동 (검색어 long tail, 페이스북 친구 그래프)
// 지역성이 없는 곳에서는 *어떤 캐시도* 작동하지 않는다.
```

### Before: "시간/공간 지역성은 별개의 개념"

```c
// ❌ 잘못된 이해
// "시간 지역성과 공간 지역성은 다른 두 가지 현상"

// ✅ 실제:
// 둘 다 "확률 분포의 군집성(clustering)"의 두 축이다:
//   - 시간 지역성: 시간 축의 군집성 (t에 접근한 X는 t+δ에 또 접근됨)
//   - 공간 지역성: 주소 축의 군집성 (X에 접근하면 X+1도 곧 접근됨)
// 같은 통계적 가정의 두 차원.
// "분기 지역성"은 제어 흐름 축의 군집성 — 같은 가정의 3번째 차원.
// → 캐시 설계자는 "어떤 축에서 군집성을 가정하는가"를 선택한다.
```

### Before: "캐시가 효과적이면 무한히 효과적"

```c
// ❌ 잘못된 이해
// "히트율이 90%면 90% 빨라진다. 99%면 99% 빨라진다."

// ✅ 실제:
// Amdahl의 법칙 변형:
//   speedup = t_miss / (p_hit * t_hit + p_miss * t_miss)
// 히트율이 99%여도 t_miss가 1000배라면 평균은 hit의 11배만 빠름.
// 또 히트율 자체가 워크로드 분포에 의존 — Zipf가 강하면 작은 캐시도 효과적,
// 평평한 분포면 캐시를 키워도 한계 효용 작음.
// "지역성이 충분한가"가 캐시 효과의 상한을 결정한다.
```

---

## ✨ 올바른 이해와 패턴

### After: 지역성 = 비균등 분포의 다른 이름

```
"왜 캐시가 효과적인가" = "왜 세상이 균등 분포가 아닌가"

세 가지 비균등 분포 (모두 캐시의 친구):

  1. Zipf / Power law (항목별 인기)
     상위 1%의 항목이 50%의 접근을 받음
     예: 위키피디아 페이지뷰, 트위터 트렌드, 인기 검색어
  
  2. Recency bias (최근 편향)
     최근 일주일 게시물이 전체 조회의 80%
     예: 뉴스, 타임라인, 채팅
  
  3. Cluster locality (군집)
     A를 본 사용자가 B도 본다
     예: 같은 카테고리 상품, 친구의 친구
```

### After: 3가지 지역성의 통일된 정의

```
지역성 = P(다음에 X 접근 | 최근 X 접근) > P(X 접근)

  시간 지역성 (Temporal Locality):
    X = 같은 주소/키/항목
    "최근 본 건 또 본다"
    예: 반복문 변수, 핫 키, 자주 본 동영상

  공간 지역성 (Spatial Locality):
    X = 주변 주소/이웃 키
    "옆 것도 같이 본다"
    예: 배열 순회, 같은 페이지 안의 행, 같은 prefix의 키

  분기 지역성 (Branch Locality):
    X = 제어 흐름의 다음 경로
    "같은 길로 갈 가능성"
    예: 루프, 일반 케이스 if, 같은 hidden class

→ 세 가지 모두 "다음 접근이 과거와 통계적으로 묶여 있다"는 같은 가정.
```

### After: 지역성이 가능케 하는 정책 매핑

```
지역성       →  주된 캐싱 전략
─────────────────────────────────────
시간         →  LRU/LFU (최근/자주 본 것 유지)
공간         →  prefetch, line/page 단위 가져오기
분기         →  branch predictor, inline cache

각 정책은 "어떤 종류의 군집성을 가정"하는가의 선언이다.
워크로드의 분포가 가정과 일치하면 효과적,
불일치하면 캐시가 무력해진다.
```

---

## 🔬 레이어 가로지르기 — 같은 지역성이 6레이어에서 다르게 작동한다

### 1. CPU 분기 예측 (분기 지역성)

```c
// 분기 예측기는 "이번 분기가 과거와 같이 갈 것"을 가정
if (x > 0) {       // 99%가 true → BTB가 학습
    fast_path();
} else {
    slow_path();
}

// 정렬된 배열을 순회하면 분기 예측 성공
// 무작위 순서면 50% 미스 → 파이프라인 stall
// → "분기 지역성"이 깨지면 분기 예측 캐시가 무력
```

### 2. CPU 캐시라인 prefetch (공간 지역성)

```c
// 캐시는 64바이트 line 단위로 가져온다
// arr[0] 접근 → arr[0..15] (int 16개) 함께 로드
// 다음 접근이 arr[1]이면 "공짜 hit"

// 행 우선 접근 — 공간 지역성 활용
for (i = 0; i < N; i++)
    for (j = 0; j < N; j++)
        sum += matrix[i][j];   // 연속 주소

// 열 우선 접근 — 공간 지역성 깨짐
for (j = 0; j < N; j++)
    for (i = 0; i < N; i++)
        sum += matrix[i][j];   // 행 크기만큼 점프
        
// 같은 코드, 10배 이상 속도 차 (perf로 확인 가능)
```

### 3. V8 Inline Cache (분기/타입 지역성)

```javascript
// 같은 함수에 같은 hidden class 객체만 들어오면 monomorphic
function getName(user) {
    return user.name;   // IC가 "오프셋 N에서 읽기"로 캐싱
}

// monomorphic: 같은 hidden class 1개만 → 빠름
getName({name: 'A', age: 1});
getName({name: 'B', age: 2});

// polymorphic: 2~4개 hidden class → 약간 느림
getName({age: 1, name: 'A'});  // 다른 순서 → 다른 hidden class

// megamorphic: 5+ hidden class → IC bust → 일반 lookup
// → "타입 분기 지역성"이 깨지면 IC가 무력화
```

### 4. HTTP request coalescing (시간 지역성)

```nginx
# nginx proxy_cache_lock — 같은 키에 대한 동시 요청 1개만 origin으로
location / {
    proxy_cache mycache;
    proxy_cache_lock on;          # singleflight
    proxy_cache_lock_timeout 5s;
    proxy_pass http://origin;
}

# 1000명이 동시에 같은 URL 요청 (시간 지역성 극단)
# → origin에는 1개만 보내고 999개는 응답을 공유
# → 시간 지역성("같은 시점에 같은 자원 요청") 활용
```

### 5. CDN의 long tail / Zipf

```
한 CDN의 24시간 자원 접근 분포:
  상위 0.1% 자원   : 전체 요청의 50%
  상위 1% 자원     : 전체 요청의 80%
  상위 10% 자원    : 전체 요청의 95%
  나머지 90%       : 전체 요청의 5% (long tail)

→ edge에 상위 1% (전체의 1%)만 캐싱해도 히트율 80% 달성
→ Zipf 분포의 강도가 캐시 효율을 결정
```

### 6. 사람의 행동 — 검색어 long tail

```
구글 검색어 분포:
  상위 1000개 검색어 = 전체 검색의 20%
  상위 100만 개      = 전체 검색의 80%
  나머지 (수억 개)   = 20%

캐시가 가능한 이유:
  검색 자동완성 — 상위 검색어 캐싱
  결과 페이지   — 인기 쿼리는 미리 계산
  광고 매칭     — 핫 키워드 위주
  
→ 사람의 행동도 균등 분포가 아니라는 사실이 시스템 설계의 전제
```

### 7. 동형성: 같은 가정의 6 얼굴

```
레이어         지역성 종류         정책                    가정 깨지면
─────────────────────────────────────────────────────────────────────
CPU 분기       분기                BTB, branch predictor   pipeline stall
CPU 데이터     공간 + 시간          line, set-assoc LRU     L1 미스 폭증
OS page       공간 + 시간          readahead, LRU           page fault 폭증
DB BP          공간 + 시간          16KB page, young/old    disk I/O 폭증
Redis          시간 + Zipf          allkeys-LRU/LFU          DB로 부하 전가
V8 IC          분기 (타입)          mono/poly/mega           megamorphic
HTTP/CDN       시간 + Zipf          LRU + TTL                origin 부하
React useMemo  시간 (deps 동일)     단일 슬롯                매 렌더 재계산

→ 다 다른 정책이지만 *같은 통계적 가정*에 의지
→ "세상이 비균등 분포"라는 한 사실이 캐시 전체를 떠받친다
```

---

## 💻 실험으로 확인하기

### 실험 1: 균등 분포 vs Zipf 분포에서 캐시 히트율

```python
import random
from collections import OrderedDict

class LRU:
    def __init__(self, cap):
        self.cap = cap
        self.d = OrderedDict()
        self.hits = 0
        self.misses = 0
    def get(self, k):
        if k in self.d:
            self.d.move_to_end(k)
            self.hits += 1
            return True
        self.misses += 1
        self.d[k] = 1
        if len(self.d) > self.cap:
            self.d.popitem(last=False)
        return False

N_ITEMS = 100_000
CACHE = 1_000   # 1% 캐시
TRIALS = 1_000_000

# 균등 분포
c1 = LRU(CACHE)
for _ in range(TRIALS):
    c1.get(random.randint(0, N_ITEMS-1))
print(f"uniform hit ratio: {c1.hits/(c1.hits+c1.misses):.3f}")
# 약 0.010 (캐시 크기 / 항목 수)

# Zipf 분포 (s=1)
c2 = LRU(CACHE)
zipf = lambda: int(random.paretovariate(1.0)) % N_ITEMS
for _ in range(TRIALS):
    c2.get(zipf())
print(f"zipf hit ratio: {c2.hits/(c2.hits+c2.misses):.3f}")
# 약 0.80 — 같은 캐시 크기로 80배 히트율
```

### 실험 2: 행 우선 vs 열 우선 — 공간 지역성

```bash
# C 코드 — 1024x1024 int 행렬 합
# row.c: 행 우선
# col.c: 열 우선 (i, j 루프 순서만 교체)

gcc -O2 row.c -o row
gcc -O2 col.c -o col

perf stat -e cache-references,cache-misses,L1-dcache-load-misses ./row
# L1-dcache-load-misses : 약 0.5%
# 실행 시간             : 12 ms

perf stat -e cache-references,cache-misses,L1-dcache-load-misses ./col
# L1-dcache-load-misses : 약 15%
# 실행 시간             : 130 ms

# → 같은 코드, j-i 순서 차이로 10배
# → 공간 지역성의 정량
```

### 실험 3: 분기 예측 — 정렬 유무

```c
#include <stdlib.h>
#include <time.h>

int main() {
    int N = 1 << 16;
    int arr[N];
    for (int i = 0; i < N; i++) arr[i] = rand() % 256;
    // qsort(arr, N, sizeof(int), cmp);  // ← 이 줄을 키고 끄고 비교
    
    long sum = 0;
    for (int trial = 0; trial < 1000; trial++)
        for (int i = 0; i < N; i++)
            if (arr[i] >= 128) sum += arr[i];   // 분기
    
    return sum & 0xff;
}
```

```bash
# 정렬 없이
time ./branch     # 5.5 sec
perf stat -e branch-misses ./branch
# branch-misses : 50% (랜덤이라 예측 불가)

# 정렬하고
time ./branch     # 1.8 sec — 3배 빠름
perf stat -e branch-misses ./branch
# branch-misses : 0.5% (정렬돼서 분기가 일정)

# → 같은 산술 작업, 데이터 순서가 분기 예측 캐시의 효과 결정
```

### 실험 4: V8 IC의 monomorphic vs megamorphic

```javascript
// ic-test.js
function getX(obj) { return obj.x; }

// monomorphic 패턴
const monoShape = { x: 1, y: 2 };
let sum = 0;
for (let i = 0; i < 1e7; i++) sum += getX(monoShape);
console.log("mono done");

// megamorphic 패턴 — 매번 다른 hidden class
let sum2 = 0;
for (let i = 0; i < 1e7; i++) {
    const obj = {};
    obj["k" + (i % 10)] = i;
    obj.x = i;
    sum2 += getX(obj);
}
console.log("mega done");
```

```bash
node --trace-ic ic-test.js 2>&1 | grep "getX" | head -20
# 첫 부분: [LoadIC ... uninitialized -> monomorphic]
# 뒷 부분: [LoadIC ... -> polymorphic ... -> megamorphic]
# 실행 시간 차이: 5~10배
```

---

## 📊 측정

### 워크로드 분포별 캐시 효과

```
분포             상위 1% 점유율  캐시 1%로 달성 히트율
──────────────────────────────────────────────────
균등 (uniform)   1%             ~1%
Zipf s=0.7       ~30%           ~30%
Zipf s=1.0       ~50%           ~60% (재방문 효과 포함)
Zipf s=1.5       ~80%           ~85%
Pareto 80/20     ~80%           ~80%
완전 시간 군집    100%           ~99%

→ 분포의 "기울기"가 캐시 효율의 상한을 정한다
→ 캐시 정책 튜닝 전에 워크로드 분포 측정이 우선
```

### 실측 — 인기 시스템의 Zipf 지수

```
시스템              s (Zipf 지수)  상위 1% 점유율
─────────────────────────────────────────────────
위키피디아 페이지뷰  ~0.8           ~30%
유튜브 영상 조회     ~0.9           ~40%
트위터 트렌드        ~1.2           ~70%
도메인별 검색어      ~1.0           ~50%
이커머스 상품        ~0.7           ~25%
넷플릭스 영화        ~0.6           ~15% (균등에 더 가까움)
JS 함수 hidden class ~1.5 이상      대부분 mono

→ 콘텐츠 추천이 강한 플랫폼일수록 Zipf 강도 ↑
→ Netflix가 CDN보다 P2P/엣지 분산을 강조하는 이유
```

### 지역성 깨짐이 만드는 자릿수 변화

```
케이스                  히트율   평균 지연 (vs full hit)
──────────────────────────────────────────────────────
CPU 행 우선 1024x1024   99.5%   1x
CPU 열 우선 1024x1024   85%     10x
정렬된 배열의 분기 예측   99.5%   1x
랜덤 배열의 분기 예측    50%     3x
monomorphic IC          100%    1x
megamorphic IC          0%      5~10x
Redis hot key 90% 집중   95%+   1x
Redis 균등 분포 1억 키   ~0%    DB 직접 (~100~1000x)

→ 같은 시스템도 지역성이 깨지면 자릿수 느려짐
```

---

## 🤔 트레이드오프

```
지역성을 활용하는 캐시:
  ✅ 분포가 비균등이면 작은 캐시로 큰 효과
  ✅ Zipf 강도가 클수록 cache cost가 작아짐
  ✅ prefetch가 공짜 효과를 만듦
  ❌ 균등/적대적 워크로드에선 무력
  ❌ 한 시점의 분포가 시간에 따라 변함 (concept drift)

지역성 별 정책의 비용:
  공간 prefetch       : 미사용 데이터까지 끌어오는 비용
  시간 LRU            : 메타데이터 + 락 비용
  분기 IC             : 1~4 hidden class 검사 비용
  request coalescing  : 동시 요청 큐잉 지연

지역성이 없을 때 해야 할 일:
  - 캐시를 키워봤자 한계 효용 작음
  - 미스 비용을 낮추는 쪽으로 우회 (병렬 prefetch, batch)
  - 또는 다른 축에서 지역성을 만들어내기 (정렬, 파티셔닝, 친화도)
  
워크로드 변환으로 지역성 만들기:
  - 행 우선 vs 열 우선 (공간)
  - sorted scan (분기)
  - sharded 처리 (locality of reference)
  - JIT inlining (코드 지역성)
```

---

## 📌 핵심 정리

```
지역성 = 비균등 분포의 다른 이름
  세상은 균등 분포가 아니다 (Zipf, Pareto, recency, cluster)
  이 비균등성이 캐시의 존재 근거

세 가지 지역성은 같은 가정의 다른 축
  시간 지역성: 시간 축의 군집성    → LRU/LFU
  공간 지역성: 주소 축의 군집성    → prefetch, line
  분기 지역성: 제어 흐름 군집성    → branch predictor, IC

같은 가정이 6레이어에서 작동
  CPU(분기/공간) → OS(공간/시간) → DB(공간/시간) → Redis(시간/Zipf)
  → HTTP/CDN(Zipf) → V8 IC(분기/타입) → React(시간/deps)

분포가 캐시 효율의 상한을 정한다
  Zipf s=1.5: 1% 캐시로 85% 히트
  균등: 1% 캐시로 1% 히트
  → 정책 튜닝 전에 분포 측정

지역성이 깨지면 자릿수가 변한다
  행→열, 정렬→랜덤, mono→mega
  같은 코드, 같은 데이터도 *접근 패턴*만 바꿔 10배

캐시 무력 워크로드
  완전 랜덤, 단 한 번씩만 접근 (스트리밍)
  → 우회: bypass 캐시 또는 다른 축에서 지역성 만들기

다음 챕터 예고
  03 → 4문제: 모든 캐시를 환원하는 격자
  04 → 무효화의 본질적 어려움
  05 → 4문제 × 6레이어 비교 프레임
```

---

## 🤔 생각해볼 문제

**Q1.** "세상이 균등 분포가 아니다"는 사실이 캐시 효율의 *근본 원인*이라면, 균등 분포에 가까운 워크로드(예: 보안 hash, UUID 룩업)에서 캐시를 효율적으로 만들려면 어떤 시스템 설계 변환이 필요한가?

**Q2.** CPU 분기 예측, V8 IC, HTTP request coalescing이 *같은* "분기 지역성" 가정에 의지한다고 말할 수 있는 이유를 정리하라. 세 시스템의 분기 지역성이 깨졌을 때 일어나는 일을 비교하라.

**Q3.** Zipf 지수 s가 작은(균등에 가까운) 서비스(예: 추천이 약하고 long tail이 강한 음악 스트리밍)에서 캐시 비용 효율이 낮아진다. 이런 워크로드에서 *제품/UX 변화*가 어떻게 *지역성을 만들어내*는지 예시를 들어 설명하라.

> 💡 **해설**
>
> **Q1.** 균등 분포 워크로드에선 어떤 캐시 정책도 산수적으로 무력하다(히트율 ≈ 캐시 크기 / 키 공간). 따라서 *분포를 바꾸거나 인덱스를 도입*하는 시스템 변환이 필요하다. (1) 해시 함수의 일부 비트로 *파티션*해 같은 키가 항상 같은 노드(또는 같은 CPU)로 가게 만들면, 글로벌 분포는 균등해도 노드별 분포에 시간 지역성이 생긴다 — 같은 키는 그 노드에서 반복 캐시 히트. consistent hashing이 이 원리. (2) UUID 룩업은 *prefix-tree(B+Tree)* 인덱스를 노드 단위로 캐싱 — 키 자체는 랜덤이지만 트리 상위 노드는 모든 쿼리가 지나가므로 공간 지역성이 인위적으로 발생. DB의 인덱스 페이지가 BP에 항상 hot한 이유. (3) bloom filter로 *부재 캐시*를 만들어 "있을 가능성 0"인 키는 캐시 미스 비용 자체를 피하기. (4) 시간 축에서 *batch*해 한 번에 여러 키를 lookup하면 SSD/네트워크의 amortized 비용 낮아짐. 결론: "지역성이 없으면 만든다"가 시스템 설계의 일반 전략이다.
>
> **Q2.** 세 시스템 모두 "지금 일어난 분기/타입/요청이 *과거와 같은 모양*이리라"는 통계적 가정에 의지한다. CPU BTB는 "이 PC의 분기는 보통 같은 방향"을 가정해 다음 PC를 예측. V8 IC는 "이 함수가 받는 객체는 보통 같은 hidden class"를 가정해 오프셋을 캐싱. HTTP request coalescing은 "같은 시점의 같은 URL 요청은 같은 응답으로 답할 수 있다"를 가정해 1개만 origin으로 보냄. 모두 "분기/타입/요청의 패턴이 군집된다"는 같은 명제의 변형. 깨졌을 때: CPU는 파이프라인 stall, IPC가 ~3에서 ~1로 떨어짐 (3배 손해). V8은 monomorphic→megamorphic 전이로 인라이닝/최적화 무효화, 함수 호출 5~10배 느려짐. HTTP coalescing은 origin 부하 폭증 (1 req/s → 1000 req/s), thundering herd가 origin을 다운시키는 패턴. *비용의 형태는 다르지만 본질은 같은 통계적 가정의 실패*다.
>
> **Q3.** Zipf가 약한 워크로드는 자연 발생한 long tail이라 캐시가 어려운데, *제품/UX 변화로 지역성을 만들어낼 수* 있다. (1) **추천 알고리즘** — 사용자에게 "오늘의 인기곡 Top 10"을 노출하면 자연 분포가 강한 Zipf로 변형됨. Spotify의 Daily Mix가 이 효과를 만들어 캐시 효율을 인위적으로 올린다. (2) **플레이리스트/큐레이션** — 인기 플레이리스트로 묶으면 같은 곡들이 *함께* 재생되어 공간 지역성 발생, prefetch가 효과적. (3) **자동 재생** — 다음 곡 예측이 정확해지면 prefetch 가능. (4) **자동완성/검색 가중치** — 검색 결과 상위에 인기곡을 올리면 사용자의 클릭 분포가 강한 Zipf. (5) **지역화** — 한국 사용자의 한국 곡 위주 캐싱(국가별 edge) — 글로벌은 균등이지만 지역별로는 Zipf. (6) **시간대 큐레이션** — "아침 운동 추천"같이 시간 축에 따라 hot set이 좁은 윈도우. 즉 *제품 UX가 데이터 접근 분포를 형성*하며, 캐시 친화적 UX 설계가 인프라 비용 절감과 직결된다. CDN 비용이 추천 시스템 ROI의 일부인 이유.

---

<div align="center">

**[⬅️ 이전: 메모리 계층](./01-memory-hierarchy.md)** | **[다음: 캐시 = 4문제 ➡️](./03-four-problems.md)**

</div>
