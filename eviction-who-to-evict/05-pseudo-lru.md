# CPU 캐시 의사-LRU — 트랜지스터 예산이 알고리즘을 결정한다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- CPU L1 캐시는 왜 *정확 LRU*를 쓸 수 없는가? "1 cycle 안에 끝나야 한다"가 정확히 무엇을 의미하는가?
- 8-way set-associative 캐시에서 진짜 LRU를 구현하려면 트랜지스터가 몇 개나 필요한가?
- Tree-PLRU(Pseudo-LRU)의 7비트가 어떻게 8개 way의 순서를 *근사*하는가?
- Intel과 AMD가 채택한 PLRU 변형이 미세하게 다른 이유는?
- CPU 캐시의 BIP, DIP, SRRIP은 무엇이고 왜 PLRU 너머로 진화했는가?

---

## 🔍 왜 이게 존재하는가

### 문제: 1 cycle 안의 결정

```
CPU L1 캐시의 시간 예산:
  L1 hit latency: 4 cycles (~1 ns)
  매 메모리 접근마다:
    [1] 가상 주소 → 물리 주소 변환 (TLB)
    [2] 캐시 set 인덱스 추출
    [3] way 검사 (8-way이면 8개 태그 동시 비교)
    [4] hit이면 데이터 반환
    [5] miss이면 way 하나 선택해서 채워넣기

  → 모든 단계가 *순차*가 아닌 *병렬*로 일어남
  → "way 선택"이 다음 cycle을 지연시키면 안 됨
  → 정확 LRU의 *순서 정보 갱신*은 cycle 예산에 안 맞음

물리적 제약:
  L1 캐시: 32 KB, 64 sets, 8-way
  매 hit마다 8개 way의 순서를 갱신?
  → 트랜지스터 개수 × 발열 × 전력 ↑
  → 불가능
```

### 정확 LRU의 하드웨어 비용

```
N-way 정확 LRU에 필요한 비트:
  N개 way의 순서 = N! 가지
  log2(N!) 비트 필요
    2-way:  1 bit
    4-way:  log2(24)  = 5 bits
    8-way:  log2(40320) = 16 bits
   16-way:  log2(20조)  = 44 bits

  세트당 16비트 × 64 세트 = 1KB (8-way)
  + 매 hit마다 *전체 16비트* 업데이트 회로

  이 회로의 transistor:
  - 16비트 카운터/시프터
  - 비교 회로 (가장 오래된 way 찾기)
  - 갱신 회로

→ 16-way 캐시에선 *불가능*에 가깝게 비싸짐
→ "근사가 충분히 좋다면" PLRU 선택
```

---

## 😱 잘못된 이해

### Before: CPU도 LRU 쓰니까 메모리도 LRU와 동등하다

```c
// ❌ 잘못된 이해
// "CPU L1 = LRU, OS = LRU, Redis = LRU
//  → 어디서나 LRU = 동일"

// ✅ 실제:
// CPU L1은 "Tree-PLRU"이며 *진짜 LRU 아님*
// 8-way 캐시에서 7비트 트리로 *근사 LRU* 구현
// 정확도: 약 75~85% (정확 LRU 대비)
// 미스율: 정확 LRU 대비 ~5% 증가
// 그 5% 손실 vs 트랜지스터 절약 = 트랜지스터 절약 압승
```

### Before: 트랜지스터는 충분히 많다, 정확 LRU 쓰면 되지 않나

```
// ❌ 잘못된 이해
// "요즘 CPU 트랜지스터가 10억 개인데 LRU 16비트가 뭐가 비싸"

// ✅ 실제:
// L1 캐시 트랜지스터 비용은 *밀도*가 핵심
// 캐시는 가능한 한 큰 게 좋음 (히트율)
// 같은 면적에 메타데이터 비트 ↑ = 데이터 비트 ↓
// 1KB의 LRU 비트 vs 1KB 추가 데이터 = 데이터 승
// 즉 *전체 트랜지스터*가 아니라 *L1 다이 면적*이 예산
// L1 면적 = ~수 mm² → 1비트도 아낌
```

