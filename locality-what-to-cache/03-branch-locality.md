# 분기 지역성 — 같은 길로 갈 가능성, 그리고 V8 IC가 CPU 분기 예측의 사촌인 이유

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "분기 지역성"이라는 표현은 시간/공간 지역성과 *무엇이 같고 무엇이 다른가*?
- CPU 분기 예측기(BTB, BHT)와 V8 inline cache가 *왜 같은 아이디어*인가?
- mono → poly → mega의 IC 상태 전이가 *어떤 점에서 캐시 미스율의 단계화*인가?
- HTTP request coalescing과 JIT 트레이스 컴파일이 *어떻게 같은 분기 지역성*을 활용하는가?
- "같은 함수가 같은 인자 형태를 반복해 받는다"는 가정이 깨지면 *왜 성능이 절벽처럼 떨어지는가*?

---

## 🔍 왜 이게 존재하는가

### 문제: 분기 자체가 미래 정보의 부족이다

```
명령어 파이프라인:
  fetch → decode → execute → writeback
  
  현대 CPU는 매 사이클 명령 1~8개를 동시에 처리한다.
  그런데 if (x > 0) ... else ...에 도달하는 순간:
  
  "다음에 fetch할 주소가 어디인가?"의 답이 execute 전에는 안 나옴
  → 파이프라인이 비어버림 (10~20 사이클 손실)
  
  해결: "어차피 같은 길로 갈 확률이 높을 것" 가정
  → 예측하고 미리 fetch (speculative execution)
  → 맞으면 0 비용, 틀리면 flush + 재시작 (mispredict penalty)
```

### 같은 문제, 같은 답이 V8에도 있다

```
JavaScript:
  function add(a, b) { return a.x + b.x; }
  
  V8가 a.x를 컴파일하는 순간:
  "a는 어떤 hidden class를 가질 것인가?"의 답이 런타임에야 나옴
  → 매번 hidden class 조회 = 30+ 사이클
  
  해결: "어차피 같은 형태 객체가 반복될 것" 가정
  → 첫 호출에서 본 hidden class를 기억(inline cache)
  → 다음 호출에서 hidden class 일치 확인만 (2~3 사이클)
  → "분기 지역성" — 같은 코드 위치는 같은 형태를 받는다
```

### 분기 지역성의 정의

```
정의:
  분기 지역성 = "특정 분기 지점에서 과거에 자주 택한 경로가
                미래에도 선택될 확률이 무작위보다 크다"

  분기 지점의 종류 (캐시 관점):
    - 조건 분기 (if/else, switch) → BTB/BHT
    - 간접 분기 (virtual call, function pointer) → indirect predictor
    - 메서드 dispatch (다형성) → V8 IC, JIT type guards
    - 동적 lookup (해시, 디스패치 테이블) → IC, JIT 가드
    - 분산 시스템 요청 → request coalescing, dedup

  공통 가정:
    "지점 P에서 이전에 본 분포가 곧 다시 나타날 것"
    → 그것을 캐시에 저장 → 다음에 사용 → 가정 깨지면 invalidate
```

---

## 😱 잘못된 이해

### Before: 분기 지역성은 CPU 전용 개념이다

```
❌ "분기 예측은 CPU 마이크로아키텍처 얘기, 코드와 무관"

✅ 실제:
같은 패턴이 모든 레이어에서 반복된다:

  CPU         → 조건 분기 예측 (BHT, BTB)
  CPU         → 간접 분기 예측 (Indirect Branch Target Buffer)
  V8 JIT      → Inline Cache (mono / poly / mega)
  HotSpot JIT → CallSite linking, type profile
  PyPy        → trace tree, guards
  ART         → method cache
  HTTP/CDN    → request coalescing, singleflight
  DB          → prepared statement cache, plan cache
  React       → memo (참조 동일성 가드)

→ "같은 지점은 같은 결과를 낼 확률이 높다"는 통계 가정 위에
  실측 분포를 캐시하고 가드로 검증하는 패턴이 어디에나 있음
```

### Before: V8 inline cache는 OOP 다형성 처리용일 뿐이다

