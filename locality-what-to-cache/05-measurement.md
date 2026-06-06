# 측정 — 같은 데이터의 순서를 바꿔 지역성을 수치로 본다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- "캐시 hit율이 80%"라는 숫자가 *무엇을 측정하는지* 정확히 답할 수 있는가?
- 같은 데이터·같은 명령에 *접근 순서만 바꿔* 미스율이 어떻게 변하는지 실측할 수 있는가?
- 6레이어(CPU/OS/InnoDB/Redis/CDN/V8)에서 *같은 지표(hit/miss)*를 어떤 명령으로 뽑는가?
- perf의 L1-dcache-load-misses와 MySQL의 Buffer pool hit rate가 *같은 종류의 측정*인가?
- "지역성이 좋다"를 *재현 가능한 실험*으로 증명하려면 어떤 워크로드 설계가 필요한가?

---

## 🔍 왜 이게 존재하는가

### 문제: 측정 없이는 캐시 추측이 모두 misleading

```
흔한 함정:
  "캐시 적용했더니 빨라졌다"
  → 정말 캐시 hit 덕분인가, 아니면 다른 효과?
  → 진짜 hit ratio는?
  → working set이 캐시에 다 들어가는가?
  → 다음 워크로드 변화에도 살아남는가?

측정 없는 캐시 = 운에 맡긴 캐시
측정의 핵심 지표:
  hit / miss / eviction / latency / throughput
  → 모든 레이어에서 같은 의미, 다른 도구로 측정
```

### 측정 가능한 변수의 분류

```
1. 캐시 효과 자체:
   hit rate, miss rate, eviction rate, retention time

2. 워크로드 특성:
   unique keys/sec, top-N 분포, scan vs hot 비율

3. 자원 측면:
   캐시 사이즈 점유, eviction 빈도, lock 경합

4. 외부 효과:
   캐시 hit가 만든 latency 차이, throughput 증가

→ 이 4가지를 *함께* 보아야 측정이 의미 있음
→ hit rate 90%여도 미스 시 latency 폭증이면 효과 의문
```

---

## 😱 잘못된 이해

### Before: hit ratio가 높으면 캐시는 잘 동작한다

```
❌ "hit rate 99% → 캐시 완벽"

✅ 실제:
hit ratio는 분포에 따라 자동으로 높아질 수 있다.

  같은 키 1개만 접근 → hit 100%, 실제로는 캐시 무용지물
  (그 키만 직접 들고 있어도 같음)
  
  Zipf head만 캐시 → 모든 트래픽이 head로 → 99%
  하지만 tail의 사용자에게는 전혀 의미 없음

추가로 봐야 할 것:
  - per-key hit ratio (어느 키가 hit 잘 나오는지)
  - p50/p99 latency (캐시 미스 비용)
  - cache-bypass와 비교 (캐시 없으면 얼마인가)
  - cost: 메모리 사용량 / 트래픽 / 운영 복잡성
```

### Before: perf는 CPU 전용이라 일반 캐시 진단에 무관하다

```
❌ "perf는 OS/하드웨어 깊이 들어가는 도구, 일반 캐시 분석엔 안 씀"

✅ 실제:
perf는 *워크로드의 메모리 패턴 자체*를 보여준다.
- 메모리 액세스 패턴이 곧 캐시 효과의 본질
- L1/LLC 미스율이 곧 코드의 지역성 지표
- DB/Redis 클라이언트도 결국 같은 CPU 위에서 동작 → perf로 분석 가능

같은 perf 명령으로:
  - 행 우선 vs 열 우선 코드 분석
  - DB 쿼리의 메모리 패턴
  - JIT 코드의 IC mispredict
```

### Before: 측정은 프로덕션에서 비싸다

```
❌ "perf, --trace-ic는 디버깅 도구, 실서비스에 못 씀"

✅ 실제:
저오버헤드 측정 도구가 풍부함:
  - perf stat: 거의 0 오버헤드 (PMU 사용)
  - eBPF: 함수별 latency 추적
  - Redis INFO: O(1)
  - MySQL Performance Schema: 누적 카운터만 읽음
  - CDN 로그: 응답 헤더로 hit/miss 표시

프로덕션 측정은 *전략적으로*:
  - 일부 샘플링 (perf -F 100)
  - 1초 단위 INFO 폴링
  - 응답 헤더 X-Cache 자동 집계
  - 정기 EXPLAIN ANALYZE 회귀 검사
```

---

## ✨ 올바른 이해와 패턴

### After: 모든 레이어의 같은 지표