### Before: Tree-PLRU는 모두 같다

```
// ❌ 잘못된 이해
// "PLRU = PLRU, 모든 CPU가 같은 알고리즘"

// ✅ 실제:
// 변형이 매우 다양:
//   Tree-PLRU (binary tree): Intel L1 일반적
//   Bit-PLRU (MRU bits):     ARM Cortex-A
//   PLRU-mPLRU (modified):   AMD Zen
//   RRIP / SRRIP / DRRIP:    L3 (Intel SKL+)
//   BIP / DIP:               L2 (스캔 트래픽 대응)
// 각자 *어떤 트래픽에 대해 더 정확한가*가 다름
```

---

## ✨ 올바른 이해와 패턴

### Tree-PLRU의 정확한 동작

```
8-way 캐시의 Tree-PLRU 비트 (set당 7비트):

           [bit 0]
          /       \
      [bit 1]   [bit 2]
      /    \    /    \
   [bit 3] [bit 4] [bit 5] [bit 6]
    / \    / \    / \    / \
  W0 W1 W2 W3 W4 W5 W6 W7

비트 의미:
  bit 값 0 = "왼쪽 way가 최근에 사용됨"
  bit 값 1 = "오른쪽 way가 최근에 사용됨"

축출할 way 찾기:
  루트 bit 0 = 0 (왼쪽 최근) → 축출은 *오른쪽*
  내려가서 bit 2 = 1 (오른쪽 최근) → 축출은 *왼쪽*
  bit 5 = 0 (왼쪽 최근) → 축출은 *오른쪽*
  → W5 축출

Hit 시 비트 갱신:
  W3을 hit 했다면:
    경로를 따라 비트 갱신
    bit 0 → 0 (왼쪽 분기를 갔으니)
    bit 1 → 1 (오른쪽 분기를 갔으니)
    bit 4 → 1 (오른쪽 way 안 분기를 갔으니)
    → 단 3 비트 갱신, 1 cycle 안에 끝남
```

### ASCII 트리 — 정확한 동작 시퀀스

```
초기 상태 (모두 0):
              0
            /   \
           0     0
          / \   / \
         0   0 0   0
        /\  /\ /\  /\
       W0 W1 W2 W3 W4 W5 W6 W7

W2 hit:
  W2까지 경로: 루트 (왼쪽) → bit1 (오른쪽) → bit4 (왼쪽)
  갱신: root=0 (왼쪽 갔으니), bit1=1, bit4=0
              0
            /   \
           1     0
          / \   / \
         0   0 0   0
        /\  /\ /\  /\
       W0 W1 W2 W3 W4 W5 W6 W7

다음 축출 — way 찾기:
  root=0 → 오른쪽 (왼쪽이 최근)
  bit2=0 → 오른쪽 (왼쪽이 최근)
  bit6=0 → 오른쪽 (왼쪽이 최근)
  → W7 축출
```

### 정확 LRU vs Tree-PLRU 차이의 정확한 예

```
시퀀스: W0, W1, W2, W3, W4, W5, W6, W7 (모두 한 번씩 hit)
        그 후 W0 다시 hit

정확 LRU의 인식: 가장 오래된 way = W1 (W0는 가장 최근)
Tree-PLRU의 인식:
  처음 W0~W7 다 hit하면 트리는 W0 hit 후의 상태
  W0 다시 hit하면 트리는 가장 오래된 way로 W4 인식
  → W4 축출 (정확 LRU는 W1)

→ 둘이 다른 결정을 내림
→ 그러나 워크로드 통계상 둘 다 "오래된 것"을 빼니까
   미스율은 비슷 (~5% 차이)
```

---

## 🔬 레이어 가로지르기 — 하드웨어 vs 소프트웨어 캐시

### CPU 캐시 정책 진화