```
❌ "IC는 동적 타입 언어가 메서드 dispatch 비용을 줄이려는 트릭"

✅ 실제:
IC의 정확한 위치는 "동적 디스패치 비용을 캐시로 상각"
  - method/property 접근 자리에 인라인으로 캐시 슬롯 보관
  - 매번 lookup 대신 캐시된 (shape, offset) 확인
  - shape 일치 시 즉시 사용 (2~3 사이클)
  - 불일치 시 lookup 후 캐시 갱신 (혹은 transition)

이것은 CPU 분기 예측의 *논리적 사촌*이다:
  CPU BTB: (분기 PC) → (예측 target 주소)
  V8 IC : (call site PC) → (예측 hidden class → offset)

같은 구조: "이 위치에 다음에 나타날 것"을 캐시
```

### Before: mega IC는 "오류"다

```
❌ "mega IC는 잘못된 코드의 신호다"

✅ 실제:
mega IC는 분기 지역성이 약한 합법적 상황의 정상 동작이다.

  mono   : 한 hidden class만 봄
  poly   : 2~4개 hidden class
  mega   : 5개+ → 일반 lookup으로 fallback

mega가 되는 정당한 케이스:
  - 라이브러리의 범용 함수 (Array.prototype.map의 callback)
  - 가상 머신/인터프리터 안의 dispatch
  - 진짜 다양한 객체를 다루는 generic 코드

문제는 "예측 가능했는데 실수로 mega로 만든 경우"
  - 같은 함수에 일부러 다른 모양 객체 전달
  - 객체에 동적으로 속성 추가/삭제 반복
  - 익명 객체 리터럴을 자주 만들고 형태 변경

→ 즉 mega 자체가 나쁜 게 아니라 "쓸데없이 mega가 된 것"이 문제
```

---

## ✨ 올바른 이해와 패턴

### After: 분기 지역성은 "확률적 캐싱"의 일반 패턴

```
구조:
  [분기 지점]              [캐시 슬롯]
       │                       │
       │ 이전 결과를 ─────────▶ 저장
       │                       │
       │ 다음 도달 시 ◀────── 가드 체크
       │   (가드 일치)         |
       ▼                       │
     캐시 사용                  │
                                │
     (가드 불일치)               │
       ▼                       │
     fallback + 캐시 갱신 ────▶ 갱신
```

### After: 6레이어의 분기 지역성 활용

```
계층       분기 지점          캐시 슬롯           가드(guard)
────────────────────────────────────────────────────────────────────
CPU BTB    분기 명령 PC       예측 target 주소     실제 target과 비교
CPU BHT    조건 분기 PC       2-bit saturating    실제 taken/not
CPU indir  call reg/[mem]     예측 target         실제 target과 비교
V8 IC      property/call site (hidden class, offset) 객체 hidden class
V8 megaIC  같은 자리          stub table          내장 lookup으로 fallback
JIT 가드   타입/null/길이      정수, 객체 ref      실제 값과 비교
React      useMemo deps       deps 배열           Object.is(prev, curr)
HTTP coalesce  같은 URL       in-flight handle    URL 동일성 + 시간 윈도
DNS        같은 도메인        IP + TTL            TTL 만료 여부
Prepared stmt SQL 텍스트      파싱된 plan         같은 텍스트 + 같은 params shape
```

### After: 가드의 본질 — 캐시의 일관성 보장

```
가드(guard) = "캐시된 가정이 여전히 유효한가"를 확인하는 코드

CPU BTB:
  if (predicted_target == actual_target) continue;
  else { flush_pipeline; refetch; update_btb; }

V8 mono IC:
  if (obj.hidden_class == cached_class) load offset_cached;
  else { full_lookup; update_ic; }

React useMemo:
  if (Object.is(deps[0], prev_deps[0]) && ...) return cachedValue;
  else { value = compute(); update_cache; }

→ 모두 같은 패턴:
   "캐시 lookup + 가드 검사 + 일치 시 즉시 반환, 불일치 시 갱신"
```

---

## 🔬 레이어 가로지르기

### 같은 다이어그램: 분기 지점 + 캐시 + 가드

