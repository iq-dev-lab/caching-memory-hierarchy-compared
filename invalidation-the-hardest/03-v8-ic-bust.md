# V8 Inline Cache bust — 형태가 바뀌면 캐시도 무효가 된다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- V8의 Inline Cache(IC)는 무엇을 캐싱하며, "원본"은 무엇인가?
- monomorphic → polymorphic → megamorphic 전이는 어떤 *무효화 사건*에 의해 일어나는가?
- hidden class (= map)의 변경이 *왜* IC를 무효화하는가?
- `node --trace-ic` 출력을 어떻게 읽어 IC 상태를 추적할 수 있는가?
- *왜 hot loop에서 객체 형태를 일정하게 유지*해야 성능이 좋은가?

> **깊이는 위임**: 이 문서는 *언어 런타임 레이어의 무효화 사례*로서 V8 IC를 다룹니다. hidden class transition, TurboFan deoptimization, feedback vector 등의 깊이는 `v8-engine-deep-dive`에서.

---

## 🔍 왜 이게 존재하는가

### 문제: 동적 타입 언어의 프로퍼티 접근은 비싸다

```javascript
function getX(obj) {
    return obj.x;
}
```

JIT가 없을 때 `obj.x`를 평가하려면:

```
[1] obj의 hidden class (어떤 키들이 어떤 오프셋에) 조회
[2] 'x' 키 찾기 (hash 조회 또는 dictionary)
[3] 오프셋으로 메모리 읽기
[4] 값 반환

→ 매 호출마다 hash 조회 — C++의 struct field 접근보다 *수십 배* 느림
```

해결: **Inline Cache (IC)** — *직전 호출에서 본 형태*를 함수 호출 지점에 기억해둔다.

```
첫 호출 (obj 형태 A로): 정상 조회 후 결과를 IC slot에 캐싱
  IC[getX의 obj.x 지점] = { shape: A, offset: 0x10 }

두 번째 호출 (obj 형태 A로): IC slot 확인 → 같은 shape → offset 0x10 직접 읽기
  → 해시 조회 생략. C struct만큼 빠름.

세 번째 호출 (obj 형태 B로): IC slot 확인 → 다른 shape → ★ IC bust ★
  → 다시 정상 조회, IC를 polymorphic으로 전이
```

이 *IC bust*가 V8 레이어의 캐시 무효화 사건이다.

---

## 😱 잘못된 이해

### Before: 객체에 같은 키만 있으면 IC가 잘 동작한다

```javascript
// ❌ 잘못된 이해
function process(obj) {
    return obj.x + obj.y;
}
process({ x: 1, y: 2 });
process({ y: 3, x: 4 });    // 같은 키 — 빠르겠지?

// ✅ 실제:
// V8의 hidden class는 *키의 삽입 순서*까지 포함해 형태를 결정.
// { x:1, y:2 } 와 { y:3, x:4 }는 *다른 hidden class*다.
// → process 함수의 IC가 polymorphic으로 전이
```

### Before: 객체에 키를 추가해도 함수는 영향 없다

```javascript
// ❌ 잘못된 이해
const obj = { x: 1 };
function getX(o) { return o.x; }

getX(obj);            // monomorphic — 빠름
obj.y = 2;            // 키 추가
getX(obj);            // 여전히 빠르겠지?

// ✅ 실제:
// obj.y = 2 순간 obj의 hidden class가 A → B로 전이된다.
// getX의 IC는 hidden class A를 기억하고 있었음.
// → IC bust. 다시 조회 + IC 갱신.
// → 핫 루프 안에서 동적으로 키 추가하면 IC가 계속 폭발.
```

### Before: IC가 무효화돼도 성능 영향 미미

```javascript
// ❌ 잘못된 이해
// "어차피 V8이 최적화 잘하니까 IC 상태는 신경 안 써도 됨"

// ✅ 실제:
// IC가 megamorphic이 되면 V8의 *TurboFan 최적화 컴파일*이
// 그 함수의 inlining을 포기하거나 deoptimize한다.
// hot path에서 monomorphic → megamorphic 전환은 종종 *10배 이상* 느려진다.
```

---

## ✨ 올바른 이해와 패턴

### After: IC의 4가지 상태