```
시기      알고리즘           쓰임          이유
─────────────────────────────────────────────────
1980s    Random / FIFO     초기 L1        가장 싸게 시작
1990s    Tree-PLRU         L1, L2         정확 LRU 근사
2000s    Bit-PLRU          ARM, MIPS L1   다른 트리 구조
2008+    BIP / DIP         L2 (Intel)     스캔 대응
2010+    RRIP / SRRIP      L3 (Intel)     스캔 + 워크셋
2015+    Hawkeye           L3 (예측 기반) Belady 학습
2020+    Mockingjay        L3              머신러닝 활용 (학술)
```

### 하드웨어 vs 소프트웨어 캐시 — 정책 비교

```
                  CPU L1         OS Page Cache    Redis
─────────────────────────────────────────────────────
정책             Tree-PLRU      2-list Clock     샘플링 LRU
결정 시간 예산   1 cycle         ~수십 ns         ~수백 ns
구현             고정 회로       커널 코드        Lua/C 코드
변경 가능?      ❌              파라미터만       정책 선택 가능
메타데이터       7비트/set       페이지 플래그    24비트/key
미스 영향        ~수십 cycles    ~수십만 cycles   ~수백만 cycles
워크로드 적응    안 함           수동 튜닝       수동 튜닝

→ 하드웨어 = 모든 자원이 *한정*되어 있고 *변경 불가*
→ 소프트웨어 = 자원 여유 있어 정확한 알고리즘 채택 가능
```

### 6레이어의 *정확도-비용* 위치

```
정확도 ↑
   │
   │  ARC, W-TinyLFU
   │     ↑ 소프트웨어 (Caffeine, ZFS)
   │
   │  정확 LRU
   │     ↑ memcached, Java LinkedHashMap
   │
   │  샘플링 LRU
   │     ↑ Redis
   │
   │  2-list Clock
   │     ↑ Linux Page Cache
   │
   │  Tree-PLRU
   │     ↑ CPU L1
   │
   │  BIP/DIP
   │     ↑ CPU L2
   │
   │  SRRIP
   │     ↑ CPU L3
   │
   │  Random
   │     ↑ 일부 임베디드
   │
   └────────────────────────────────────→ 비용 절약 ↑
```

---

## 💻 실험으로 확인하기

### 실험 1: Tree-PLRU 시뮬레이션 (Python)

```python
# tree_plru.py
class TreePLRU:
    def __init__(self, ways=8):
        self.ways = ways
        self.bits = [0] * (ways - 1)   # 8-way이면 7비트
        self.data = [None] * ways

    def hit(self, way):
        # 경로를 따라 비트를 *반대 방향*으로 설정
        idx = 0
        depth = self.ways.bit_length() - 1   # 8-way이면 3
        for d in range(depth):
            offset = way >> (depth - d - 1)
            if offset & 1 == 0:
                # 왼쪽 분기 → bit를 1 (오른쪽이 LRU)
                self.bits[idx] = 1
                idx = 2 * idx + 1
            else:
                self.bits[idx] = 0
                idx = 2 * idx + 2

    def find_victim(self):
        idx = 0
        depth = self.ways.bit_length() - 1
        way = 0
        for d in range(depth):
            if self.bits[idx] == 0:
                # 왼쪽이 최근 → 오른쪽으로
                way = (way << 1) | 1
                idx = 2 * idx + 2
            else:
                way = way << 1
                idx = 2 * idx + 1
        return way

# 사용 예
plru = TreePLRU(8)
for w in [0, 1, 2, 3, 4, 5, 6, 7]:
    plru.hit(w)
print("비트:", plru.bits)
plru.hit(0)
print("W0 다시 hit 후 빅텀:", plru.find_victim())
# → 정확 LRU와 다른 답이 나올 수 있음
```

### 실험 2: 정확 LRU vs Tree-PLRU 미스율 비교

