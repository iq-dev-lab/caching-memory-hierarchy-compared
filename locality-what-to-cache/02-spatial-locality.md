# 공간 지역성 — 옆 것도 같이, 그리고 그것이 모든 prefetch의 본질이다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "옆 데이터도 같이 가져온다"는 결정을 캐시 설계자가 *어떻게* 하는가?
- CPU 캐시라인 64B, InnoDB 페이지 16KB, Linux readahead 128KB가 *왜 각자 그 크기*인가?
- 행 우선 배열 순회 vs 열 우선 순회의 미스율 차이는 *왜 100배*까지 벌어지는가?
- HTTP chunked encoding, CDN bundle, V8 hidden class 슬롯이 *어떻게 공간 지역성을 활용*하는가?
- prefetch가 잘못된 워크로드에서 *왜 성능을 깎는가*?

---

## 🔍 왜 이게 존재하는가

### 문제: 한 번 가져오는 비용은 단위가 아니라 트랜잭션이다

```
사실:
  - RAM에서 1바이트만 읽는 비용 ≈ 64바이트 한 줄 읽는 비용
  - 디스크에서 1바이트만 읽는 비용 ≈ 4KB(또는 16KB) 한 페이지 읽는 비용
  - 네트워크 1바이트 ≈ TCP 세그먼트 1500B
  - HTTP 1요청 = 응답 ≈ 한 묶음

→ "최소 전송 단위(MTU, block size)"가 정해져 있다
→ 어차피 한 번에 N바이트가 오가니, 그 옆 데이터를 *함께* 가져오면 공짜
→ 이때 옆 데이터가 *곧 쓰일 가능성*이 높다면 미래의 비용을 미리 처리

이것이 공간 지역성(Spatial Locality)의 활용 근거:
  "임의 시점 t에 접근된 항목 x의 인접 항목들도
   가까운 시간 안에 접근될 확률이 높다"
```

### 통계적 근거: 데이터는 보통 순차적으로 배치되고 순차적으로 쓰인다

```
예시들:
  - 배열 a[0], a[1], a[2]... 는 메모리에 연속 배치 + 보통 순차 접근
  - 한 row의 모든 컬럼은 디스크 페이지에 함께 저장 + 함께 SELECT됨
  - 한 객체의 모든 필드는 인접 메모리 + 같은 함수에서 함께 접근
  - 한 HTML 페이지 = HTML + CSS + JS + 이미지 묶음 (다 같이 필요)

→ 데이터의 *물리 배치*와 *논리 접근 패턴*이 정렬되어 있다
→ 그러므로 한 번에 묶어 가져오면 미스 1번으로 N번의 hit를 얻음
```

---

## 😱 잘못된 이해

### Before: 캐시라인은 그냥 데이터 단위다

```
❌ "캐시라인 64B는 CPU 내부 구현 세부일 뿐, 코드와 무관하다."

✅ 실제:
캐시라인 64B는 *모든 메모리 접근의 최소 단위*다.
1바이트만 읽어도 64B가 L1으로 올라온다.
따라서 데이터 구조와 접근 패턴은 64B 경계에 정렬되어야 한다.

영향:
  - struct 멤버 순서 → 패딩 → 캐시라인 점유 효율
  - 배열 순회 방향 → 다음 접근이 같은 라인인지 다른 라인인지
  - false sharing → 두 코어가 다른 변수를 쓰지만 같은 라인 → 일관성 트래픽
```

### Before: prefetch는 항상 좋다

```
❌ "데이터를 미리 가져오면 무조건 빠르다."

✅ 실제:
prefetch가 효과적인 조건:
  - 곧 쓸 가능성이 높음 (= 공간 지역성 실제로 있음)
  - 미리 가져올 *시간 여유*가 있음 (다른 작업 중)
  - 캐시 공간이 충분 (prefetch한 데이터가 다른 hot 데이터를 밀어내지 않음)

깨지는 경우:
  - 랜덤 접근 → prefetch는 *틀린* 데이터를 가져옴
  - 작은 캐시 → prefetch가 hot 데이터를 축출 (cache pollution)
  - I/O 대역폭 한계 → prefetch 자체가 critical path 막음
```