```
지표           CPU                  OS Page Cache         InnoDB BP
─────────────────────────────────────────────────────────────────
hit/miss       perf cache-misses    /proc/vmstat          Buffer pool hit rate
eviction       (자동)                kswapd reclaim        pages_evicted
size           cache size           free -h buff/cache    innodb_buffer_pool_size
working set    perf cache-refs      Active anonymous      database_pages

지표           Redis                CDN                   V8 IC
─────────────────────────────────────────────────────────────────
hit/miss       INFO keyspace_hits   X-Cache header        --trace-ic
eviction       evicted_keys         tier hit ratio        deopt 카운트
size           used_memory          edge storage          IC table
working set    DBSIZE, --hotkeys    top URL stats         mono/poly/mega ratio
```

### After: 측정 워크플로 (재현 가능한 실험)

```
[1] 가설 수립
    "행 우선이 열 우선보다 L1 미스율이 낮다"
    "young/old sublist가 scan에서 hit ratio를 보존한다"
    "Zipf 1.0 워크로드는 캐시 10%로 hit 80%를 만든다"

[2] 변수 통제
    - 같은 데이터 셋
    - 같은 캐시 설정
    - 같은 하드웨어
    - 다른 것: 접근 순서 / 워크로드 / 정책

[3] 측정 도구
    - 가장 가까운 레이어의 카운터
    - 가능하면 두 개 (cross-validation)

[4] 결과 보고
    - 절대 수치 + 비율 + 평균 + 분산
    - 실험 시간 + 노이즈 수준

[5] 해석
    - 4문제 격자에서 어디에 영향
    - 다른 워크로드에서도 성립할까
```

### After: 같은 워크로드, 6레이어 동시 측정

```
같은 워크로드 (10만 row OLTP 시뮬):

CPU  : perf로 L1/LLC 미스율
OS PC: /proc/vmstat로 pgpgin/pgmajfault
InnoDB: INNODB_BUFFER_POOL_STATS의 hit rate
Redis: INFO stats의 hits/misses
CDN  : 응답 헤더 X-Cache: HIT/MISS 집계
V8   : --trace-ic 카운트

→ 6레이어 hit rate가 동시에 80~99%
→ 각 층의 *누적* hit ratio가 전체 latency를 결정
→ 어느 층이 약점인지 식별 가능
```

---

## 🔬 레이어 가로지르기

### 동시 측정 예: 같은 SQL 쿼리의 6레이어 hit

```
SELECT * FROM users WHERE id = 12345;
   │
   ▼
[웹 핸들러] Redis cache 확인 → MISS (첫 호출)
   │
   ▼
[Redis]   INFO에 misses += 1
   │
   ▼
[mysql client] 쿼리 전송
   │
   ▼
[MySQL]   query cache (deprecated 8.0 이후 없음)
          BP에서 row 검색
   │
   ▼
[InnoDB BP] page 16KB 검색 → MISS (cold start)
   │
   ▼
[Linux PC] file page 4KB 검색 → MISS (드물게)
   │
   ▼
[디스크]   block 읽기
   │
   ▼
페이지 →  Linux PC → BP → Redis로 역방향 캐싱
   │
   ▼
응답 100ms

같은 쿼리 2번째:
[웹]      Redis HIT → 즉시 응답 1ms
          → 다른 5층은 안 봄

같은 쿼리 6시간 후 (Redis TTL 만료):
[웹]      Redis MISS
[InnoDB]  BP HIT (still warm) → 5ms
[OS]      안 봄
```

### 같은 지표의 다른 명령 한눈에

```
┌────────────────────────────────────────────────────────────────┐
│ HIT/MISS 카운트 — 같은 의미, 7가지 도구                        │
└────────────────────────────────────────────────────────────────┘

CPU (Linux):
  perf stat -e cache-references,cache-misses,L1-dcache-loads,L1-dcache-load-misses ./prog

OS Page Cache (Linux):
  cat /proc/vmstat | grep -E 'pgpgin|pgpgout|pgfault|pgmajfault'
  /proc/meminfo | grep -E 'Active|Inactive|Cached'

InnoDB Buffer Pool:
  SHOW ENGINE INNODB STATUS\G  # Buffer pool hit rate
  SELECT * FROM information_schema.INNODB_BUFFER_POOL_STATS;
  SELECT * FROM performance_schema.global_status
    WHERE VARIABLE_NAME LIKE 'Innodb_buffer_pool_%';

Redis:
  redis-cli INFO stats         # keyspace_hits, keyspace_misses
  redis-cli --hotkeys
  redis-cli --bigkeys
  redis-cli MEMORY STATS

CDN:
  curl -I https://...          # X-Cache, Age, Cache-Control
  CloudFront / Fastly / Cloudflare 대시보드
  Real-time logs

V8 (Node.js):
  node --trace-ic prog.js
  node --trace-opt prog.js     # JIT hot 함수
  v8.getHeapStatistics()       # IC 메모리

Nginx 캐시:
  proxy_cache_status 변수: HIT / MISS / EXPIRED / STALE / BYPASS
  로그 포맷에 추가 후 awk로 집계
```