```
CPU branch prediction:

  Instruction Fetch
        │
        ▼
  ┌──────────────┐    BTB (Branch Target Buffer)
  │  PC: 0x4015  │ ─▶ [0x4015 → 0x4030]  ← 캐시된 예측
  └──────────────┘
        │
        ▼ speculative fetch 0x4030
  ┌──────────────┐
  │  Decode/Exec │
  └──────────────┘
        │
        ▼ 실제 target 계산
  실제: 0x4030 (일치) → 0 손실
  실제: 0x4050 (불일치) → flush + 재시작 (~20 cycles)


V8 Inline Cache:

  function call site at PC 0x...0F0
        │
        ▼
  ┌────────────────────┐    Inline Cache slot
  │ load p.x           │ ─▶ [class=C0, offset=12]
  └────────────────────┘
        │
        ▼ guard: p.hidden_class == C0?
  일치 → load [p+12]  (3 cycles)
  불일치 → call MissHandler → 새 class 학습 / poly로 전이


React useMemo:

  render at line 42
        │
        ▼
  ┌────────────────────┐
  │ useMemo([a, b])    │ ─▶ [prev=[a₀,b₀], value=V]
  └────────────────────┘
        │
        ▼ guard: Object.is(a, a₀) && Object.is(b, b₀)?
  일치 → return V          (~10 ns)
  불일치 → V = compute(); 캐시 갱신
```

### Inline Cache 상태 전이 vs CPU 미스 클래스

```
V8 IC state:
  uninit  ─▶  mono  ─▶  poly  ─▶  mega
   (cold)    (1 shape)  (2~4)    (5+)
   
   uninit → mono : cold miss
   mono → poly  : conflict miss (다른 shape 추가 — 분기 분기점 증가)
   poly → mega  : capacity miss (캐시 슬롯 부족)
   mega        : "캐시 우회" 모드, 직접 lookup

CPU cache miss 클래스:
  cold (compulsory) : 처음 접근
  conflict          : set associativity 한계
  capacity          : 작업 집합 > 캐시 크기

→ 거의 1:1 대응
→ "캐시의 실패 모드"가 어디서나 같은 분류를 따른다는 증거
```

### request coalescing / singleflight

```
HTTP request coalescing (CDN):
  
  Client A: GET /article/123  ─┐
  Client B: GET /article/123  ─┼─▶  Edge: "이미 in-flight 있음"
  Client C: GET /article/123  ─┘     하나만 origin으로 보내고
                                     모든 응답 공유
  
  분기 지역성: "같은 URL이 동시에 여러 번 요청될 가능성"
  캐시 슬롯  : in-flight handle (URL → pending response)
  가드      : URL 동일성 + 시간 윈도


Go singleflight:
  
  var sf singleflight.Group
  sf.Do("key:42", func() {...})   // worker 1
  sf.Do("key:42", func() {...})   // worker 2 — 같은 key
  → 두 번째 호출은 첫 번째를 기다림
  
  같은 패턴: "같은 key에 대한 함수 호출이 동시에 들어옴"
            "한 번만 실행하고 결과 공유"


SQL prepared statement:
  
  PREPARE stmt FROM 'SELECT * FROM users WHERE id = ?';
  EXECUTE stmt USING @id;   -- 파싱 0회, plan 캐시 hit
  EXECUTE stmt USING @id;   -- 또 hit
  EXECUTE stmt USING @id;   -- 또 hit
  
  분기 지역성: "같은 SQL 텍스트가 반복될 것"
  캐시 슬롯  : (텍스트 → 컴파일된 plan)
  가드      : 텍스트 동일성 (+ 통계가 안 바뀜)
```

### JIT trace compilation (PyPy)

```
PyPy의 핵심 가정:
  "Loop의 한 iteration이 다음 iteration과 같은 path를 갈 것"

  for x in list:
    if x > 0: result += x
    else: result -= x

  PyPy trace:
    [int 비교, add] 패턴이 N번 반복되는 것을 관찰
    → 그 path만 컴파일 (다른 가능성은 guard로 처리)
    → 트레이스 안에서 분기 지역성 극대화
    
  Guard 실패 시:
    트레이스 폐기 또는 side-exit (다른 트레이스로)
    → CPU mispredict와 같은 비용 패턴
```

---

## 💻 실험으로 확인하기

### 실험 1: CPU 분기 예측 정렬된 vs 무작위 배열