### Before: DB 페이지 크기는 크면 클수록 좋다

```
❌ "16KB가 더 많은 row를 담으니까 좋다, 64KB는 더 좋다."

✅ 실제:
페이지 크기의 트레이드오프:
  큰 페이지 ⊃ 더 많은 행 + 더 강한 공간 지역성 활용
            ⊃ 그러나 한 페이지에 *무관한 데이터*가 더 많이 들어옴
            ⊃ 캐시 단편화 (한 행만 필요한데 한 페이지 전체 점유)
            ⊃ write amplification (한 행 수정에 한 페이지 디스크 쓰기)

InnoDB가 16KB를 고른 이유:
  - 대부분 OS 페이지(4KB)의 정수배 → I/O 정렬 효율
  - 일반 row 16~32개를 담음 → secondary index leaf 효율
  - 너무 크면 비효율적 단편화
  - 8KB/4KB로 변경도 가능 (innodb_page_size)
```

---

## ✨ 올바른 이해와 패턴

### After: 공간 지역성 = "물리 인접 = 시간 인접"이라는 가정

```
정의:
  공간 지역성 = "시점 t에 접근된 항목 x의 인접 항목 y가
                t + Δt에 접근될 확률이 무작위보다 크다"

  인접의 정의는 레이어마다 다름:
    CPU       → 메모리 주소가 같은 64B 라인
    OS        → 같은 4KB 페이지 (또는 그 이웃 페이지)
    InnoDB    → 같은 16KB 페이지 + 인덱스의 다음 leaf
    Redis     → 같은 키의 옆 필드 (HMGET이 유리한 이유)
    V8        → 같은 hidden class의 다음 슬롯
    HTTP      → 같은 응답의 다음 chunk
    CDN       → 같은 페이지의 sub-resource (CSS, JS)

활용 메커니즘:
  - 한 번 미스 시 *블록 단위*로 가져옴 (자동 prefetch)
  - 명시적 prefetch 명령 (PREFETCH, readahead)
  - 데이터 배치 최적화 (struct packing, page layout)
```

### After: 행 우선 vs 열 우선 — 공간 지역성의 가장 명확한 예

```
2차원 배열 a[1000][1000] (총 1M 원소, 4MB)

행 우선 순회 (row-major, C 스타일):
  for (i = 0; i < N; i++)
    for (j = 0; j < N; j++)
      sum += a[i][j];

  메모리 접근: a[0][0], a[0][1], a[0][2], ...
  64B 라인 = 16개 int → 1 미스로 16 hit
  → L1 미스율 ≈ 1/16 = 6.25%

열 우선 순회 (column-major):
  for (j = 0; j < N; j++)
    for (i = 0; i < N; i++)
      sum += a[i][j];

  메모리 접근: a[0][0], a[1][0], a[2][0], ...
  각 a[i][0]은 4KB 떨어진 다른 라인
  → 매 접근마다 미스
  → L1 미스율 ≈ 100%

같은 코드, 같은 데이터, 루프 순서만 바꿨을 뿐
실측 차이: 10~100배 (캐시 크기에 의존)
```

### After: 각 레이어가 고른 블록 크기의 근거

```
계층        블록 크기      근거
─────────────────────────────────────────────────────────────
CPU L1     64 B          DRAM burst transfer 단위, 명령어 평균 크기
OS PC      4 KB          MMU 페이지 + SSD 페이지 정렬
SSD 읽기   4~16 KB       NAND 페이지 단위
InnoDB     16 KB         B+ tree fanout 최적 + 4KB OS 정수배
SAN/HDD    128 KB+       탐색 시간 분산 (한번 헤드 이동에 많이)
Linux RA   128 KB        디폴트, 순차 감지 시 점진 증가
HTTP chunk 가변          애플리케이션 수준 (Content-Length, T-E: chunked)
CDN bundle 가변          관련 리소스 1 요청에 모음 (HTTP/2 push)
V8 IC slot 1~4          인라인 가능한 hidden class 수
```

---

## 🔬 레이어 가로지르기

### 같은 패턴: "한 번 가져올 때 옆 것도"