```python
import random
import collections

def lru_simulate(trace, n_ways):
    cache = collections.OrderedDict()
    misses = 0
    for k in trace:
        if k in cache:
            cache.move_to_end(k)
        else:
            misses += 1
            cache[k] = 1
            if len(cache) > n_ways:
                cache.popitem(last=False)
    return misses

def plru_simulate(trace, n_ways=8):
    plru = TreePLRU(n_ways)
    way_to_key = {}    # way → key
    key_to_way = {}    # key → way
    misses = 0
    for k in trace:
        if k in key_to_way:
            plru.hit(key_to_way[k])
        else:
            misses += 1
            if len(key_to_way) >= n_ways:
                victim_way = plru.find_victim()
                victim_key = way_to_key[victim_way]
                del key_to_way[victim_key]
                del way_to_key[victim_way]
            for w in range(n_ways):
                if w not in way_to_key:
                    way_to_key[w] = k
                    key_to_way[k] = w
                    plru.hit(w)
                    break
    return misses

# 워크로드: Zipf
random.seed(42)
trace = [random.choices(range(100), 
                       weights=[1/(k+1) for k in range(100)])[0] 
         for _ in range(100_000)]

print("LRU misses:  ", lru_simulate(trace, 8))
print("PLRU misses: ", plru_simulate(trace, 8))
# 예상: LRU 12500, PLRU 13200 (~5% 차이)
```

### 실험 3: perf로 실제 CPU 캐시 미스 측정

```bash
# 작은 워킹셋 (L1 fit)
cat > l1_fit.c <<'EOF'
#include <stdio.h>
int main() {
    int a[1024];   // 4KB
    long sum = 0;
    for (int rep = 0; rep < 1000000; rep++)
        for (int i = 0; i < 1024; i++)
            sum += a[i];
    return sum;
}
EOF
gcc -O2 l1_fit.c -o l1_fit

perf stat -e L1-dcache-loads,L1-dcache-load-misses \
                ./l1_fit
# 결과 예:
#  L1-dcache-loads:        1,025,000,000
#  L1-dcache-load-misses:      2,560,000 (~0.25%)
# → 거의 모든 access가 hit

# 큰 워킹셋 (L1 overflow, but L2 fit)
cat > l2_fit.c <<'EOF'
#include <stdio.h>
int main() {
    int a[65536];   // 256KB
    long sum = 0;
    for (int rep = 0; rep < 10000; rep++)
        for (int i = 0; i < 65536; i++)
            sum += a[i];
    return sum;
}
EOF
gcc -O2 l2_fit.c -o l2_fit
perf stat -e L1-dcache-loads,L1-dcache-load-misses ./l2_fit
# 결과: L1 미스율 ~25% — Tree-PLRU의 한계 가시화

# 정확 LRU였다면 미스율 ~24% (수치 거의 동일, 약 1%p 차이)
```

### 실험 4: way 의존성 — set conflict 관찰

```c
// conflict.c — set conflict 유도
#include <stdio.h>

#define CACHE_LINE_SIZE 64
#define L1_WAYS 8

int main() {
    // L1 cache: 32KB, 64 sets, 8-way
    // 같은 set으로 매핑되는 주소들 = 4KB 간격
    static int data[100 * 1024];   // 큰 배열
    long sum = 0;
    for (int rep = 0; rep < 1000000; rep++) {
        // 9개의 같은 set 주소 접근 → 8-way 가득 → 매번 축출
        for (int j = 0; j < 9; j++)
            sum += data[j * 1024];   // 4KB 간격 (16 sets % 64 = 0)
    }
    return sum;
}
// perf로 측정:
//   L1 misses 매우 높음 (~88%)
//   8-way에서 9개 키 → 1개는 항상 miss
//   Tree-PLRU가 결정한 victim이 *다음에 접근*되는 경우 많음
```

---

## 📊 측정

### Tree-PLRU vs 정확 LRU — 실측

```
시뮬레이션 (SPEC CPU 2017, L1 32KB):

벤치마크          PLRU 미스율   LRU 미스율   차이
─────────────────────────────────────────────
mcf              4.2%         4.0%         +0.2%p
gcc              2.8%         2.6%         +0.2%p
xalancbmk        12.5%        11.8%        +0.7%p
xz               3.1%         3.0%         +0.1%p
deepsjeng        1.5%         1.4%         +0.1%p

평균:            ~5% 상대 미스율 증가
                 절대적으로는 0.1~0.7%p

비용:
  정확 LRU: 16 비트/세트 + 16비트 갱신 회로
  PLRU:     7 비트/세트 + 3비트 갱신
  → 트랜지스터 ~50% 절감
  → 1 cycle 안에 끝남
```