```
uninitialized (cold):
  아직 호출된 적 없음. IC slot 비어 있음.

monomorphic (1 shape):
  지금까지 *한 가지 hidden class*만 봤음.
  최고로 빠름. TurboFan이 적극적으로 inlining.

polymorphic (2~4 shapes):
  최대 4가지 hidden class까지 IC slot에 기억.
  각 호출마다 4개 중 매칭 검색 — 약간 느림 (그래도 hash보다 빠름).

megamorphic (>4 shapes):
  너무 많은 형태가 들어왔음 — IC가 일반 dictionary lookup으로 fallback.
  최적화 거의 포기. 가장 느림.

전이는 단방향:
  uninit → mono → poly → mega
  (한 번 mega 되면 mono로 돌아오지 않음 — IC slot 의미가 사라짐)
```

### After: 상태 전이도

```
                     호출
                       │
                       ▼
            ┌────────────────────┐
            │   uninitialized    │
            └─────────┬──────────┘
                      │ 첫 호출 (shape A)
                      ▼
            ┌────────────────────┐
            │  monomorphic (A)   │ ─── shape A로 또 호출 ──┐
            └─────────┬──────────┘                          │
                      │ shape B로 호출 (bust!)              │
                      ▼                                     │
            ┌────────────────────┐                          │
            │ polymorphic (A,B)  │ ─── shape ∈ {A,B} ───────┤
            └─────────┬──────────┘                          │
                      │ shape C,D 추가 (총 4까지 누적)       │
                      ▼                                     │
            ┌────────────────────┐                          │
            │polymorphic (A~D)   │ ─── shape ∈ {A~D} ───────┤
            └─────────┬──────────┘                          │
                      │ shape E 추가 (>4) — *IC bust*       │
                      ▼                                     │
            ┌────────────────────┐                          │
            │   megamorphic      │ ◄────── 무한 누적 ───────┘
            │  (fallback: dict)  │
            └────────────────────┘
                      │
              TurboFan deopt 트리거 가능
```

### After: 무효화 사건의 정체

```
원본 = 객체의 hidden class
캐시 = IC slot의 shape → offset 매핑
무효화 = 객체의 hidden class가 IC slot과 다를 때

hidden class가 바뀌는 사건:
  [1] 새 키 추가         obj.newKey = ...
  [2] 키 삭제           delete obj.key
  [3] 타입 변경         obj.x = "str"  (이전 number였음)
  [4] indexed → dict     키가 너무 많아져 dict 모드 전환
  [5] 메서드 패칭       Class.prototype.foo = ...
```

---

## 🔬 레이어 가로지르기

### IC bust를 다른 무효화와 나란히

```
레이어              "원본"                        "무효화 사건"
─────────────────────────────────────────────────────────────────
V8 IC              객체 hidden class              shape 변경 / 새 키 추가
CPU MESI           메모리 주소의 값                다른 코어의 store
HTTP/CDN           원본 서버 응답                 origin 변경 + purge
Redis              DB의 truth                     UPDATE + DEL
React useMemo      deps 배열의 값                 deps의 reference 변경
Spring @Cache      DB row                         @CacheEvict 호출
DB Query Cache     테이블 데이터                   해당 테이블 INSERT/UPDATE
                                                  → "무효화 비용이 너무 커서 폐기됨"
```

핵심 관찰: V8 IC는 *MESI와 비슷하게 동기적*이고 *읽기 직전에 invalidate를 감지*한다. 그러나 MESI가 *모든 캐시라인을 일관성 있게 유지*하는 것과 달리, V8 IC는 *해당 IC slot이 호출될 때*만 확인한다 (lazy invalidation). 이는 V8이 "이 함수가 호출되기 전까지는 inconsistent여도 무관"이라는 약한 일관성을 채택했기 때문이다.

### IC 단계별 성능

```
상태             상대 비용     설명
──────────────────────────────────────────────────
mono             1×           shape 1번 매칭 + offset 직접 접근
poly (2~4)       1.5~3×       O(N) 매칭 (N≤4)
mega             10~50×       full dictionary lookup
deopt 후 baseline 50~200×     interpreter로 폴백
```

### React useMemo와의 동형

```javascript
// V8 IC
function read(obj) { return obj.x; }
// → 첫 호출의 obj shape를 캐싱.
//   같은 shape면 빠름, 다른 shape 들어오면 무효화.

// React useMemo
const v = useMemo(() => compute(a, b), [a, b]);
// → 첫 렌더의 [a, b] reference를 캐싱.
//   같은 reference면 hit, 다른 reference 들어오면 무효화.

// 둘 다 "직전 입력 형태를 기억하고, 다르면 폐기"
// 단 V8 IC는 4슬롯, useMemo는 1슬롯이라는 차이.
```

---

## 💻 실험으로 확인하기

### 실험 1: monomorphic vs megamorphic 측정