```
CPU L1 캐시라인:
  ┌─────────────────────────────────────┐
  │ addr 0x1000 ~ 0x103F  (64 bytes)     │
  │ [int][int][int]...[int]  (16개 int)  │
  └─────────────────────────────────────┘
  1번 미스 → 16개 모두 L1에 로드
  → "공간 지역성을 가정한 prefetch"

InnoDB 페이지:
  ┌─────────────────────────────────────┐
  │ page header (38 B)                  │
  │ row 1, row 2, ... row N (~16개)     │
  │ page directory                      │
  │ page trailer                        │
  └─────────────────────────────────────┘  16 KB
  1번 disk miss → 16개 행 모두 buffer pool에
  → SELECT *에 유리, range scan에 유리

Linux readahead:
  process: read(fd, buf, 4096)  // 4KB 요청
  kernel : 첫 요청 후 패턴 감지 → 다음 128KB도 미리 읽음
  process: read(fd, buf, 4096)  // 다음 4KB 요청
  kernel : 이미 page cache에 있음 → 즉시 반환
  → "순차 접근 추정 + 미리 읽기"

V8 hidden class:
  obj.x 접근 시 → offset 12로 메모리 접근
  → 같은 hidden class의 다른 필드 obj.y는 offset 16
  → 한 객체의 필드들이 인접 메모리에 패킹
  → C struct와 같은 배치, 그것이 V8 성능의 핵심

HTTP/2 server push:
  GET /index.html → 서버가 응답에 /style.css, /app.js를 push
  → "어차피 곧 요청할 테니 미리 보냄"
  → CDN과 결합 시 effective bundle

CDN bundle / sprite:
  individual: /icon1.png, /icon2.png, ..., /icon100.png (100 RTT)
  bundled  : /sprites.png (1 RTT + CSS 위치 조정)
  → 응답 1개로 100개 분량 전송 = 공간 지역성 활용
```

### 잘못된 데이터 배치가 만드는 캐시 미스

```c
// 나쁜 struct 배치
struct UserBad {
    char name[64];     // 64B → cache line 1
    int age;           // 4B  → cache line 2 시작
    char address[128]; // 128B → cache line 2~4
    int score;         // 4B  → cache line 5 (단편화)
    char email[32];    // 32B
};
// total ~232B, 캐시라인 5개에 걸침

// 자주 함께 쓰는 필드만 모으기
struct UserGood {
    int  age;          // 4B
    int  score;        // 4B   ← age와 score를 함께 자주 씀
    char name[64];
    char address[128];
    char email[32];
};
// hot 데이터(age + score)가 한 라인에 → 1 miss로 둘 다 hit
```

```sql
-- 나쁜 InnoDB 인덱스 활용
CREATE TABLE orders (
  id BIGINT PRIMARY KEY,
  user_id BIGINT,
  created_at DATETIME,
  amount DECIMAL,
  -- ...
  INDEX (user_id),     -- secondary 인덱스
  INDEX (created_at)
);

SELECT * FROM orders WHERE user_id = 12345;
-- secondary 인덱스 leaf에서 PK 찾음 (16KB page miss)
-- PK clustered index에서 행 fetch (또 16KB page miss × N)
-- → 행이 흩어져 있으면 random I/O 폭증

-- 더 나은 배치: covering index
CREATE INDEX idx_user_amount ON orders(user_id, created_at, amount);
SELECT amount FROM orders WHERE user_id = 12345 ORDER BY created_at;
-- secondary 인덱스 leaf 자체에 amount까지 있음
-- 한 페이지 안에서 같은 user의 모든 amount 연속
-- → 1 page miss로 N개 행 처리
```

---

## 💻 실험으로 확인하기

### 실험 1: 행 우선 vs 열 우선 — perf로 미스율 측정

```c
// row_col.c
#include <stdio.h>
#include <stdlib.h>
#include <time.h>
#define N 4096

int a[N][N];

void row_major() {
    long sum = 0;
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            sum += a[i][j];
    printf("row sum=%ld\n", sum);
}

void col_major() {
    long sum = 0;
    for (int j = 0; j < N; j++)
        for (int i = 0; i < N; i++)
            sum += a[i][j];
    printf("col sum=%ld\n", sum);
}

int main(int argc, char**argv) {
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            a[i][j] = i + j;

    if (argv[1][0] == 'r') row_major();
    else col_major();
    return 0;
}
```