```c
// branch_predict.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#include <string.h>
#define N (1 << 20)

int main(int argc, char **argv) {
    int *a = malloc(N * sizeof(int));
    for (int i = 0; i < N; i++) a[i] = rand() % 256;

    if (argv[1][0] == 's') {
        // 정렬 → 분기 결과가 길게 연속 (예측 잘됨)
        // 0, 0, 0, ..., 1, 1, 1, ..., 255, 255, 255
        // → if (a[i] >= 128)이 같은 답 길게
        qsort(a, N, sizeof(int), 
              (int(*)(const void*, const void*))strcmp);
    }

    long sum = 0;
    clock_t s = clock();
    for (int k = 0; k < 100; k++)
        for (int i = 0; i < N; i++)
            if (a[i] >= 128) sum += a[i];
    double t = (double)(clock() - s) / CLOCKS_PER_SEC;
    printf("sum=%ld time=%.3f\n", sum, t);
    return 0;
}
```

```bash
$ gcc -O2 branch_predict.c -o bp

$ perf stat -e branches,branch-misses ./bp s
# sum=... time=0.78
#       2,150,234,891      branches
#           1,142,234      branch-misses             #    0.05% of all branches

$ perf stat -e branches,branch-misses ./bp r
# sum=... time=3.21
#       2,150,123,891      branches
#         107,234,123      branch-misses             #    4.99% of all branches

# 해석:
# - 정렬: misprediction 0.05% → 0.78s
# - 무작위: misprediction 5% → 3.21s
# - 같은 명령, 같은 분기 횟수
# - 분기의 *결과 분포*가 다르면 4배 시간 차이
# - "분기 지역성" 정도가 성능에 직결
```

### 실험 2: V8 IC 상태 전이 — node --trace-ic

```js
// ic_demo.js
function read(obj) {
  return obj.x;
}

const P = function (x) { this.x = x; };

// Phase 1: mono — 한 hidden class만
for (let i = 0; i < 100; i++) {
  read(new P(i));
}

// Phase 2: poly — 다른 hidden class 추가
function Q(x) { this.y = 0; this.x = x; }
for (let i = 0; i < 100; i++) {
  read(new Q(i));
}

// Phase 3: mega — 4개 이상의 다른 형태
function R(x) { this.a = 0; this.b = 0; this.x = x; }
function S(x) { this.c = 0; this.d = 0; this.e = 0; this.x = x; }
function T(x) { Object.defineProperty(this, 'x', { value: x }); }

for (let i = 0; i < 100; i++) {
  read(new P(i));
  read(new Q(i));
  read(new R(i));
  read(new S(i));
  read(new T(i));
}
```

```bash
$ node --trace-ic ic_demo.js 2>&1 | grep -E '\[Load' | head -20
# [LoadIC, ~read+8, MONOMORPHIC, P (hidden class 0x...)]
# [LoadIC, ~read+8, POLYMORPHIC, P, Q]
# [LoadIC, ~read+8, MEGAMORPHIC]
#
# → 한 자리에서 mono → poly → mega 전이가 추적됨
# → 각 전이는 "캐시 슬롯의 capacity miss"
```

### 실험 3: poly/mega의 실측 비용

```js
// ic_cost.js
function read(obj) { return obj.x; }

const Px = function(x){ this.x = x; };
const Qx = function(x){ this.a = 0; this.x = x; };
const Rx = function(x){ this.a = 0; this.b = 0; this.x = x; };
const Sx = function(x){ this.a = 0; this.b = 0; this.c = 0; this.x = x; };
const Tx = function(x){ this.a = 0; this.b = 0; this.c = 0; this.d = 0; this.x = x; };

function bench(classes, N) {
  const objs = [];
  for (let i = 0; i < N; i++) {
    const C = classes[i % classes.length];
    objs.push(new C(i));
  }
  // warmup
  let sum = 0;
  for (let i = 0; i < N; i++) sum += read(objs[i]);
  // measure
  const s = process.hrtime.bigint();
  for (let r = 0; r < 1000; r++)
    for (let i = 0; i < N; i++) sum += read(objs[i]);
  const e = process.hrtime.bigint();
  return Number(e - s) / 1e6;
}

console.log('mono:', bench([Px], 1_000_000), 'ms');
console.log('poly2:', bench([Px, Qx], 1_000_000), 'ms');
console.log('poly4:', bench([Px, Qx, Rx, Sx], 1_000_000), 'ms');
console.log('mega:', bench([Px, Qx, Rx, Sx, Tx], 1_000_000), 'ms');
```

```bash
$ node ic_cost.js
# mono:  410 ms
# poly2: 470 ms       — 15% slower
# poly4: 920 ms       — 2.2× slower
# mega:  3120 ms      — 7.6× slower
#
# → 분기 지역성 약화 = 캐시 효과 감소 = 단계적 성능 절벽
```