### L3에서의 BIP/SRRIP 효과

```
SPEC 2006, L3 8MB:

워크로드        LRU       BIP      DIP      SRRIP
────────────────────────────────────────────
mcf            21.4%     19.8%    19.2%    18.5%
xalan          18.7%     17.5%    17.1%    16.8%
GemsFDTD       14.2%     12.0%    11.5%    10.8%
omnetpp        16.9%     16.5%    16.0%    15.3%

→ SRRIP이 LRU보다 ~3%p 우위 (큰 워킹셋 워크로드)
→ Intel Sandy Bridge+에서 L3 정책으로 채택

핵심:
  L3는 *마지막 보루*, 미스 시 DRAM (~200 cycles)
  미스율 1%p 차이가 큰 성능 차이
  → 더 정교한 알고리즘 적용 가치 있음
```

### 면적/전력 비교 (Intel 견적)

```
8-way L1 세트당:
  정확 LRU:     16 비트 + ~200 트랜지스터 (갱신 회로)
  PLRU:        7 비트 + ~80 트랜지스터
  → 트랜지스터 ~60% 절감

전체 캐시 (64 sets × 8-way × 64B):
  정확 LRU:     +1 KB SRAM (16비트 × 64) + 갱신 회로 면적
  PLRU:        +0.5 KB SRAM + 작은 회로
  → ~0.5 KB의 다이 면적 절약 → 같은 면적에 *데이터 더*

전력:
  정확 LRU 갱신:   매 hit마다 16비트 갱신 → 전력 ↑
  PLRU:           3비트 갱신 → 전력 ~5x 적음
```

---

## 🤔 트레이드오프

### 하드웨어 캐시 정책 결정 요인

```
[1] 면적
    캐시 자체에 트랜지스터 → 데이터 비트 vs 메타데이터 비트
    1 KB SRAM ≒ ~6000 트랜지스터
    같은 면적에 8개 더 많은 캐시라인 가능

[2] 결정 시간
    L1: 1 cycle (~0.3 ns)
    L2: 12 cycles
    L3: 40 cycles
    → L1에서 정확 LRU 회로 동작 시간 불가
    → L3는 SRRIP 같은 더 정교한 정책 가능

[3] 전력
    매 hit마다 비트 갱신 = 매 cycle 전력
    스마트폰 / 데이터센터에서 무시 못 함

[4] 검증 가능성
    하드웨어는 *바꿀 수 없음*
    단순한 알고리즘이 *검증과 디버깅 쉬움*
    버그가 silicon에 박히면 큰일
```

### 정확도 손실 vs 면적/전력 절감

```
Tree-PLRU 선택의 정량적 정당화:

  정확도 손실:    ~5% relative miss rate increase
                  실제 미스율 ~1%p 증가 (워크로드 평균)
  면적 절감:      ~50% 메타데이터 영역
  전력 절감:      ~5배 갱신 전력 절감
  시간 절감:      1 cycle 안에 결정 가능

  결과:
    같은 면적에 데이터 +0.5 KB → 미스율 ~0.3%p 감소
    → PLRU의 정확도 손실보다 면적 이득이 큼

→ "정확도 vs 자원"의 트레이드오프에서 PLRU 승
```

### L3의 다른 답 — 왜 PLRU에서 진화했나

```
L1 (Tree-PLRU 충분한 이유):
  워킹셋이 크면 어차피 L2/L3로 가니까
  L1의 정확성은 *작은 워킹셋*에 충분

L3 (PLRU 부족한 이유):
  마지막 보루 — 미스 시 DRAM 200 cycles
  큰 워킹셋 트래픽이 L3에 도착
  scan-heavy workload (mcf, GemsFDTD 등)
  → "스캔 한 번에 hot 페이지 다 밀어내는" LRU 문제 발생
  → BIP/DIP/SRRIP 같은 *스캔 내성* 알고리즘 필요

→ "캐시 계층마다 적합한 알고리즘이 다름"의 가장 극적 예
```