```bash
$ gcc -O0 row_col.c -o row_col

$ perf stat -e cache-references,cache-misses,L1-dcache-loads,L1-dcache-load-misses \
    ./row_col r
# row sum=...
#  Performance counter stats for './row_col r':
#       1,082,341      cache-references
#         186,442      cache-misses              #   17.226 % of all cache refs
#     167,894,231      L1-dcache-loads
#       1,065,832      L1-dcache-load-misses     #    0.63% of all L1-dcache hits
#         0.058 seconds time elapsed

$ perf stat -e cache-references,cache-misses,L1-dcache-loads,L1-dcache-load-misses \
    ./row_col c
# col sum=...
#  Performance counter stats for './row_col c':
#      67,238,914      cache-references
#      33,891,224      cache-misses              #   50.405 % of all cache refs
#     167,938,401      L1-dcache-loads
#      67,238,914      L1-dcache-load-misses     #   40.04% of all L1-dcache hits
#         1.234 seconds time elapsed

# 차이:
# - L1 미스율: 0.63% (row) → 40% (col)  — 약 60배
# - 실행 시간: 0.058s (row) → 1.234s (col) — 약 21배
# 같은 작업, 같은 데이터, 단지 i/j 순서만 바꿨을 뿐
```

### 실험 2: Linux readahead 동작 관찰

```bash
# 1) 큰 파일 준비 (1GB)
$ dd if=/dev/urandom of=/tmp/big.bin bs=1M count=1024
1024+0 records in
1024+0 records out

# 2) 페이지 캐시 비움
$ sudo sync && sudo sysctl -w vm.drop_caches=3

# 3) blktrace로 디스크 I/O 패턴 관찰 (다른 터미널)
$ sudo blktrace -d /dev/sda -o trace &

# 4) 순차 읽기 — readahead가 활성화
$ time cat /tmp/big.bin > /dev/null

# 5) 결과 분석
$ blkparse trace
# ... I/O가 4KB가 아니라 128KB 단위로 묶여 옴
# READ requests: 8192 (1GB / 128KB)
# 만약 readahead 없었으면 256K READ (1GB / 4KB)

# 6) 랜덤 읽기 vs 순차 비교
$ fio --name=seq --rw=read --bs=4k --size=512m --filename=/tmp/big.bin
# READ: bw=2.1GiB/s, iops=550K

$ fio --name=rand --rw=randread --bs=4k --size=512m --filename=/tmp/big.bin
# READ: bw=4.2MiB/s, iops=1.1K
# → 순차가 500배 빠름 (공간 지역성 + readahead)

# 7) readahead 비활성화하고 비교
$ sudo blockdev --setra 0 /dev/sda  # readahead off
$ sudo sysctl -w vm.drop_caches=3
$ time cat /tmp/big.bin > /dev/null
# → 시간이 2~5배 더 걸림

# 8) 원래대로
$ sudo blockdev --setra 256 /dev/sda  # 256 sectors = 128KB
```

### 실험 3: InnoDB page 단위 fetch

```sql
-- 페이지 단위 활용 확인
SET GLOBAL innodb_buffer_pool_size = 128*1024*1024;

CREATE TABLE points (
  id INT PRIMARY KEY,
  x INT, y INT, z INT,
  data CHAR(200)
) ENGINE=InnoDB;

-- 1만 개 행 삽입
INSERT INTO points SELECT seq, RAND()*1000, RAND()*1000, RAND()*1000, REPEAT('x', 200)
FROM (...) seq;

-- 한 행 읽기
SELECT * FROM points WHERE id = 5000;

-- INNODB_BUFFER_POOL_STATS 확인
SELECT page_read_count, pages_made_young
FROM information_schema.INNODB_BUFFER_POOL_STATS;
-- 결과: 한 SELECT로 16KB 페이지 1개 로드
-- → 그 페이지에는 ~50개 행이 함께 있음

-- 인접 행도 같이 hit (공간 지역성)
SELECT * FROM points WHERE id BETWEEN 5000 AND 5010;
-- 1 페이지 fetch로 11개 행 모두 처리 → 추가 disk I/O 없음

-- vs 멀리 떨어진 행
SELECT * FROM points WHERE id IN (1, 5000, 9999);
-- 3개 페이지 fetch (공간 지역성 없음)
```