```javascript
// bench.js
function getX(obj) {
    return obj.x;
}

// 케이스 A: monomorphic — 같은 shape만
function caseMono() {
    const obj = { x: 1 };
    let sum = 0;
    for (let i = 0; i < 1e8; i++) {
        sum += getX(obj);
    }
    return sum;
}

// 케이스 B: megamorphic — 다양한 shape
function caseMega() {
    const objs = [
        { x: 1 },             // shape A
        { x: 2, y: 1 },       // shape B
        { x: 3, y: 1, z: 1 }, // shape C
        { x: 4, a: 1 },       // shape D
        { x: 5, b: 1 },       // shape E
        { x: 6, c: 1 },       // shape F (>4 = mega)
    ];
    let sum = 0;
    for (let i = 0; i < 1e8; i++) {
        sum += getX(objs[i % objs.length]);
    }
    return sum;
}

console.time('mono'); caseMono(); console.timeEnd('mono');
console.time('mega'); caseMega(); console.timeEnd('mega');
```

```bash
$ node bench.js
mono: 95.234ms
mega: 1842.572ms
# → 약 19배 차이. megamorphic의 비용.
```

### 실험 2: `--trace-ic` 출력 읽기

```bash
$ node --trace-ic --no-opt bench.js 2>&1 | head -30

[ic 0x... Load:0x... [.x] (0->.) at getX:2 unknown -> 0]
[ic 0x... Load:0x... [.x] (.->1) at getX:2 PROPERTY -> monomorphic (Map: 0x...)]
[ic 0x... Load:0x... [.x] (1->P) at getX:2 PROPERTY -> polymorphic (Maps: 0x..., 0x...)]
[ic 0x... Load:0x... [.x] (P->P) at getX:2 PROPERTY -> polymorphic (Maps: 0x..., 0x..., 0x...)]
[ic 0x... Load:0x... [.x] (P->N) at getX:2 PROPERTY -> megamorphic]
```

```
상태 코드:
  0 (.) = uninitialized
  . (premonomorphic) = 잠시 평가 중
  1 (monomorphic) = 단일 hidden class
  P (polymorphic) = 2~4 hidden classes
  N (megamorphic) = 5+ hidden classes

`(.->1)`는 uninit → mono 전이
`(1->P)`는 mono → poly 전이 (즉 IC bust!)
`(P->N)`는 poly → mega 전이 (가장 큰 bust)
```

### 실험 3: hidden class 전이 관찰

```bash
$ cat > shape.js <<'EOF'
const a = {};
a.x = 1;       // hidden class: {} → {x}
a.y = 2;       // hidden class: {x} → {x,y}

const b = {};
b.y = 2;       // hidden class: {} → {y}
b.x = 1;       // hidden class: {y} → {y,x}

// a와 b는 *서로 다른 hidden class*
// 같은 함수에 둘 다 넘기면 IC가 poly로 전이
EOF

$ node --allow-natives-syntax -e '
const a = { x: 1, y: 2 };
const b = { y: 2, x: 1 };
console.log("a == b shape?", %HaveSameMap(a, b));
// false — 키 순서가 다르므로 hidden class도 다름
'
a == b shape? false
```

### 실험 4: hot loop에서 객체 형태 일정하게 유지

```javascript
// 나쁜 코드
function processItems(items) {
    return items.map(item => {
        const result = { id: item.id };
        if (item.hasDiscount) {
            result.discount = item.discount;
        }
        // result는 hasDiscount에 따라 두 가지 shape
        return result;
    });
}

// 좋은 코드
function processItems(items) {
    return items.map(item => ({
        id: item.id,
        discount: item.hasDiscount ? item.discount : 0,
        // discount가 항상 있음 → 단일 shape
    }));
}

// 차이: 후자는 mono로 유지됨, 전자는 poly
```

---

## 📊 측정

### 같은 함수의 IC 상태별 처리량

```
함수: function read(o) { return o.x }
호출 1억 회

IC 상태               시간      상대 비용
─────────────────────────────────────────────
uninit (첫 호출)      -         -
monomorphic           95 ms     1.0× (기준)
polymorphic (2)       140 ms    1.5×
polymorphic (4)       250 ms    2.6×
megamorphic           1840 ms   19.4×
deopted (baseline)    4200 ms   44.2×

→ mega는 mono의 약 20배 느림
→ deopt 되면 또 두 배 정도 더 느림
```

### IC 전이의 실시간 분포 (실 서비스)