---

## 📌 핵심 정리

```
하드웨어 캐시 = "트랜지스터 예산 안의 최선"
  L1: 1 cycle 안에 결정 → Tree-PLRU
  L2: 약간 더 여유 → BIP / DIP
  L3: 마지막 보루 → SRRIP / RRIP

Tree-PLRU의 정확한 구조
  N-way에 (N-1) 비트
  8-way = 7 비트
  비트 = "왼쪽 vs 오른쪽 어느 쪽이 최근?"
  hit 시: 경로의 비트만 갱신 (3 비트)
  축출 시: 루트부터 비트 따라 내려가서 way 결정

정확 LRU vs PLRU 차이
  정확도: ~5% relative 차이 (절대 ~1%p)
  비트: 16 → 7 (8-way)
  갱신 회로: 200 → 80 트랜지스터
  → 거의 같은 미스율 + 압도적 비용 절감

CPU 캐시 정책 진화
  Tree-PLRU (L1, 1990s~)
  Bit-PLRU (ARM)
  BIP / DIP (L2, 스캔 대응)
  SRRIP / DRRIP (L3, 워크셋)
  Hawkeye / Mockingjay (학술)

하드웨어 vs 소프트웨어 캐시
  하드웨어: 자원 고정, 변경 불가, 단순 우선
  소프트웨어: 자원 유동, 변경 가능, 정확도 가능
  → 두 세계가 *완전히 다른 알고리즘*을 채택

핵심 통찰
  "한 시스템의 답이 다른 시스템에 통하지 않는 가장 깔끔한 증명"
  CPU L1의 PLRU = "100억 트랜지스터 시대에도 1비트도 아낌"
  소프트웨어가 자원 풍요 안에서 정확도 추구하는 것과 정반대

다음 문서 예고
  06 → 6레이어 매핑 표 (이 챕터 종합)
       CPU L1 / L3 / OS / InnoDB / Redis / CDN / 브라우저 / useMemo가
       각자의 제약에 맞춰 *같은 LRU 아이디어*를 어떻게 변형했는가
```

---

## 🤔 생각해볼 문제

**Q1.** Tree-PLRU의 미스율이 정확 LRU보다 ~5% 더 높다. 이 손실이 *실제 프로그램 성능*에 미치는 영향을 추정하라. (힌트: L1 미스 비용은 ~10 cycles, L2 hit이 대부분)

**Q2.** ARM Cortex-A는 Tree-PLRU 대신 *Bit-PLRU(MRU bits)*를 쓴다. 8-way에 8 비트(way당 1비트, MRU=1)로 모든 비트가 1이 되면 모두 0으로 reset. 이 방식이 Tree-PLRU와 정확도가 *어떻게* 다른가? 어떤 워크로드에서 더 좋고 어떤 워크로드에서 더 나쁜가?

**Q3.** Intel은 L3에서 LRU를 *완전히 버리고* SRRIP를 채택했다. 만약 데이터센터의 *모든* CPU가 SRRIP를 쓰면, 전 세계 데이터센터 전력 소비가 어떻게 영향받을 것 같은가? (단순화: L3 미스 = DRAM access = ~50× L3 hit의 전력)