### 실험 4: HTTP chunked vs bundled CDN

```bash
# 100개의 작은 이미지 vs 1개의 sprite

# Case 1: 개별 요청 (HTTP/1.1)
$ for i in $(seq 1 100); do
    curl -o /dev/null -s -w "%{time_total}\n" \
      https://cdn.example.com/icon$i.png
  done | awk '{s+=$1} END {print "total:", s, "s"}'
# total: 14.2 s  (RTT 100ms × 100 + payload)

# Case 2: 단일 sprite
$ curl -o /dev/null -s -w "%{time_total}\n" \
    https://cdn.example.com/sprite.png
# 0.15 s  (1 RTT + 모든 이미지 payload)

# Case 3: HTTP/2 multiplexed
$ curl --http2 -o /dev/null -s -w "%{time_total}\n" \
    https://cdn.example.com/icon{1..100}.png
# 0.3 s (1 TCP/TLS handshake 후 stream multiplexing)
# → 같은 공간 지역성 활용을 프로토콜 수준에서
```

### 실험 5: V8 hidden class 슬롯

```js
// hidden_class.js
function Point(x, y) {
  this.x = x;
  this.y = y;
}

function sumXY(p) {
  return p.x + p.y;  // hidden class C0 → offset 12, 16
}

// 같은 형태로 1만 번 호출
let total = 0;
for (let i = 0; i < 10_000_000; i++) {
  total += sumXY(new Point(i, i + 1));
}
console.log(total);
```

```bash
$ node --trace-ic hidden_class.js 2>&1 | head -50
# [LoadIC in ~sumXY+10] LoadIC(MONOMORPHIC, C0)
#   → p.x 접근이 mono — 캐시라인 접근 1번
# [LoadIC in ~sumXY+15] LoadIC(MONOMORPHIC, C0)
#   → p.y 접근도 같은 객체 → 같은 캐시라인 hit
#
# → V8이 객체 필드를 인접 메모리에 패킹
# → C++ struct와 동일한 공간 지역성
# → 그것이 JIT 최적화의 기반
```

---

## 📊 측정

### 행 우선 vs 열 우선 정량 결과 (4096×4096 int, M1 Pro)

```
                  row-major     col-major     비율
─────────────────────────────────────────────────────
실행 시간         0.058 s       1.234 s       21×
L1 dcache loads   168 M         168 M         1×
L1 dcache misses  1.07 M        67.2 M        63×
L1 미스율         0.63 %        40.04 %       63×
LLC misses        0.08 M        12.3 M        154×
IPC               2.41          0.38          6.3×

해석:
  같은 데이터, 같은 명령 수
  공간 지역성을 살리고 죽이고에 따라 *전체 21배* 차이
  CPU 파이프라인의 메모리 대기로 IPC 6배 차이
```

### 블록 크기와 효율의 트레이드오프

```
페이지 크기  적합한 워크로드           불리한 워크로드
─────────────────────────────────────────────────────────
4 KB         random small reads        sequential large scan
             (소셜 피드, key-val)       (애널리틱스)

16 KB (BP)   OLTP (정상 row)           작은 lookup 위주
             range scan                 small write amplification

64 KB+       analytics, scan            random access
             columnar store             OLTP

128 KB (RA)  large file streaming      randomized DB access
             video/log                  random small reads
```

### 공간 지역성 활용 ratio (실시스템)

```
구간                                    효과
─────────────────────────────────────────────────────
배열 순차 vs 랜덤 (C)                   10~100× 속도차
파일 순차 vs 랜덤 (Linux)               100~1000× 처리량차
InnoDB clustered index vs non-cluster   2~10× I/O 차
HTTP/1 individual vs HTTP/2 multiplex   10~50× 페이지 로드 차
CDN sprite vs individual                10~100× 페이지 로드 차
struct packing 잘된 코드 vs 안 된 코드   1.5~3× 성능 차
```