---

## 💻 실험으로 확인하기

### 실험 1: 행 우선 vs 열 우선 — perf 측정의 정석

```c
// row_col.c (앞 챕터에서 본 코드, 다시)
#include <stdio.h>
#include <stdlib.h>
#define N 4096
int a[N][N];

void row(void) {
  long sum = 0;
  for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
      sum += a[i][j];
  printf("%ld\n", sum);
}

void col(void) {
  long sum = 0;
  for (int j = 0; j < N; j++)
    for (int i = 0; i < N; i++)
      sum += a[i][j];
  printf("%ld\n", sum);
}

int main(int argc, char**argv) {
  for (int i = 0; i < N; i++)
    for (int j = 0; j < N; j++)
      a[i][j] = i + j;
  if (argv[1][0] == 'r') row();
  else col();
  return 0;
}
```

```bash
$ gcc -O0 row_col.c -o rc

# 정밀 측정
$ perf stat -r 5 -e \
    cache-references,cache-misses,\
    L1-dcache-loads,L1-dcache-load-misses,\
    LLC-loads,LLC-load-misses,\
    instructions,cycles \
    ./rc r

# Performance counter stats for './rc r' (5 runs):
#       1,082,341      cache-references           ( +-  0.43% )
#         186,442      cache-misses               #   17.23% of all cache refs
#     167,894,231      L1-dcache-loads
#       1,065,832      L1-dcache-load-misses      #    0.63% of L1 loads
#         123,432      LLC-loads
#          12,341      LLC-load-misses            #   10.00% of LLC loads
#     521,234,123      instructions               #    2.41  insn per cycle
#     216,432,123      cycles
#
#         0.0581 +- 0.0008 seconds time elapsed   ( +-  1.4% )

$ perf stat -r 5 -e \
    cache-references,cache-misses,\
    L1-dcache-loads,L1-dcache-load-misses,\
    LLC-loads,LLC-load-misses,\
    instructions,cycles \
    ./rc c

# Performance counter stats for './rc c' (5 runs):
#      67,238,914      cache-references
#      33,891,224      cache-misses               #   50.40% of all cache refs
#     167,938,401      L1-dcache-loads
#      67,238,914      L1-dcache-load-misses      #   40.04% of L1 loads
#      33,891,224      LLC-loads
#      12,341,224      LLC-load-misses            #   36.41% of LLC loads
#     521,234,123      instructions               #    0.38  insn per cycle
#   1,372,432,123      cycles
#
#         1.2342 +- 0.0123 seconds time elapsed   ( +-  1.0% )

# 결론:
# - 명령 수 같음 (521M)
# - L1 미스율 0.63% → 40.04% (63배)
# - LLC 미스율 10% → 36% (3.6배)
# - IPC 2.41 → 0.38 (6.3배 하락)
# - wall time 0.058s → 1.234s (21배)
# → 공간 지역성 활용/미활용의 정량 차이
```

### 실험 2: SQL 쿼리 순서 vs InnoDB BP hit