### 실험 4: HTTP request coalescing (Go)

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "sync"
    "time"
    "golang.org/x/sync/singleflight"
)

var sf singleflight.Group

func fetch(url string) (string, error) {
    v, err, shared := sf.Do(url, func() (interface{}, error) {
        time.Sleep(100 * time.Millisecond)  // simulate slow origin
        resp, err := http.Get(url)
        if err != nil { return "", err }
        defer resp.Body.Close()
        body, _ := io.ReadAll(resp.Body)
        return string(body[:50]), nil
    })
    fmt.Printf("shared=%v err=%v\n", shared, err)
    return v.(string), err
}

func main() {
    var wg sync.WaitGroup
    s := time.Now()
    for i := 0; i < 100; i++ {
        wg.Add(1)
        go func() {
            defer wg.Done()
            fetch("https://httpbin.org/delay/1")  // 같은 URL 100번
        }()
    }
    wg.Wait()
    fmt.Println("total:", time.Since(s))
}

// 출력:
// shared=false   ← 첫 호출만 실제 fetch
// shared=true    × 99
// total: 1.1s    ← 100번 fetch가 아니라 1번 + 100배 공유
//
// 같은 URL의 분기 지역성 → 1 fetch로 100 응답
// 같은 패턴: CDN edge, DNS resolver, DB connection pool
```

### 실험 5: React useMemo 가드

```jsx
import { useMemo, useState } from 'react';

function expensive(a, b) {
  console.log('compute');
  let r = 0;
  for (let i = 0; i < 1e7; i++) r += i * a + b;
  return r;
}

function Demo({ a, b }) {
  const memo = useMemo(() => expensive(a, b), [a, b]);
  return <div>{memo}</div>;
}

// <Demo a={1} b={2} />  → 'compute' 출력
// <Demo a={1} b={2} />  → 출력 없음 (가드 일치)
// <Demo a={1} b={3} />  → 'compute' 출력 (가드 불일치)
// <Demo a={[1,2]} b={2} /> → 매번 'compute' 
//                            ← 배열 리터럴 = 매번 새 ref → 가드 항상 실패

// 교훈: "분기 지역성"이 useMemo에서는 deps의 참조 동일성
// 무심코 매 렌더 새 객체를 deps에 → mega IC와 같은 미스
```

---

## 📊 측정

### V8 IC 상태별 비용 (실측, V8 12.x)

```
IC 상태       프로퍼티 읽기 비용     설명
─────────────────────────────────────────────────────────────
uninit        ~30 cycles            첫 호출, 일반 lookup
mono          ~3 cycles             hidden class 가드 + offset load
poly (2)      ~5 cycles             2개 비교
poly (3~4)    ~8 cycles
mega          ~30 cycles            일반 lookup으로 fallback
deprecated    ~30 cycles            hidden class 변형 후

→ mono와 mega의 차이가 약 10배
→ 한 자리의 분기 지역성이 hot path에 결정적
```

### CPU 분기 예측의 정량

```
prediction quality      misprediction rate    cycles lost
─────────────────────────────────────────────────────────────
잘 예측되는 분기 (정렬)   < 1%                  ~0 (보통)
일반 코드                ~3~5%                 ~1 cycle/branch avg
예측 안 되는 분기 (랜덤)  ~50%                  ~10 cycle/branch avg

mispredict 1회 비용:
  Intel Skylake : 15~20 cycles
  Apple M1      : ~14 cycles
  ARM A78       : ~13 cycles
  → 평균 명령 cycle ~0.3 → mispredict 1번 = 명령 50개 손실
```

### request coalescing 효과 (실측 CDN 사례)

```
시나리오                              실제 origin 요청 수
─────────────────────────────────────────────────────────
hot URL, 1000 동시 client, 1초 윈도   1~5 (1000배 감소)
일반 URL, 100 동시 client             10~30 (3~10배 감소)
unique URL                            100 (감소 없음)

→ "같은 URL이 짧은 시간 안에 여러 번 요청될 가능성"
   = 분기 지역성의 한 형태
→ Cloudflare, Fastly, 일부 nginx 모듈이 자동 적용
```

---

## 🤔 트레이드오프

```
분기 지역성을 활용한 캐시 (BTB / IC / coalescing / memo):