> 💡 **해설**
>
> **Q1.** 정확한 계산: L1 미스율 5% relative 증가 = 평균 미스율 5% → 5.25% (예: 워크로드 미스율이 5%였다면). L1 hit 시간 4 cycles, L1 miss + L2 hit 시간 ~12 cycles. 평균 L1 access 시간 = 0.95 × 4 + 0.05 × 12 = 4.4 cycles. PLRU의 경우: 0.9475 × 4 + 0.0525 × 12 = 4.42 cycles. 차이 = 0.02 cycles per access = 0.5% relative slowdown. 즉 *프로그램 전체 실행 시간*에 미치는 영향은 ~0.1~0.5%. 매우 작음. 그런데 면적 절감으로 같은 다이에 L1을 +0.5 KB 더 키울 수 있다면, 미스율이 5% → 4.5%로 감소 → 평균 시간 4.4 → 4.36 cycles → 1% 빠름. 즉 *PLRU 절감분으로 캐시 크기를 늘렸을 때*의 이득이 PLRU의 정확도 손실보다 큼. 이게 트랜지스터 예산을 데이터 비트로 돌리는 정확한 정당화다. 또 하나: L1은 *대부분의 워크로드에서 hit*이므로 (~95%) 정책 차이가 절대적으로 작음. L3는 *미스 비용이 200 cycles*이라 같은 5% 차이가 ~10 cycles 평균 영향. 따라서 L3에 정확 알고리즘(SRRIP, Hawkeye)을 쓰는 게 합리적이다.
>
> **Q2.** Bit-PLRU (MRU bits): 각 way에 1 비트, hit 시 그 way의 bit를 1로 set. 모든 비트가 1이 되면 모두 0으로 reset (자기 자신만 1 유지). 축출 시 bit가 0인 way 중 가장 낮은 인덱스 선택. Tree-PLRU와 비교: (1) 메타데이터: Bit-PLRU 8비트 vs Tree-PLRU 7비트 — 거의 같음. (2) 정확도: Bit-PLRU는 "최근에 한 번이라도 본 적이 있는가"의 boolean만 추적. Tree-PLRU는 트리 구조로 *부분 순서*를 인코딩. 결과적으로 Tree-PLRU가 약간 더 정확함 (실측 ~1~2% relative 차이). (3) 워크로드별 차이: *순차 스캔*에서 Bit-PLRU 우위 — 모든 way가 한 번씩 hit하면 reset이 일어나고 다시 LRU 순서가 시작됨. Tree-PLRU는 트리 비트가 마지막 hit에 편향. *주기적 워크로드(라운드 로빈)*에서 Tree-PLRU 우위 — 트리가 부분 순서 보존. *대부분의 일반 워크로드*에선 Tree-PLRU가 약간 우위. ARM이 Bit-PLRU를 채택한 이유는 회로가 *더 단순*하기 때문 — 트리 순회 대신 bit OR/AND로 끝. 모바일 SoC에서 전력 절감이 중요. Intel은 Tree-PLRU 회로의 면적 / 정확도 트레이드오프에서 트리가 약간 우위라 판단.
>
> **Q3.** 실측: 정확 LRU 대비 SRRIP의 L3 미스율 ~3%p 감소 (mcf 같은 워크로드). 평균 워크로드에서 ~1%p 감소라고 가정. L3 hit 비용 ~3W (동일), L3 miss (DRAM) 비용 ~50W (DRAM activation + transfer). 전 세계 데이터센터 전력 ~200 TWh/year, 그 중 ~30%가 메모리 시스템 (DRAM + 캐시) ≒ 60 TWh/year. L3 미스율이 1%p 감소하면 평균 메모리 시스템 전력 0.3~0.5% 감소 ≒ 0.2~0.3 TWh/year ≒ 50,000~75,000 미국 가정의 1년 전력. 추가로: SRRIP은 *더 적은 미스* → *더 적은 DRAM 활성화* → DRAM 자체 전력도 절감 → cooling 전력도 비례 절감 → 효과 ~2배. 또 *시스템 효율*: 캐시 미스가 적으면 CPU 코어가 더 자주 *유용한 일*을 함 → 같은 throughput을 더 적은 코어로 처리 가능 → 데이터센터 효율 ↑. 결국 "L3 알고리즘 하나" 같은 작은 결정이 전 세계 전력에 ~수 TWh 영향을 줌. 이게 Intel/AMD가 매 세대마다 캐시 정책에 *수억 달러*를 투자하는 이유. PLRU에서 SRRIP, 그리고 ML 기반 정책(Hawkeye)으로의 진화는 *경제적 측면*에서도 정당화된다.

---

<div align="center">

**[⬅️ 이전: LFU·ARC·2Q·TinyLFU](./04-lfu-arc-2q-tinylfu.md)** | **[다음: 같은 알고리즘 매핑 표 ➡️](./06-mapping-table.md)**

</div>