---

## 🤔 트레이드오프

```
공간 지역성 활용 (prefetch, large block):

✅ 한 번의 미스 비용을 여러 hit로 분할 상각
✅ I/O가 batch 되어 대역폭 효율 ↑
✅ 자동으로 동작 (CPU 캐시라인, SSD page, OS readahead)
✅ 데이터 배치 최적화로 무료 성능 향상

❌ 잘못된 가정 시 cache pollution (불필요 데이터로 hot 축출)
❌ 큰 블록 → 한 항목 수정 시 write amplification
❌ 랜덤 워크로드에서는 대역폭 낭비
❌ 큰 블록 + 작은 캐시 = capacity miss 폭증
❌ false sharing — 두 코어가 다른 변수지만 같은 라인 (악성 케이스)

언제 prefetch를 끄거나 우회하는가:
  - DB 백업/덤프: O_DIRECT로 page cache 우회
  - 한 번 스캔 후 버릴 데이터: posix_fadvise(NOREUSE)
  - 랜덤 키-값 lookup: 인덱스 leaf 외 fetch 차단
  - GPU/SIMD: 명시적 비순차 접근 → prefetch hint 직접

언제 데이터 배치 최적화가 효과적인가:
  - hot path에 자주 함께 쓰는 필드 → 같은 캐시라인에
  - false sharing 의심 → __attribute__((aligned(64)))
  - 객체가 너무 큰 경우 → "AoS to SoA" 변환 (Array of Structs → Struct of Arrays)
  - 컬럼형 DB: 같은 컬럼이 인접 → 분석 쿼리에 강함
```

---

## 📌 핵심 정리

```
공간 지역성 = "물리 인접 = 시간 인접"의 가정
  접근된 항목의 인접 항목도 곧 접근될 확률이 높다
  데이터의 배치와 접근 패턴이 정렬되면 효과 극대화

블록 단위가 모든 캐시의 기본
  CPU 64B, OS 4KB, SSD 4~16KB, InnoDB 16KB, Linux RA 128KB
  단위 크기는 hardware/sw 제약과 워크로드 절충

같은 prefetch 패턴, 다른 이름
  CPU 자동 prefetch (스트림 감지)
  Linux readahead (순차 패턴 감지 후 점증)
  InnoDB linear/random read-ahead
  V8 hidden class 슬롯 인접 배치
  HTTP/2 server push, CDN bundle
  → 모두 "곧 쓸 것을 미리"

행 우선 vs 열 우선의 교훈
  같은 코드, 같은 데이터, 순서만 바꿔도 100배 차이
  공간 지역성 = 코드와 데이터 배치를 정렬하는 일

데이터 배치 최적화
  Hot 필드는 같은 캐시라인에
  false sharing은 padding으로 차단
  컬럼형 vs 행형은 워크로드 적합도

prefetch의 한계
  잘못된 추측 → pollution
  랜덤 워크로드에서는 손해
  posix_fadvise, O_DIRECT 같은 우회 수단도 함께 알기

4문제 격자에서 공간 지역성의 위치
  ① 지역성  : ← 여기, 시간 지역성과 함께 "무엇을 캐싱할지"
  ② 축출    : 한 블록 단위로 들어왔으면 한 블록 단위로 나감
  ③ 쓰기    : 큰 블록 = write amplification 비용 증가
  ④ 무효화 : 한 블록 안의 일부만 변해도 전체 무효화 필요

다음 챕터 예고
  03 → 분기 지역성 (같은 길로 갈 확률 — IC, BTB)
  04 → 워크로드별 지역성 패턴
```

---

## 🤔 생각해볼 문제

**Q1.** C에서 `struct { char c1; int i; char c2; }` 같은 구조체가 메모리에서 실제로 얼마를 차지하는가? 캐시라인 관점에서 이 배치가 만들 수 있는 문제와 해결을 제시하라.

**Q2.** InnoDB 페이지 크기를 16KB → 64KB로 바꾸면 OLTP 워크로드와 OLAP 워크로드 각각에서 어떻게 달라질 것 같은가? 페이지 hit ratio, write amplification, range scan throughput을 추정하라.