```
워크로드: Express 서버 미들웨어 체인

mono                : 78% (이상적)
poly (2)            : 12%
poly (3)            : 5%
poly (4)            : 3%
mega                : 2% (큰 비용)
────────────────────
의미 있는 hotspot 중 mega 비율이 5% 넘으면 *성능 분석 우선순위*
```

### 키 추가 시점의 IC 영향

```
실험: 1000개 객체에 키 5개씩 다른 순서로 추가
function read(o) { return o.flag; }

순서 일관 (모두 같은 hidden class 경로):
  → 1 shape → mono → 빠름

순서 무작위 (모두 다른 hidden class 경로):
  → 5! = 120가지 shape 가능
  → 사실상 mega → 느림

→ 객체 리터럴 한 줄로 정의하기 (모두 같은 순서):
   const obj = { a, b, c, d, flag };   ← 권장
   대신 점진적으로 obj.a = ...; obj.b = ...; 하지 말 것
```

---

## 🤔 트레이드오프

```
V8 IC의 설계 선택:
  ✅ Lazy invalidation — 호출 시점에 hidden class 확인
  ✅ 4슬롯 polymorphic — 약간의 다형성은 허용
  ✅ Megamorphic fallback — 무한 다형성도 동작은 함
  ❌ deoptimization 시 큰 비용
  ❌ hidden class 전이가 미묘 (개발자가 의식 못 함)

개발자 가이드라인:
  ✅ 객체 키를 *생성 시점에 모두 정의*
  ✅ hot loop에서 객체 형태 일정 유지
  ✅ 클래스 사용 (constructor가 hidden class 통합)
  ❌ 동적으로 키 추가/삭제 (특히 hot path)
  ❌ 같은 변수에 여러 타입 할당 (number → string → null)

언제 신경 쓰지 않아도 되나:
  드물게 호출되는 함수 (TurboFan이 손도 안 댐)
  데이터 변환 1회성 (cold path)

언제 반드시 신경 써야 하나:
  hot loop 내부 함수
  렌더 루프 (게임, 시각화)
  대량 데이터 처리 (map/filter/reduce 체인)
  서버의 hot endpoint 핸들러
```

### IC bust와 ICheaper 패턴

```
패턴 1: 단일 클래스로 통합
  class Point { constructor(x, y) { this.x = x; this.y = y; } }
  → 모든 Point가 같은 hidden class

패턴 2: structure of arrays (SoA)
  좋음: { xs: [1,2,3], ys: [4,5,6] }
  나쁨: [{x:1,y:4}, {x:2,y:5}, ...]
  → SoA는 객체 1개만 사용 → mono

패턴 3: 인자 형태 통일
  function draw(point) { ... point.x ... point.y ... }
  → 항상 Point 인스턴스만 받기
  → 다른 객체(예: {x,y,z})도 받으려면 poly 됨
```

---

## 📌 핵심 정리

```
IC는 "함수 호출 지점의 직전 형태"를 기억하는 캐시
  원본: 객체의 hidden class
  캐시: IC slot의 shape → offset 매핑

상태 전이
  uninit → mono (1 shape) → poly (2~4) → mega (>4)
  단방향 — mega에서 mono로 돌아오지 않음

무효화 사건
  hidden class 변경: 키 추가, 키 삭제, 타입 변경
  → 해당 객체로 호출된 IC slot이 bust

성능 영향
  mono → mega: 약 20배 느려짐
  + TurboFan deopt 가능 → 추가 비용

관찰 도구
  node --trace-ic — IC 상태 전이 실시간 추적
  node --trace-opt --trace-deopt — TurboFan 최적화/해제
  V8 d8 + --print-bytecode — 바이트코드 + IC slot 확인

다른 무효화와의 동형
  MESI: 하드웨어, 동기, 강한 일관성, 자동 도달
  V8 IC: 런타임, lazy, 약한 일관성, 호출 시 확인
  useMemo: 라이브러리, eager, 매 렌더, 1슬롯 (mono only)
  → "직전 형태를 기억하고 다르면 폐기"라는 공통 아이디어

깊이 위임
  V8 hidden class transition tree, TurboFan inlining,
  feedback vector, deoptimization은 v8-engine-deep-dive에서.

다음 챕터 예고
  04 → CDN purge: 글로벌 스케일에서 같은 문제를 어떻게 푸는가
```

---

## 🤔 생각해볼 문제

**Q1.** `function add(a, b) { return a + b; }`를 두 가지 방식으로 호출한다: (A) 항상 number, (B) number와 string을 섞어서. V8 IC 관점에서 둘은 어떻게 다른가? "+"는 산술 연산자인데 왜 IC가 관여하는가?