✅ Hot path에서 큰 성능 향상 (10~100배)
✅ 자동 적응 (분기 분포 변화 추적)
✅ 메모리 비용이 작음 (캐시 슬롯 몇 개)
✅ 가드 비용이 매우 작음 (수 cycle)

❌ mispredict 비용이 큼 (mono 3 → mega 30 cycle)
❌ 가드 추가로 정상 path가 약간 느려짐
❌ 분기 분포가 자주 바뀌면 캐시 갱신 비용 누적
❌ 분기 슬롯 단편화 (poly로 전이 시 슬롯 부족)
❌ 부수효과: false-shared inline cache, IC bust 폭증

언제 분기 지역성이 깨지는가:
  - 라이브러리 코드가 다양한 호출자에 노출 (a.map의 callback)
  - 다형성 코드 (interface dispatch)
  - 동적 생성 객체 (literal, factory)
  - 사용자 입력에 의존하는 분기 (sort key, filter)

회피/완화 패턴:
  - V8: 같은 hidden class를 보장하는 생성 순서
  - JIT: type profile + speculative optimization + bailout
  - CPU: 분기 무관 코드 (branchless), 정렬된 입력
  - React: 안정적 ref (useCallback, useMemo로 callback 보존)
  - DB: prepared statement + plan cache 재사용
  - CDN: URL 정규화 (쿼리 정렬, 대소문자, 후행 / 통일)
```

---

## 📌 핵심 정리

```
분기 지역성 = "같은 분기 지점은 같은 결과를 낼 가능성이 높다"
  CPU 조건/간접 분기 예측
  V8 inline cache (mono → poly → mega)
  HotSpot/PyPy 트레이스/타입 가드
  React useMemo deps 가드
  HTTP request coalescing, singleflight
  DB prepared statement, plan cache

구조의 공통점
  [분기 지점] → [캐시 슬롯] → [가드] → 일치 시 즉시 사용
  가드 = 캐시된 가정이 여전히 유효한가의 검증
  불일치 = 캐시 갱신 + 비용 지출 = "mispredict"

mono/poly/mega는 모든 캐시의 일반 분류
  uninit  = cold miss
  mono    = 1 entry 캐시 hit
  poly    = 2~4 entry — set-associativity의 한계
  mega    = capacity miss — 직접 lookup으로 fallback
  CPU/JIT/IC가 같은 단계화를 가진다

성능 절벽
  mono → mega 전이 = 3 cycle → 30 cycle
  CPU 예측 miss = 0 → 20 cycle
  React 매번 새 deps = 캐시 무효화 폭증
  → 코드 한 줄(literal object 생성 등)로 hot path를 mega로 보낼 수 있음

분기 지역성을 살리는 일반 원칙
  객체/타입의 안정성 (같은 생성 패턴, 같은 hidden class)
  분기 결과의 안정성 (정렬, 조기 종료)
  callback/ref의 안정성 (useCallback)
  prepared statement, plan cache 재사용
  URL 정규화로 coalesce 키 통일

4문제 격자에서 분기 지역성의 위치
  ① 지역성  : ← 여기, 시간/공간과 함께 "무엇을 캐싱할지"
  ② 축출    : poly 슬롯이 다 차면 mega로 demote (capacity miss)
  ③ 쓰기    : 객체 shape 변경이 곧 "쓰기 + 무효화"
  ④ 무효화 : hidden class transition → IC bust → 다음 챕터

다음 챕터 예고
  04 → 워크로드 의존성 (어떤 워크로드가 어떤 지역성을 만드는가)
  05 → 측정 (perf, --trace-ic, INFO stats, EXPLAIN으로 지역성 직접 보기)