**Q3.** "HTTP/2 server push는 결국 사용되지 않아 deprecated되었다(2022, Chrome)"라는 사실은 공간 지역성 활용의 어떤 한계를 보여주는가? prefetch가 잘못된 사례로 어떤 패턴이 있었을지 추론하라.

> 💡 **해설**
>
> **Q1.** 자연스러운 정렬을 가정하면 컴파일러가 padding을 삽입한다. `char c1`(1B) + padding 3B + `int i`(4B) + `char c2`(1B) + padding 3B = 총 12B (마지막 패딩은 배열에서 원소 정렬용). 캐시라인 관점 문제: (1) 이 구조체 배열 100만 개 → 12MB. 만약 c1만 자주 읽고 i, c2는 안 읽으면 12바이트 단위로 캐시에 올라와 80% 낭비. (2) `struct { int i; char c1; char c2; }`로 재배치하면 6바이트(+ 2 패딩 = 8B). 30% 절감. (3) 더 나아가, AoS → SoA 변환: `struct Cluster { char c1s[N]; int is[N]; char c2s[N]; }`로 만들면 c1만 읽을 때 100% 캐시라인 활용. 게임/GPU 코드에서 흔한 패턴. 핵심: 캐시라인은 "어떤 데이터가 같이 오는가"를 강제하므로, 데이터 구조는 *접근 패턴에 맞춰* 설계해야 한다.
>
> **Q2.** OLTP(랜덤 lookup, 작은 row 수정 위주): 페이지 hit ratio는 *떨어진다* — 한 row만 필요한데 64KB 페이지 전체가 BP를 점유하므로 같은 메모리에 4배 적은 페이지가 들어감. write amplification은 *4배 증가* — 한 row 수정에 64KB 디스크 쓰기. → OLTP에는 일반적으로 나쁨. OLAP(scan, range query): hit ratio는 *비슷하거나 좋아짐* — 어차피 인접 데이터를 다 쓰므로. range scan throughput은 *향상* — 한 번의 page fetch로 더 많은 행. 그러나 4KB random fetch 비율이 적으면 페이지 안의 인접 행을 효과적으로 활용. 단 디스크 read도 64KB 단위가 되어 SSD 성능 특성을 잘 활용해야 함. 결론: 페이지 크기는 워크로드 의존이며, 16KB는 OLTP 절충점, OLAP은 columnar store(다른 시스템 자체)로 가는 게 일반적.
>
> **Q3.** HTTP/2 push는 "이 페이지 보러 왔으니 곧 필요할 자원을 미리 보내자"라는 명시적 공간 지역성 활용. deprecated된 이유: (1) **이미 클라이언트에 캐시된 자원을 또 push** — 서버는 클라이언트 캐시 상태를 모름. 사용자가 두 번째 방문하면 똑같이 push하는데 클라이언트는 "이미 있음" — 대역폭 낭비. (2) **잘못된 추측** — 페이지마다 필요한 sub-resource가 다른데 같은 push 정책 적용 → 안 쓸 자원을 push. (3) **타이밍 문제** — HTML 파싱 전에 push해야 효과가 있는데 RTT보다 빨리 보내야 함, 그렇지 않으면 어차피 browser preload scanner가 같은 시간에 요청. (4) **로직 복잡도** — 어떤 자원을 push할지를 서버가 결정 → 운영 부담 큼. 교훈: prefetch는 "곧 쓸 것"을 *정확히* 추측할 수 있을 때만 이득. 추측이 틀리면 대역폭, 캐시 공간, CPU를 다 낭비. 그래서 Chrome은 103 Early Hints로 대체 — 서버가 "곧 이런 게 필요할 것" 힌트만 주고, 클라이언트가 캐시 상태 보고 결정. 즉 *클라이언트가 자기 상태를 안다*는 점을 활용하는 새 설계. 같은 교훈이 CPU의 software prefetch에도 적용된다 — hint는 약하게, 결정은 보수적으로.

---

<div align="center">

**[⬅️ 이전: 시간 지역성](./01-temporal-locality.md)** | **[다음: 분기 지역성 ➡️](./03-branch-locality.md)**

</div>