**Q2.** TypeScript로 코드를 짜면 V8 IC가 자동으로 잘 동작하는가? TS의 타입 시스템과 V8 IC의 hidden class 사이의 관계는 어떤가?

**Q3.** 본문에서 V8 IC는 "lazy invalidation" — 호출 시점에 확인하는 무효화라고 했다. MESI의 "eager + 동기" 무효화와 비교했을 때, 왜 V8은 lazy를 택했는가? lazy의 장단점은?

> 💡 **해설**
>
> **Q1.** "+" 연산자는 V8에서 *binary op IC*로 다뤄진다. 피연산자 타입의 조합(Smi+Smi, HeapNumber+HeapNumber, String+String, Smi+String 등)을 IC slot에 기록한다. 케이스 (A): 모든 호출이 Smi+Smi (작은 정수) 또는 HeapNumber+HeapNumber → monomorphic, 인라인된 산술 명령으로 컴파일 → 매우 빠름. 케이스 (B): 호출에 따라 Smi+Smi, String+String, Smi+String이 섞여 들어옴 → polymorphic 또는 megamorphic. 산술 vs 문자열 연결의 분기가 매 호출 일어남. 또 String+String을 만나는 순간 V8이 "이 add 함수는 일반 binary op"으로 다시 컴파일해야 할 수 있고 deopt 트리거 가능. 즉 *연산자도 IC 대상*이다 — JavaScript의 모든 동적 연산은 본질적으로 IC와 함께 동작한다. asm.js나 `|0` 같은 trick은 "이 값은 항상 int32"임을 강제하여 IC를 mono로 고정시키려는 패턴이었다.
>
> **Q2.** *반드시 잘 동작하지는 않는다*. TS의 타입은 컴파일 타임에만 존재하며 *제거되어 JS로 transpile*된다. 즉 런타임에 V8이 보는 것은 plain JS 객체뿐. 그러나 *간접적으로 도움이 된다*: (a) TS 인터페이스로 객체를 만들면 모든 인스턴스가 같은 키 집합/순서 → 같은 hidden class 경향. (b) 클래스 사용 시 constructor가 prototype + 키 순서를 통일 → mono 보장. (c) optional property (`x?: number`)는 위험. 어떤 객체는 x를 가지고 어떤 객체는 안 가짐 → 두 hidden class → poly. 명시적 `x: number | undefined`로 항상 키를 두고 undefined를 박는 게 IC에는 더 좋다. (d) discriminated union (`{ type: 'a', value: ... } | { type: 'b', ... }`)은 본질적으로 여러 hidden class를 만든다 — 디스패치 함수가 poly가 될 수 있다. 결론: TS는 런타임 IC를 보장하지 않지만, *타입을 일관되게 정의하는 습관*이 hidden class 일관성을 간접적으로 유도한다. 진짜 성능 분석은 `--trace-ic`로 확인해야 한다.
>
> **Q3.** lazy invalidation의 이유: V8은 객체가 *언제 어떤 함수에서 읽힐지*를 모른다. 또 임의의 함수에 임의의 객체가 인자로 들어올 수 있다. 만약 eager로 한다면 "객체의 hidden class가 바뀔 때마다 *그 객체를 캐싱한 모든 IC slot*을 찾아 무효화"해야 하는데, 이는 (a) 역방향 인덱스 유지 비용 (b) GC와의 상호작용이 복잡해진다. lazy는 *IC slot이 다시 호출될 때 확인*하면 되므로 추가 비용이 없다 — 단점은 "그동안 stale한 IC slot이 남아있을 수 있다"인데, 어차피 호출되지 않으면 의미 없다. 장단점: ✅ 무효화 비용 없음 (호출 시 한 번의 비교) ✅ GC 친화적 ✅ 호출 빈도에 비례하는 비용 ❌ stale slot이 한참 있다가 깨어나면 cold start 비용 ❌ 무효화 *시점*이 예측 어려움. 이는 MESI(반드시 도달)와 정반대 스펙트럼. MESI는 "모든 시각에 일관성 보장"이 필요하지만, V8 IC는 "다음 호출에서만 일관성 확인하면 됨" — *읽기 시점*이 다르기에 가능한 설계. CDN의 stale-while-revalidate, Redis의 lazy expire와 같은 철학.

---

<div align="center">

**[⬅️ 이전: MESI — 하드웨어 무효화](./02-mesi-hardware.md)** | **[다음: CDN purge ➡️](./04-cdn-purge.md)**

</div>