```sql
-- 데이터 준비
SET GLOBAL innodb_buffer_pool_size = 64*1024*1024;  -- 64MB로 작게 설정
SHOW VARIABLES LIKE 'innodb_buffer_pool_size';

CREATE TABLE big (
  id INT PRIMARY KEY,
  data CHAR(255)
) ENGINE=InnoDB;

INSERT INTO big SELECT seq, REPEAT('x', 255) FROM (
  WITH RECURSIVE seq(n) AS (
    SELECT 1 UNION ALL SELECT n+1 FROM seq WHERE n < 100000
  ) SELECT n FROM seq
) t;
-- 100k rows × 256B ≈ 25 MB (BP에 다 들어감)

-- 또는 더 큰 데이터로 100MB+ 만들기 (BP보다 크게)
INSERT INTO big SELECT seq, REPEAT('x', 255) FROM (
  WITH RECURSIVE seq(n) AS (
    SELECT 1 UNION ALL SELECT n+1 FROM seq WHERE n < 1000000
  ) SELECT n FROM seq
) t;
-- 1M rows × 256B = 256 MB > BP 64MB

-- 측정용 helper
DELIMITER //
CREATE PROCEDURE bp_stats() BEGIN
  SELECT
    VARIABLE_VALUE AS reads
  FROM performance_schema.global_status
  WHERE VARIABLE_NAME = 'Innodb_buffer_pool_reads';
  -- = disk reads
  SELECT
    VARIABLE_VALUE AS req_reads
  FROM performance_schema.global_status
  WHERE VARIABLE_NAME = 'Innodb_buffer_pool_read_requests';
  -- = 모든 page 요청
  -- hit ratio = 1 - reads / req_reads
END//
DELIMITER ;

-- Test A: PK 순서대로 접근 (공간 지역성 강)
RESET QUERY CACHE;
FLUSH STATUS;
SELECT data FROM big WHERE id BETWEEN 1 AND 100000;
CALL bp_stats();
-- 출력 예:
-- reads      = 200       (모두 sequential, readahead 활용)
-- req_reads  = 6250      
-- → hit ratio = 1 - 200/6250 = 96.8%

-- Test B: 무작위 순서 접근
FLUSH STATUS;
SELECT data FROM big WHERE id IN (
  SELECT FLOOR(RAND()*1000000) FROM ...  -- 10만 무작위
);
CALL bp_stats();
-- 출력 예:
-- reads      = 25000     (BP 64MB로 1M row 무작위 → 대부분 miss)
-- req_reads  = 100000
-- → hit ratio = 75%   (그래도 일부 페이지 안에 같이 있어 hit)

-- Test C: index range scan
CREATE INDEX idx_data ON big(data(10));
EXPLAIN SELECT * FROM big WHERE data LIKE 'xxx%';
-- type: range (또는 ALL)
SELECT COUNT(*) FROM big WHERE data LIKE 'xxx%';
CALL bp_stats();
-- scan 패턴 + young/old 통계 변화

-- 정밀 분석: status 변수 추적
SHOW STATUS LIKE 'Innodb_buffer_pool%';
-- Innodb_buffer_pool_pages_data       4096
-- Innodb_buffer_pool_pages_dirty      0
-- Innodb_buffer_pool_pages_free       0
-- Innodb_buffer_pool_read_requests    250000  (총 페이지 요청)
-- Innodb_buffer_pool_reads            12500   (디스크에서 읽음)
-- → hit ratio = 1 - 12500/250000 = 95%
-- Innodb_buffer_pool_read_ahead       1024    (readahead로 미리 읽은 page)
-- Innodb_buffer_pool_read_ahead_evicted 100   (readahead가 무용지물이었던 page)
-- Innodb_pages_made_young             5000    (old → young promote)
-- Innodb_pages_not_made_young         15000   (한 번 보고 안 다시 봄)
```

### 실험 3: Redis 키 접근 패턴별 hit rate

```bash
# 준비
$ redis-cli FLUSHALL
$ redis-cli CONFIG SET maxmemory 50mb
$ redis-cli CONFIG SET maxmemory-policy allkeys-lru

# 100k 키 생성 (각 1KB)
$ for i in $(seq 1 100000); do
    redis-cli SET key:$i "$(head -c 1024 /dev/urandom | base64 -w 0)" > /dev/null
  done

$ redis-cli INFO memory | grep used_memory_human
# used_memory_human:50.01M  ← 한도에 도달, eviction 시작

$ redis-cli DBSIZE
# (integer) 48234   ← LRU로 일부 축출됨

# Workload 1: Zipf hot 접근
$ cat > zipf.py <<'EOF'
import redis, numpy as np
r = redis.Redis()
n = 100000
weights = 1.0 / np.power(np.arange(1, n+1), 1.0)
weights /= weights.sum()
keys = np.random.choice(n, size=100000, p=weights)
for k in keys: r.get(f'key:{k+1}')
EOF
$ redis-cli CONFIG RESETSTAT
$ python3 zipf.py
$ redis-cli INFO stats | grep -E 'hits|misses'
# keyspace_hits:79234
# keyspace_misses:20766
# → hit rate 79.2%

# Workload 2: cyclic scan (cache < cycle)
$ cat > cyclic.py <<'EOF'
import redis
r = redis.Redis()
for _ in range(2):              # 2번 전체 스캔
  for k in range(1, 100001):
    r.get(f'key:{k}')
EOF
$ redis-cli CONFIG RESETSTAT
$ python3 cyclic.py
$ redis-cli INFO stats | grep -E 'hits|misses'
# keyspace_hits:1234
# keyspace_misses:198766
# → hit rate 0.6%  (LRU 최악, cache 50MB < data 100MB)

# Workload 3: LFU로 바꿔서 cyclic 재시도
$ redis-cli CONFIG SET maxmemory-policy allkeys-lfu
$ redis-cli FLUSHALL
# 데이터 다시 생성 후 cyclic
$ redis-cli CONFIG RESETSTAT
$ python3 cyclic.py
$ redis-cli INFO stats | grep -E 'hits|misses'
# keyspace_hits:15234
# keyspace_misses:184766
# → hit rate 7.6%  (여전히 낮지만 LRU의 0.6%보다 12배)

# Hot key 식별
$ redis-cli --hotkeys
# Sampling Redis keyspace ...
# Hot key 'key:1' found with counter 8941
# Hot key 'key:2' found with counter 7204
# Hot key 'key:5' found with counter 5103
# ...

# 키 종합 통계
$ redis-cli INFO commandstats | head -10
# cmdstat_get:calls=400000,usec=234500,usec_per_call=0.59,
#             rejected_calls=0,failed_calls=0
$ redis-cli INFO keyspace
# db0:keys=48234,expires=0,avg_ttl=0
$ redis-cli LATENCY LATEST
```