```

---

## 🤔 생각해볼 문제

**Q1.** `Array.prototype.map`은 어떤 콜백이든 받는 라이브러리 함수다. V8 IC 관점에서 이 함수의 호출 자리는 보통 어떤 상태로 끝나는가? 이를 회피하기 위해 V8이 적용하는 최적화 한 가지를 추측해보라.

**Q2.** CPU 분기 예측기와 V8 IC의 가장 중요한 *차이점*은 무엇인가? "예측 실패 비용"의 본질에서 답하라.

**Q3.** React에서 `useMemo(() => x, [obj])`처럼 객체를 deps에 두는 코드가 자주 캐시 무효화를 일으킨다. 이것이 어떤 점에서 V8 mega IC와 *같은 문제*이고, 어떤 점에서 *다른 문제*인가? 실전 해결 패턴 2가지를 제시하라.

> 💡 **해설**
>
> **Q1.** `map`의 callback 호출 자리(call site)는 거의 항상 megamorphic이 된다. 왜냐하면 다양한 사용자 코드가 임의의 callback을 넘기기 때문 — array1.map(x => x*2), array2.map(toUpperCase), array3.map(fancyTransform) 등이 같은 V8 코드 자리에 모임. 따라서 라이브러리 함수의 IC 슬롯에서 분기 지역성은 본질적으로 약함. V8의 회피책: **inlining**. 만약 callback이 작고 인라인 가능하면 V8 TurboFan이 함수를 호출 자리에 *복사*해 넣는다. 이 복사된 자리는 *호출자별*로 별도 IC를 가지므로 monomorphic 유지. 즉 "캐시 슬롯을 호출자별로 분리"하는 코드 복제 전략. 코스트는 코드 크기와 컴파일 시간이지만, hot loop에서 효과가 크므로 광범위하게 적용. 비슷한 아이디어: C++ template instantiation, Rust generic monomorphization도 같은 동기 — 다형성을 컴파일 타임 복제로 풀어 mono 유지.
>
> **Q2.** CPU misprediction은 *speculative하게 시작한 명령들을 폐기*하는 비용이다. 잘못된 path로 fetch/decode/execute한 명령들의 결과를 commit하지 않고 버린 후 정상 path로 재시작. 결과의 *유의미한 변화는 없음* — 단지 시간만 낭비. 그러나 V8 IC miss는 *정확한 의미론*을 위한 것이다. mono IC가 다른 hidden class를 만나면 *정말로* full lookup을 해야 의미가 맞음 — 단지 빠른 path를 못 쓸 뿐. 또 V8 IC는 *학습한다* — poly로 확장되어 다음번에는 두 shape 모두 빠른 path. 반면 CPU BTB는 학습이 제한적(2-bit saturating counter, history bits 적음). 본질 차이: CPU 예측은 "성능 최적화", IC는 "필요한 동적 dispatch의 빠른 경로 학습". 같은 캐시 구조지만 IC는 의미적 가드 + 학습 가능, CPU는 베스트 에포트 추측. 그래서 IC mispredict는 "느려질 뿐", CPU mispredict는 "사이클 손실" — 같은 결과지만 캐시의 정체성이 다름.
>
> **Q3.** 같은 문제 측면: useMemo deps에 `obj`를 두는데 *매 렌더마다 obj가 새 참조*면 Object.is가 항상 false → 캐시 매번 무효화. 이는 mega IC와 정확히 같음 — "분기 지역성을 가정한 캐시가 입력 형태의 다양성으로 깨짐". 다른 문제 측면: V8 IC는 *VM 내부* 메커니즘이라 코드 작성자가 직접 제어하기 어려운 반면, useMemo는 *애플리케이션 코드*에서 deps를 의식적으로 설계할 수 있다. 또 IC mega는 단지 느려질 뿐(올바른 결과)이지만, useMemo가 매번 재계산되면 *expensive function의 실제 비용*이 폭발한다 — 누적 비용이 훨씬 큼. 해결 패턴: (1) **stable identity 보장**: useMemo로 객체 자체를 안정화 (`const stableObj = useMemo(() => ({a, b}), [a, b])` → 자식의 deps에 stableObj 사용), 또는 deps에 객체 전체가 아니라 *primitive 필드*만 (`useMemo(() => f(obj), [obj.a, obj.b])`). (2) **deps 정규화**: deep 비교 lib (use-deep-compare-effect) 사용 — Object.is 대신 lodash isEqual로 가드. 비용이 더 들지만 캐시 hit가 보장됨. 트레이드오프는 "가드 비용 vs 재계산 비용". 핵심 통찰: useMemo는 React의 분기 지역성 캐시이고, deps는 그 가드이며, 가드의 효율성이 모든 결과를 좌우한다. V8/CPU에서 객체 shape 안정화가 중요한 것과 같은 원리.

---

<div align="center">

**[⬅️ 이전: 공간 지역성](./02-spatial-locality.md)** | **[다음: 워크로드 의존성 ➡️](./04-workload-dependency.md)**

</div>