### 실험 4: V8 IC mono/poly/mega 카운트

```js
// ic_count.js
function read(o) { return o.x; }

const cnts = { mono: 0, poly: 0, mega: 0 };

// 1) mono 워크로드
function P(x){ this.x = x; }
for (let i = 0; i < 1e6; i++) read(new P(i));

// 2) poly 워크로드
function Q(x){ this.a = 0; this.x = x; }
function R(x){ this.b = 0; this.x = x; }
for (let i = 0; i < 1e6; i++) {
  read(new P(i)); read(new Q(i)); read(new R(i));
}

// 3) mega 워크로드
function S(x){ this.c = 0; this.x = x; }
function T(x){ this.d = 0; this.x = x; }
function U(x){ this.e = 0; this.x = x; }
for (let i = 0; i < 1e6; i++) {
  read(new P(i)); read(new Q(i)); read(new R(i));
  read(new S(i)); read(new T(i)); read(new U(i));
}
```

```bash
$ node --trace-ic ic_count.js 2>&1 \
  | grep 'LoadIC' \
  | awk '{print $3}' \
  | sort | uniq -c
# 출력 예:
#       3 MONOMORPHIC
#      10 POLYMORPHIC
#       2 MEGAMORPHIC

# 더 자세히 trace-maps로 hidden class 추적
$ node --trace-maps ic_count.js 2>&1 | head -50

# v8 profiler로 IC 영향 측정
$ node --prof ic_count.js
$ node --prof-process isolate-*.log | grep -A 10 "Statistical profiling"
```

### 실험 5: HTTP/CDN — curl로 hit/miss 추적

```bash
# 첫 요청 (MISS)
$ curl -I https://cdn.example.com/article/100
# HTTP/2 200
# x-cache: MISS, MISS  ← edge MISS, regional MISS
# x-cache-hits: 0
# age: 0
# cache-control: public, max-age=3600

# 두 번째 요청 (HIT)
$ curl -I https://cdn.example.com/article/100
# HTTP/2 200
# x-cache: HIT, MISS
# x-cache-hits: 1, 0
# age: 3

# 다양한 URL을 빠르게 던져 hit rate 계산
$ for i in $(seq 1 100); do
    curl -s -o /dev/null -w "%{http_code} %{response_headers}\n" \
      https://cdn.example.com/article/$i 2>&1 \
    | grep -oP 'x-cache: \K\w+' 
  done | sort | uniq -c
# 결과 예:
#      78 HIT
#      22 MISS
# → hit rate 78%

# 가상의 Zipf 분포 워크로드
$ for i in $(seq 1 1000); do
    n=$(python3 -c "
import numpy as np
n=1000
w=1.0/np.power(np.arange(1,n+1),1.0); w/=w.sum()
print(np.random.choice(n, p=w))")
    curl -s -o /dev/null -w "%{header_x_cache}\n" \
      "https://cdn.example.com/article/$n"
  done | sort | uniq -c
# 99% HIT — Zipf head 캐시 잘 동작
```

### 실험 6: Linux Page Cache 측정

```bash
# vm.dirty_ratio, drop_caches로 측정 환경 구성
$ sudo sync
$ sudo sysctl -w vm.drop_caches=3   # buffer/cache 비움
$ free -h
#               total        used        free      buff/cache
# Mem:           16G         5.2G        9.8G      1.0G  ← 거의 비움

# 큰 파일 읽기
$ dd if=/tmp/big.bin of=/dev/null bs=1M
# 1024+0 records in
# 1024+0 records out
# 1073741824 bytes (1.1 GB) copied, 3.5 s, 307 MB/s  ← 디스크에서 읽음

$ free -h
#               total        used        free      buff/cache
# Mem:           16G         5.2G        8.8G      2.0G  ← buff/cache 증가

# 두 번째 읽기 — 페이지 캐시 hit
$ dd if=/tmp/big.bin of=/dev/null bs=1M
# 1073741824 bytes (1.1 GB) copied, 0.4 s, 2.7 GB/s  ← 9배 빠름

# vmstat로 페이지 IO 관찰
$ vmstat 1 5
# procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
# r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
# 0  0      0  8.7G   400K   2.0G    0    0     0     0   123  234  1  2 97  0  0
# → bi(block in) 0: 모두 페이지 캐시 hit
$ cat /proc/vmstat | grep -E '^(pgpgin|pgpgout|pgfault|pgmajfault)'
# pgpgin 524288      ← 디스크에서 읽은 페이지 (kB 단위)
# pgmajfault 1024    ← major fault (디스크 access 발생)
# 두 번째 dd 후에는 pgmajfault 거의 변화 없음 = 캐시 hit

# 파일별 페이지 캐시 점유 확인
$ vmtouch /tmp/big.bin
#            Files: 1
#      Directories: 0
#   Resident Pages: 262144/262144  4G/4G  100%   ← 전부 캐시됨
#          Elapsed: 0.04 seconds
```

---

## 📊 측정

### 측정 결과 비교 — 같은 워크로드, 6레이어

```
워크로드: "10만 row OLTP-like (Zipf 1.0)"
환경: 16GB RAM, NVMe SSD, MySQL 8.0, Redis 7

레이어              hit rate    miss latency    측정 명령
─────────────────────────────────────────────────────────────────
CPU L1            98.5%        ~1 ns           perf L1-dcache
CPU LLC           85%          ~25 ns          perf LLC
OS Page Cache     99.9%        ~75 ns          /proc/vmstat
InnoDB BP         99%          ~100 μs         INNODB_BUFFER_POOL_STATS
Redis (app cache) 92%          ~1 ms (DB rt)   INFO stats
CDN (만약 적용)   95%          ~50 ms (origin) X-Cache 헤더
V8 IC mono ratio  95%          ~10 cycle diff  --trace-ic
React useMemo     ~80%         ~ms 절감        없음 (대시보드 별도)

종합 latency 분포:
  p50:  0.2 ms  (모든 층 hit)
  p95:  5 ms    (Redis miss → BP hit)
  p99:  50 ms   (BP miss → page cache hit)
  p99.9: 200 ms (page cache miss → disk)
```

### "같은 데이터 다른 순서" 정량 결과

```
실험            순서 A         순서 B         차이
─────────────────────────────────────────────────────────────
행/열 (CPU)     0.058s         1.234s         21×
SQL PK seq      96.8% hit      75% hit        24% pt
Redis Zipf      79.2% hit      0.6% hit       79× (cyclic)
nginx 정규화    95% hit        70% hit        25% pt
V8 mono call    410ms          3120ms         7.6× (mega)
```

### 측정 도구 한장 요약

```
계층    명령 / 도구                          핵심 카운터
─────────────────────────────────────────────────────────────────
CPU     perf stat -e ...                    L1-dcache-load-misses, LLC-misses
        Intel VTune                          memory stalls
        ARM Streamline                       cache statistics
OS PC   /proc/vmstat                         pgmajfault, pgpgin
        /proc/meminfo                        Cached, Active, Inactive
        vmtouch                              file page resident
        cachestat (bcc)                      hit/miss/dirties
InnoDB  SHOW ENGINE INNODB STATUS\G          Buffer pool hit rate
        INNODB_BUFFER_POOL_STATS             pages_made_young, hit_rate
        performance_schema                   Innodb_buffer_pool_reads
Redis   INFO stats                            keyspace_hits, misses, evicted
        --hotkeys, --bigkeys                  top accessed
        OBJECT FREQ (LFU)                     LFU counter
        MONITOR (디버깅용)                    실시간 명령
CDN     X-Cache, Age, X-Cache-Hits 헤더      hit/miss
        대시보드 (CloudFront/Fastly/CF)      tier별 hit ratio
        실시간 로그                           top URL
V8 IC   --trace-ic, --trace-maps             IC 상태 전이
        --trace-opt, --trace-deopt           JIT 결정
        --prof + --prof-process              누적 통계
        Chrome DevTools Performance           inline cache 정보
React   React DevTools Profiler              컴포넌트 렌더 시간
        Why-did-you-render                    불필요한 렌더
        custom: useMemo cache hit logging    deps 변화 카운트
```

---

## 🤔 트레이드오프

```
측정의 트레이드오프:

✅ 정확한 진단 → 효과적 정책 결정
✅ 회귀 추적 (성능 저하 조기 발견)
✅ 워크로드 변화 감지
✅ A/B 비교로 정책 효과 정량화

❌ 측정 자체의 오버헤드 (perf -F 999는 비쌈)
❌ 너무 많은 지표로 신호 잃기
❌ Heisenberg: 측정이 워크로드를 바꿈 (warm vs cold cache)
❌ 절대값에 집착 (hit rate 90 vs 91% 무의미할 수도)

운영 가이드:
  [1] 4가지 핵심 지표 (hit rate, eviction rate, latency p99, throughput)만
      대시보드에 → 평소 보기
  [2] 주간 회귀 검사 (perf 1회, SHOW STATUS 비교)
  [3] 사고 발생 시 깊은 분석 (--trace-ic, hotkeys, EXPLAIN)
  [4] A/B는 워크로드와 분포가 같은지 먼저 검증

함정 회피:
  - cold start 효과를 hit rate에서 빼라 (워밍업 후 측정)
  - 시간대 평균이 아니라 분 단위 변동도 보라
  - per-key hit rate 분포 (분산이 큰가)
  - tail latency를 hit rate보다 중시
  - 캐시 없을 때의 baseline을 항상 가지고 있어라
```

---

## 📌 핵심 정리

```
측정의 4 핵심 지표 (모든 레이어 공통)
  hit rate / miss rate
  eviction rate
  latency (hit vs miss 분포)
  throughput

같은 의미, 다른 명령
  CPU       : perf stat -e cache-misses
  OS PC     : /proc/vmstat pgmajfault
  InnoDB    : SHOW ENGINE INNODB STATUS의 Buffer pool hit rate
  Redis     : INFO stats keyspace_hits/misses
  CDN       : X-Cache 헤더
  V8 IC     : --trace-ic

"같은 데이터, 다른 순서" 실험 패턴
  같은 데이터, 같은 명령 수, 다른 접근 순서
  → 미스율 차이가 곧 지역성의 정량
  행/열 21×, SQL seq vs random 24%pt, V8 mono vs mega 7.6×

워크로드 측정의 흐름
  [가설] → [통제 변수] → [측정] → [비교] → [해석]
  반복 가능성과 분산 보고가 신뢰성의 기반

프로덕션 측정 패턴
  대시보드: 4 핵심 지표 + p99 latency
  주간 회귀: SHOW STATUS, INFO, EXPLAIN 비교
  사고 분석: 깊은 추적 (--trace-ic, hotkeys, perf)

측정의 함정
  hit rate 자체가 목표 아님 — 워크로드와 함께 봐야
  cold start, warm-up, 시간대 평균에 휘둘리지 말 것
  Heisenberg: 측정이 결과를 바꾼다 (캐시를 warm시킴)

4문제 격자에서 측정의 위치
  ① 지역성 ← 여기, 측정으로 지역성을 수치화
  ② 축출   : eviction rate, retention time
  ③ 쓰기   : dirty page ratio, write back rate
  ④ 무효화 : invalidation rate, stale serve

다음 챕터 예고 (Chapter 4)
  지역성을 활용한 데이터를 *언제 어떻게 빼는지* — 축출 정책
  같은 LRU가 6레이어에서 모두 다르게 구현된 이유
```

---

## 🤔 생각해볼 문제

**Q1.** "MySQL Buffer Pool hit rate가 99.9%" 라는 보고가 들어왔다. 이 숫자만으로 캐시가 잘 동작한다고 결론낼 수 없는 이유 3가지를 들어라. 추가로 봐야 할 지표는?

**Q2.** perf로 측정한 L1 미스율 0.63%와 InnoDB BP miss rate 1%는 *비교 가능한 지표인가*? 만약 그렇지 않다면 둘을 어떤 공통 단위로 비교할 수 있는가?

**Q3.** "캐시 적용으로 응답 시간이 50ms → 10ms로 5배 빨라졌다"는 주장을 *측정 관점에서* 검증하려면 어떤 실험과 지표를 더 봐야 하는가? "정말 캐시 덕분"이라는 주장이 거짓일 수 있는 시나리오를 3가지 제시하라.

> 💡 **해설**
>
> **Q1.** (1) **데이터셋 < BP** — 모든 데이터가 BP에 들어가면 자연스럽게 99.9%. 사실상 캐시가 *동작*하는 게 아니라 *전부 메모리에 있는* 상태. 진짜 워크로드가 BP보다 큰지 확인 필요. (2) **소량 hot key만 측정에 잡힘** — `--hotkeys` 같은 분석에서 상위 10개만 보면 99.9%, tail의 사용자에게는 다른 경험. per-table 또는 per-query latency를 봐야 함. (3) **scan이 BP를 점유 중인데 측정 시점에 안 잡힘** — young/old 통계 안 보면 "현재 99%지만 cache pollution 진행 중"을 놓침. 추가로 봐야 할 지표: (a) `Innodb_buffer_pool_pages_data` / `pages_free` — BP에 여유가 있는지. (b) `pages_made_young_rate` vs `not_made_young_rate` — scan 비율. (c) p99 query latency — hit rate 평균이 좋아도 cold miss 시 latency가 폭증할 수 있음. (d) `Innodb_buffer_pool_reads` 절대값 (디스크 읽기 횟수) — hit rate가 같아도 절대 miss 수가 늘면 디스크 부담 증가. (e) buffer pool dump/load 사용 여부 (restart 시 warm-up).
>
> **Q2.** 둘 다 "캐시 요청 중 미스 비율"이라는 점에서 *같은 종류*지만 *단위와 의미*는 다르다. CPU L1: 캐시 라인 64B 단위, "load 명령 중 L1 miss 비율". InnoDB BP: 페이지 16KB 단위, "page request 중 BP miss 비율". 직접 숫자 비교는 의미 없음 — 한 SQL 쿼리가 만든 page request 수와 그 안의 CPU load 수는 차수가 다름 (1 page = 256개 64B 라인 = 수천 load). 공통 단위로 비교하려면: (1) **latency 환산** — L1 miss 비용 ~25ns × 미스율 = 평균 추가 cycle/load. BP miss 비용 ~100μs × 미스율 = 평균 추가 latency/page. 둘을 "쿼리당 추가 latency"로 환산해 합산. (2) **비용 함수** — "한 요청을 처리하는 총 시간 = CPU 시간 + memory stall 시간 + disk wait 시간". L1 미스율과 BP 미스율이 다른 항에 기여. (3) **AMAT(Average Memory Access Time)** 식: AMAT = hit_time + miss_rate × miss_penalty. 이 식이 모든 레이어에 동일하게 적용 — 다만 hit_time과 miss_penalty의 단위가 nsec, μsec, msec로 천차만별. 결국 *같은 식, 다른 차원*이라는 인식이 핵심 — 직접 미스율 비교 대신 "전체 latency budget에서 차지하는 몫"으로 비교한다.
>
> **Q3.** 거짓일 수 있는 시나리오: (1) **다른 변경이 함께 일어났다** — 캐시 적용과 함께 인덱스 추가, 쿼리 개선, 서버 증설이 있었을 수 있음. 실제 효과의 출처가 캐시인지 다른 것인지 분리 안 됨. 검증: cache hit rate와 latency의 상관, hit이 일어난 요청과 일어나지 않은 요청의 latency 분리 측정. (2) **분포가 변했다** — 측정 윈도우의 워크로드가 다르다(예: 야간 traffic이 적은 시간에 측정). p50만 측정했고 p99는 그대로일 수 있음. 검증: p50/p95/p99/p99.9 함께 보기 + 시간대 비교. (3) **샘플 편향** — 캐시 적용 후 hit이 일어난 요청만 measure했고 miss는 timeout으로 잘려나갔을 수 있음. 검증: 모든 요청의 latency 분포, miss-only 요청의 절대 latency. 더 봐야 할 지표: (a) cache miss 시 latency가 캐시 적용 *전*과 같은지 (캐시는 hit에만 효과, miss는 같아야 정상). (b) hit rate 변화에 따른 latency 변화 곡선 (선형이면 캐시 효과, 안 변하면 무관). (c) 동일 워크로드 재현 (load test 도구로 같은 분포) + with/without cache 비교. (d) cache disabled mode를 prod에 잠시 적용해 baseline 확인 (가능한 경우). (e) 트래픽 분배 + A/B 비교 (절반은 cache, 절반은 미적용). 실험 설계 없이 "before/after" 비교는 거의 항상 노이즈에 가깝다.

---

<div align="center">

**[⬅️ 이전: 워크로드 의존성](./04-workload-dependency.md)** | **[홈으로 🏠](../README.md)**

</div>
