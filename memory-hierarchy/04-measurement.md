# 측정 — 같은 지표를 6레이어에서 *동시* 관찰하기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 캐시 효과를 측정하는 *공통 지표 4가지* (히트율·미스율·축출률·지연)을 각 레이어에서 어떤 명령어로 보는가?
- CPU의 `perf`, MySQL의 `SHOW ENGINE INNODB STATUS`, Redis의 `INFO stats`, CDN의 `X-Cache` 헤더, V8의 `--trace-ic`가 같은 지표를 *왜 그렇게 다르게* 표현하는가?
- 같은 워크로드를 6레이어에서 동시 관찰하려면 무엇이 필요한가?
- "전체 히트율"이라는 한 숫자만 보고 의사결정하면 왜 위험한가?
- 히트율 외에 *반드시 같이* 봐야 하는 부수 지표(축출률, 대기 시간, 캐시 크기)는?

---

## 🔍 왜 이게 존재하는가

### 문제: 캐시는 *눈에 보이지 않는다*

```
보통 코드를 봐서는 캐시가 정상인지 알 수 없다.

  SELECT * FROM users WHERE id = 42;
  → 이 쿼리가 50µs 걸렸을 수도 (BP hit)
  → 200µs 걸렸을 수도 (BP miss → SSD)
  → 50ms 걸렸을 수도 (테이블 잠금 대기)

  같은 코드, 같은 결과, 100배 다른 지연.
  차이의 원인은 *캐시 상태*에 있다.

  캐시 상태는:
    - 메모리 어딘가의 자료구조 (눈 안 보임)
    - 운영 중에는 끊임없이 변함
    - 측정 도구가 없으면 *추측만 가능*
```

```
실패 사례 (측정 없이 추측한 결과):

  "Redis가 캐시하고 있으니 빠를 것이다" 
    → 실제로는 maxmemory eviction이 너무 자주 일어나 히트율 30%
    → DB가 비명을 지름

  "SSD니까 디스크는 빠를 것이다"
    → 실제로는 워킹 셋이 RAM에 들어가 Page Cache 95% hit
    → SSD는 거의 안 쓰임 (다행)

  "CDN을 깔았으니 origin 부하가 줄 것이다"
    → 실제로는 Vary: Cookie로 캐시 키가 사용자별
    → CDN hit rate 5%, origin이 95% 처리 중

→ *측정* 없이는 캐시 시스템을 운영할 수 없다.
```

### 6레이어의 공통 지표 4가지

```
어느 레이어든 다음 4가지를 본다:

  1. hit_rate    = hits / (hits + misses)        — "얼마나 자주 캐시에서 응답"
  2. miss_rate   = misses / (hits + misses)      — hit_rate의 보수
  3. eviction_rate = evictions / time            — "얼마나 자주 데이터를 버려야 했나"
  4. avg_latency = total_time / requests         — "평균 응답 시간"

추가 지표:
  5. capacity   = used / total                    — "캐시가 얼마나 차 있는가"
  6. write_rate / read_rate                       — "쓰기 비율"
  7. churn      = (evictions + insertions) / time — "캐시 회전율"
  
→ 같은 지표를 6레이어가 각자의 명령어로 노출
→ 도구를 통일하면 *횡단 비교*가 가능해진다.
```

---

## 😱 잘못된 이해

### Before: 히트율만 보면 된다

```
❌ 잘못된 이해
"Redis 히트율이 99%니까 캐시 시스템은 건강하다"

✅ 실제
히트율 99%여도 다음이 함정:
  - eviction_rate가 폭증 중: 워킹 셋 절벽 직전
  - latency p99가 점점 증가: hot key 경합
  - capacity가 100%: 더 못 넣음
  - write_rate가 폭증: persistence가 못 따라감

→ 히트율은 *4개 지표 중 하나*일 뿐.
→ 다른 셋을 같이 안 보면 사고를 놓친다.
```

### Before: 도구마다 의미가 같다

```
❌ 잘못된 이해
"perf의 hit rate와 Redis의 hit rate와 CDN의 hit rate는 같은 의미"

✅ 실제
의미가 미묘하게 다르다:
  - perf L1 hit rate: 캐시라인 단위, 사이클 단위로 계산
  - Redis hit rate: 키 GET 호출 단위
  - CDN hit rate: HTTP 요청 단위, *바이트 단위 hit*는 또 다른 지표
  - MySQL BP hit rate: 페이지 read request 단위

같은 *이름*의 다른 지표.
교차 비교할 때는 "단위가 무엇인가"를 항상 확인.
```

### Before: 한 번 측정하면 끝

```
❌ 잘못된 이해
"어제 측정해 보니 hit rate 99%였으니 안심"

✅ 실제
워킹 셋이 시간에 따라 변한다 (Ch2).
캠페인 시작, 배치 작업, 배포 후 등이 즉시 히트율을 떨어뜨림.

→ 측정은 *지속적*이어야 한다.
→ Prometheus, Grafana 등으로 시계열로 보고
→ 알람: 히트율 임계 이하, eviction 급증 등
```

---

## ✨ 올바른 이해와 패턴

### After: 6레이어의 공통 측정 표

```
| 레이어        | 도구                  | hit rate         | miss rate   | eviction      | avg latency       |
|--------------|----------------------|------------------|-------------|---------------|-------------------|
| CPU L1/L3    | perf stat            | L1-dcache-loads  | (-misses)   | -             | cycles/inst       |
| OS PageCache | /proc/vmstat         | pgfault          | pgmajfault  | pageoutrun    | iostat            |
| MySQL BP     | SHOW INNODB STATUS   | hit rate / 1000  | pool_reads  | pages_made_*  | innodb_row_lock_* |
| Redis        | INFO stats           | keyspace_hits    | misses      | evicted_keys  | SLOWLOG, LATENCY  |
| HTTP/CDN     | Cache-Control, X-Cache| (HIT count)     | (MISS)      | (Age 큰 값)    | server-timing     |
| Browser      | DevTools Network     | "(from cache)"   | 200/304     | (재방문 비율)  | TTFB, FCP         |
| V8 IC        | --trace-ic           | mono             | poly, mega  | bust          | runtime per call  |
```

### After: 측정의 *시점*과 *주기*

```
실시간 (1초 단위):
  - 운영 대시보드용
  - Prometheus + Grafana
  - 임계값 알람용

준실시간 (1분 단위):
  - 트렌드 관찰
  - 워킹 셋 변동
  - 캐시 히트 곡선

배치 (시간/일 단위):
  - 히트율 곡선 (사이즈 변화 효과)
  - top-N hot keys
  - 비용 분석

이벤트 기반:
  - 배포 후 워밍업 시간
  - 캠페인 시작 후 워킹 셋 폭증
  - 장애 후 cold start 진입 시간
```

---

## 🔬 레이어 가로지르기 — 한 워크로드, 6 도구 동시 관찰

### 동일 워크로드 시나리오

```
워크로드:
  - 10초 동안 1000 req/s
  - GET /api/user/{id}, id는 Zipf 분포 (1~1000)
  - 응답은 DB 쿼리 결과를 캐시
  
관찰 도구: 6개 동시 작동
  - perf       (CPU)
  - vmstat     (OS)
  - mysql      (BP)
  - redis-cli  (Redis)
  - curl       (CDN/HTTP)
  - chrome devtools (Browser)
```

### 각 레이어의 출력 — 실제 출력 예시

#### 1) CPU 캐시 (perf)

```bash
$ sudo perf stat -e cycles,instructions, \
                  L1-dcache-loads,L1-dcache-load-misses, \
                  LLC-loads,LLC-load-misses \
                  -p $(pgrep node) \
                  sleep 10

 Performance counter stats for process id '1234':

    24,000,124,801      cycles
    18,000,532,210      instructions       (#  0.75 insn per cycle)
     5,200,210,000      L1-dcache-loads
       320,210,500      L1-dcache-load-misses    (# 6.15% of L1 loads)
       310,810,000      LLC-loads
        15,420,000      LLC-load-misses          (# 4.96% of LLC loads)

     10.001 seconds time elapsed

해석:
  L1 hit rate: 93.85%
  LLC hit rate: 95.04% (of L1 misses)
  최종 DRAM 액세스 = 0.0615 × 0.0496 = 0.30% — 양호
```

#### 2) OS Page Cache (vmstat, /proc/vmstat)

```bash
$ vmstat 1
procs -----------memory---------- ---swap-- -----io---- -system-- ------cpu-----
 r  b   swpd   free   buff  cache   si   so    bi    bo   in   cs us sy id wa st
 1  0      0  82344  21080 1842340    0    0     8    24  120  450 12  3 84  1  0
 1  0      0  82344  21080 1842340    0    0     0     0  118  442 11  3 85  1  0
 0  0      0  82344  21080 1842340    0    0     0     0  121  461 12  3 84  1  0

# buff/cache 안정 → Page Cache 히트 중
# bi/bo (block in/out) 거의 0 → SSD 거의 안 읽음

$ cat /proc/vmstat | grep -E 'pgfault|pgmajfault'
pgfault 8421340          ← total minor + major
pgmajfault 421           ← major fault (실제 SSD 읽기)

# major fault 비율: 421 / 8,421,340 = 0.005% → Page Cache 99.995% hit
```

#### 3) DB Buffer Pool (MySQL)

```sql
-- 핵심 명령
SHOW ENGINE INNODB STATUS\G

-- 출력 중 BUFFER POOL AND MEMORY 섹션
----------------------
BUFFER POOL AND MEMORY
----------------------
Total large memory allocated 137428992
Buffer pool size   8192
Buffer pool size, bytes 134217728
Free buffers       321
Database pages     7842
Old database pages 2891
Modified db pages  42
Pending reads      0
Pending writes: LRU 0, flush list 0, single page 0
Pages made young 1842, not young 8420                  ← LRU 영역 이동
0.20 youngs/s, 0.50 non-youngs/s
Pages read 4210, created 891, written 1240
0.10 reads/s, 0.05 creates/s, 0.20 writes/s
Buffer pool hit rate 998 / 1000, young-making rate 2 / 1000 not 5 / 1000
                    ^^^^^^^^^^^                                    
                    BP hit rate 99.8%
Pages read ahead 0.00/s, evicted without access 0.00/s, Random read ahead 0.00/s

-- 상세 통계
SELECT * FROM information_schema.innodb_buffer_pool_stats\G

POOL_ID: 0
POOL_SIZE: 8192
FREE_BUFFERS: 321
DATABASE_PAGES: 7842
OLD_DATABASE_PAGES: 2891
MODIFIED_DATABASE_PAGES: 42
PENDING_READS: 0
PENDING_FLUSH_LRU: 0
PENDING_FLUSH_LIST: 0
PAGES_MADE_YOUNG: 1842
PAGES_NOT_MADE_YOUNG: 8420
PAGES_MADE_YOUNG_RATE: 0.2
PAGES_MADE_NOT_YOUNG_RATE: 0.5
NUMBER_PAGES_READ: 4210
NUMBER_PAGES_CREATED: 891
NUMBER_PAGES_WRITTEN: 1240
PAGES_READ_RATE: 0.1
PAGES_CREATE_RATE: 0.05
PAGES_WRITTEN_RATE: 0.2
NUMBER_PAGES_GET: 8421000
HIT_RATE: 998                              ← 1000분의 998 = 99.8%
YOUNG_MAKE_PER_THOUSAND_GETS: 2
NOT_YOUNG_MAKE_PER_THOUSAND_GETS: 5
NUMBER_PAGES_READ_AHEAD: 0
NUMBER_READ_AHEAD_EVICTED: 0
READ_AHEAD_RATE: 0
READ_AHEAD_EVICTED_RATE: 0
LRU_IO_TOTAL: 0
LRU_IO_CURRENT: 0
UNCOMPRESS_TOTAL: 0
UNCOMPRESS_CURRENT: 0
```

#### 4) Redis (INFO stats)

```bash
$ redis-cli INFO stats
# Stats
total_connections_received:1421
total_commands_processed:8421340
instantaneous_ops_per_sec:1024
total_net_input_bytes:842134000
total_net_output_bytes:4210670000
rejected_connections:0
sync_full:0
sync_partial_ok:0
sync_partial_err:0
expired_keys:421
evicted_keys:0                       ← 0이면 워킹 셋이 fit
keyspace_hits:8420918                ← 누적 hits
keyspace_misses:422                  ← 누적 misses
                                     ← hit rate = 8420918/(8420918+422) = 99.995%
pubsub_channels:0
pubsub_patterns:0

$ redis-cli INFO memory
# Memory
used_memory:3892456888               ← 3.6 GB
used_memory_human:3.62G
used_memory_rss:4521234567           ← 4.21 GB (실제 OS 점유)
used_memory_peak:4012345678
maxmemory:4294967296                 ← 4 GB 제한
maxmemory_human:4.00G
maxmemory_policy:allkeys-lru
mem_fragmentation_ratio:1.16

$ redis-cli LATENCY LATEST
1) 1) "fast-command"
   2) (integer) 1714234234
   3) (integer) 5            ← 5ms 스파이크
   4) (integer) 42
```

#### 5) HTTP/CDN

```bash
# CDN Hit/Miss는 응답 헤더로
$ curl -sI https://cdn.example.com/api/users.json | head
HTTP/2 200
date: Mon, 06 Jun 2026 12:34:56 GMT
content-type: application/json
cache-control: public, max-age=300, s-maxage=3600
age: 1842                            ← 캐시에 든 지 1842초
x-cache: HIT                         ← edge에서 hit
x-cache-hits: 124                    ← 이 객체가 124번 hit
x-served-by: cache-icn-AICN-1
server-timing: cdn-cache;desc=HIT;dur=2, edge;dur=4

# CDN 통계는 보통 콘솔/대시보드에서:
# Cloudflare:
#   - Cache Status: HIT/MISS/DYNAMIC/BYPASS 분포
#   - Cached Requests vs Uncached
#   - Bandwidth Saved
# Fastly:
#   - Hit Ratio, Bandwidth Hit Ratio
#   - Origin Offload
```

#### 6) Browser (Chrome DevTools)

```
Network 탭에서:
  - Size 열: "(from disk cache)", "(from memory cache)", 또는 실제 크기
  - Time 열: TTFB + Content download
  - 회색 행: cache hit
  - 흰색 행: 네트워크 fetch
  
필터:
  - "Disable cache" 체크로 강제 reload 비교
  - "Slow 3G" 옵션으로 캐시 효과 극대화
  
Performance 탭:
  - First Contentful Paint (FCP)
  - Largest Contentful Paint (LCP)
  - Time to Interactive (TTI)
  
  → 캐시 효과는 LCP에 직접 반영
```

#### 7) V8 Inline Cache

```bash
$ node --trace-ic app.js 2>&1 | head -50
[TraceIC] (StoreIC) [@ 0x7f23a4 :: 12] (mono) ic= 0x123
[TraceIC] (LoadIC)  [@ 0x7f23a4 :: 24] (mono) ic= 0x456
[TraceIC] (LoadIC)  [@ 0x7f23a4 :: 24] (mono → poly) ic= 0x457
[TraceIC] (LoadIC)  [@ 0x7f23a4 :: 24] (poly → megamorphic) ic= 0x458
...

# 통계 요약
$ node --trace-ic app.js 2>&1 | \
  awk '/TraceIC/ {n[$3]++} END {for (k in n) print n[k], k}' | \
  sort -rn

8421340  (mono)        ← 단형, 빠름
  42130  (poly)        ← 다형, 느려짐
   1420  (megamorphic) ← 매우 느림, IC bust
```

---

## 💻 실험으로 확인하기

### 실험 1: 6 도구를 *병렬*로 띄우는 셸 스크립트

```bash
#!/bin/bash
# measure-all.sh — 같은 워크로드 동안 6개 캐시를 동시 관찰

# 1) Reset everything
echo 3 | sudo tee /proc/sys/vm/drop_caches
mysql -e "FLUSH TABLES; ALTER INSTANCE RELOAD KEYRING;"
redis-cli FLUSHDB
# CDN purge는 별도 API

# 2) Start measurement in parallel
sudo perf stat -e L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses \
     -p $(pgrep -f 'node app.js') sleep 30 \
     2> perf-output.txt &
PERF_PID=$!

vmstat 1 30 > vmstat-output.txt &
VMSTAT_PID=$!

(for i in $(seq 1 30); do
   mysql -BNe "SELECT NUMBER_PAGES_GET, HIT_RATE 
              FROM information_schema.innodb_buffer_pool_stats;"
   sleep 1
 done) > mysql-output.txt &
MYSQL_PID=$!

(for i in $(seq 1 30); do
   redis-cli INFO stats | grep -E 'hits|misses|evicted'
   sleep 1
 done) > redis-output.txt &
REDIS_PID=$!

# 3) Run workload
echo "Starting load..."
wrk -t10 -c100 -d30s https://localhost/api/users > workload-output.txt
echo "Load done"

# 4) Collect
wait $PERF_PID $VMSTAT_PID $MYSQL_PID $REDIS_PID

# 5) Summarize
echo "=== CPU ==="
grep -E 'L1-dcache|LLC' perf-output.txt
echo "=== OS ==="
tail -5 vmstat-output.txt | awk '{print "  bi:", $9, "bo:", $10}'
echo "=== MySQL BP ==="
tail -5 mysql-output.txt
echo "=== Redis ==="
tail -10 redis-output.txt
echo "=== Workload ==="
grep -E 'Requests/sec|Latency' workload-output.txt
```

### 실험 2: 같은 데이터, 다른 캐시 상태에서 측정

```bash
# 1) Cold (모든 캐시 비우기)
./reset-caches.sh
time curl https://localhost/api/user/42
# real 0m0.150s

# 2) Warm 1차 (Browser, CDN cold이지만 Redis/BP hit)
redis-cli SET user:42 '{"id":42,...}'   # 미리 채움
time curl https://localhost/api/user/42
# real 0m0.080s

# 3) Warm 2차 (CDN edge에도 캐시)
time curl https://localhost/api/user/42
# real 0m0.012s

# 같은 요청의 3가지 지연:
# - 모든 캐시 cold: 150ms
# - Redis hit, CDN cold: 80ms
# - CDN hit: 12ms
# → 12배 차이가 캐시 한 층의 영향
```

### 실험 3: 캐시 사이즈 변경의 히트율 영향 그리기

```bash
# Redis maxmemory를 변화시키며 히트율 추적

for size in 128 256 512 1024 2048 4096; do
  redis-cli CONFIG SET maxmemory "${size}mb"
  redis-cli CONFIG RESETSTAT
  
  # 워크로드
  wrk -t4 -c100 -d60s https://localhost/api/users > /dev/null
  
  # 히트율
  hits=$(redis-cli INFO stats | awk -F: '/keyspace_hits/ {print $2}' | tr -d '\r')
  misses=$(redis-cli INFO stats | awk -F: '/keyspace_misses/ {print $2}' | tr -d '\r')
  evicted=$(redis-cli INFO stats | awk -F: '/evicted_keys/ {print $2}' | tr -d '\r')
  total=$((hits + misses))
  rate=$(echo "scale=4; $hits / $total * 100" | bc)
  
  echo "size=${size}MB hit_rate=${rate}% evicted=${evicted}"
done

# 출력 예:
# size=128MB  hit_rate=42.10% evicted=421000  ← 절벽 아래
# size=256MB  hit_rate=68.50% evicted=84000
# size=512MB  hit_rate=91.20% evicted=8400
# size=1024MB hit_rate=99.10% evicted=42      ← 절벽 위
# size=2048MB hit_rate=99.92% evicted=0
# size=4096MB hit_rate=99.99% evicted=0       ← 더 늘려도 효과 미미

# → 워킹 셋이 ~1GB 정도. 1024MB가 적정.
```

### 실험 4: 시계열 모니터링 (Prometheus + Grafana)

```yaml
# prometheus.yml — 6 레이어 시계열 수집
scrape_configs:
  - job_name: 'node-exporter'           # OS (Page Cache 포함)
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'mysqld-exporter'          # MySQL
    static_configs:
      - targets: ['localhost:9104']

  - job_name: 'redis-exporter'           # Redis
    static_configs:
      - targets: ['localhost:9121']

  - job_name: 'nginx'                    # HTTP (status module)
    static_configs:
      - targets: ['localhost:9113']

  - job_name: 'app-custom'               # 앱 메트릭 (useMemo 히트 추적)
    static_configs:
      - targets: ['localhost:9200']
```

```promql
# Grafana 대시보드의 PromQL 예
# Redis hit rate
rate(redis_keyspace_hits_total[5m]) / 
  (rate(redis_keyspace_hits_total[5m]) + rate(redis_keyspace_misses_total[5m]))

# MySQL BP hit rate
1 - (rate(mysql_global_status_innodb_buffer_pool_reads[5m]) / 
     rate(mysql_global_status_innodb_buffer_pool_read_requests[5m]))

# OS Page Cache 효율
rate(node_vmstat_pgfault[5m]) - rate(node_vmstat_pgmajfault[5m])

# 종합 비교 그래프
# 6 레이어의 hit_rate를 한 그래프에 겹쳐 그리면
# → 어느 층이 워킹 셋 절벽에 가까운지 시각화
```

---

## 📊 측정 — 종합 표

### 6레이어의 명령어 + 출력 + 해석 한 표

```
| 레이어  | 명령어                              | hit_rate 어디서 보나                | 권장 알람 임계         |
|--------|------------------------------------|--------------------------------------|----------------------|
| CPU L1 | perf stat                           | (1 - misses/loads) × 100            | <90% L1 / <80% L3   |
| OS PC  | /proc/vmstat                        | 1 - pgmajfault/pgfault              | major > 1%           |
| BP     | SHOW ENGINE INNODB STATUS           | "Buffer pool hit rate X / 1000"     | <995/1000            |
| Redis  | INFO stats                          | hits / (hits + misses)              | <95% / evicted>0     |
| CDN    | X-Cache header / dashboard           | (HITs in sample) / total            | <80%                 |
| Browser| DevTools Network filter             | "from cache" 비율                    | -                    |
| V8 IC  | --trace-ic                          | mono / (mono+poly+mega)             | mega > 5%            |
```

### 한 시스템의 *동시* 측정 결과 (예시)

```
관찰 시각: 2026-06-06 12:34:00 KST
워크로드: 1000 req/s, 5분간

레이어         | 도달 트래픽 | hit rate  | eviction/s | avg latency  | 평가
─────────────────────────────────────────────────────────────────────
CPU L1        | (인스트럭션) | 93.8%    | -          | 1.2 ns       | OK
CPU L3        | -           | 95.0%    | -          | 13 ns        | OK
OS Page Cache | 1000/s      | 99.99%   | -          | 100 ns       | OK
DB BP         | 50/s        | 99.8%    | 0.2/s      | 50 µs        | OK
Redis         | 50/s        | 99.5%    | 0          | 500 µs       | OK
CDN edge      | 200/s       | 85.0%    | 0          | 15 ms        | 약간 낮음
Browser cache | -           | ~60%     | -          | (전역 0ms)    | OK

전체 응답 시간 분포:
  p50:  18 ms   (CDN hit)
  p90:  120 ms  (Origin app까지)
  p99:  280 ms  (DB miss)
  p99.9: 1.2 s  (cold start of something)

평가:
  - CPU/OS/DB/Redis 모두 양호
  - CDN 85% → 90% 개선 여지
  - p99.9의 1.2초 출처 추적 필요 (어느 캐시의 cold path인지)
```

### 측정의 시간적 변동 — 24시간 그래프

```
새벽 0~3시 (조용한 시간):
  Redis hit: 99.95%, evictions: 0
  BP hit: 99.99%
  CDN hit: 95%
  → 모든 캐시가 *완전* 워킹 셋 위

오전 9시 (출근 트래픽):
  Redis hit: 99.5%, evictions: 50/s
  BP hit: 99.5%
  CDN hit: 88%
  → 워킹 셋이 커지는 중

점심 12~13시 (피크):
  Redis hit: 98.0%, evictions: 500/s
  BP hit: 99.0%
  CDN hit: 80%
  → 절벽 가까이

배포 직후 (예시):
  Redis hit: 30% → 70% (워밍업 5분)
  BP hit: 50% → 99% (워밍업 10분)
  CDN hit: 즉시 0% → 분 단위 회복
  → cold start 비용

→ 한 그래프로 "지금 어디에 문제가 있는가"를 즉시 파악
```

---

## 🤔 트레이드오프

```
지속 측정 (Prometheus 기반):
  ✅ 시계열로 트렌드 파악
  ✅ 알람으로 사고 사전 감지
  ✅ A/B 비교 가능 (배포 전후)
  ❌ 인프라 비용 (Prometheus + Grafana + 디스크)
  ❌ 라벨 카디널리티 폭주 위험
  ❌ exporter 자체의 부하

ad-hoc 측정 (perf, INFO):
  ✅ 즉시 결과
  ✅ 비용 없음
  ✅ 깊은 디버깅에 적합
  ❌ 사람이 직접 명령어 실행
  ❌ 트렌드 못 봄
  ❌ 알람 불가

샘플링 vs 전체 측정:
  - perf: 보통 100Hz 샘플링 → 통계적 추정
  - Redis INFO: 누적 카운터, 정확
  - CDN: 보통 1% 샘플링 (요금 절약)
  - 트레이드: 정확도 vs 측정 비용

오버헤드:
  perf stat 자체: ~1-3% CPU
  Redis INFO 매 초: 무시 가능
  X-Cache 헤더: 0 비용
  Chrome DevTools: 페이지 렌더링 약간 느림
  --trace-ic: 매우 무거움 (개발용만)

권장 조합:
  실시간 운영: Prometheus + Grafana (6 레이어 exporter)
  사고 디버깅: ad-hoc 명령어 (perf, INFO, X-Cache)
  성능 튜닝: A/B로 사이즈 변경하며 측정
```

---

## 📌 핵심 정리

```
공통 지표 4가지
  hit_rate, miss_rate, eviction_rate, avg_latency
  + 부수: capacity, write_rate, churn
  → 모든 레이어에서 같은 이름의 지표를 측정

각 레이어의 명령어
  CPU       : perf stat -e L1/LLC
  OS        : /proc/vmstat, vmstat
  MySQL BP  : SHOW ENGINE INNODB STATUS
  Redis     : INFO stats, INFO memory
  CDN/HTTP  : X-Cache 헤더, Age, CDN 대시보드
  Browser   : DevTools Network (from cache)
  V8 IC     : node --trace-ic

같은 워크로드, 6 도구 동시 관찰
  → 6 레이어 각각의 히트율을 동시 측정
  → "어느 층이 절벽에 가까운가" 즉시 가시화

부수 지표를 같이 봐야 안전
  hit rate 99%인데 eviction 폭증 → 절벽 직전
  hit rate 99%인데 capacity 99% → 곧 폭발
  hit rate 99%인데 p99 폭증 → hot key 경합

시간 차원
  실시간 (1초): 알람용
  분/시간: 트렌드, 워킹 셋 변동
  배포 전/후: A/B 비교
  배포 후 워밍업: cold start 진입 비용

측정의 정량 효과
  사이즈 변경에 따른 히트율 곡선 → 절벽 위치 식별
  히트율 1% 향상 → 아래층 부하 자릿수 감소
  히트율 1% 저하 → 아래층 부하 자릿수 증가
  → 측정 없이는 자릿수 단위 변화를 *놓친다*

도구 통일의 가치
  6 레이어에 6 도구 → 같은 한 화면에 띄우면
  *시스템 전체 캐시 효과*를 한눈에 보는 메타-도구가 됨

다음 챕터 예고
  05 → "느린 저장소 앞의 작은 빠른 저장소" — 모든 캐시의 한 줄 그림
  → 6 레이어, 4 문제(지역성/축출/쓰기/무효화) 격자에 다시 매핑
  → Ch3-7로 이어지는 다리
```

---

## 🤔 생각해볼 문제

**Q1.** 운영 중 시스템에서 Redis `INFO stats`를 보니 `keyspace_hits/keyspace_misses = 99.5%`로 양호한데, 사용자는 응답이 느리다고 한다. *어떤 부수 지표*를 봐야 하며, 어떤 시나리오에서 hit rate가 높으면서도 사용자 체감이 나쁠 수 있는가?

**Q2.** 같은 워크로드(1000 req/s)를 *6 레이어*에서 동시 측정했을 때, perf가 보고하는 "L1 hit rate"와 Redis가 보고하는 "keyspace hit rate"가 본질적으로 다른 두 가지가 있다. 그 둘은 무엇이고, 비교 분석에 어떻게 영향을 주는가?

**Q3.** "캐시 hit rate를 99% 이상으로 유지하라"는 회사 OKR이 있다. 이 OKR이 *역설적으로 해로울 수 있는* 시나리오 두 가지를 들고, 대신 어떤 지표를 *함께* OKR에 넣어야 건강한가?

> 💡 **해설**
>
> **Q1.** 봐야 할 부수 지표: (1) `evicted_keys` — 0이 아니면 워킹 셋이 maxmemory 근접, 축출이 잦아 hot key가 매번 다시 만들어짐. (2) `instantaneous_ops_per_sec`와 클라이언트 connection 수 — Redis가 단일 스레드라 ops가 한계에 도달하면 *큐잉 지연*. (3) `LATENCY LATEST` — 스파이크 측정. (4) `mem_fragmentation_ratio` — 1.5 이상이면 메모리 단편화로 성능 저하. (5) `slowlog get` — 느린 명령 직접 확인. (6) `INFO memory`의 `used_memory_rss` vs `used_memory` — 큰 차이는 단편화. 시나리오 예: (a) hit rate 99.5%지만 hot key 한 개가 초당 5만 GET 받음 → Redis 단일 스레드 한계로 *큐잉 지연*이 평균 500µs → 50ms로 증가. hit rate는 양호하지만 *서빙 속도*가 나쁨. (b) hit rate 99.5%지만 *큰 값* (10MB 캐시) 반환이 빈번 → 네트워크 대역폭 한계로 응답 지연. (c) Redis와 앱 서버 사이의 *네트워크 마이크로버스트* — RTT가 평소 500µs였는데 가끔 50ms 스파이크. (d) AOF/RDB persistence가 fork 시 멈춤 → 일시적 지연 폭증. (e) `evicted_keys > 0`이라 일부 hot key가 다시 로딩되며 그동안 thundering herd. 답은 "hit rate는 충분조건이 아니라 *필요조건의 하나*"라는 점.
>
> **Q2.** 두 가지 본질적 차이: (a) *단위(unit)*가 다르다. perf의 L1 hit rate는 *캐시라인(64 bytes) 단위*의 메모리 액세스를 카운트한다. 한 함수 호출이 수십~수백 캐시라인 액세스를 발생시킨다. Redis의 hit rate는 *키(=클라이언트 GET 호출) 단위*다. 한 GET 호출은 보통 한 hit/miss. 따라서 perf는 *훨씬 큰 카운트*를 다루고, 한 사용자 액션이 perf에서는 1000번 측정되고 Redis에서는 1번 측정된다. (b) *측정 모드*가 다르다. perf는 *PMU(Performance Monitoring Unit) 하드웨어 카운터*에서 직접 읽으며 보통 *샘플링*(예: 100Hz, 1만 사이클에 한 번)으로 통계 추정. Redis는 *코드 내 카운터*를 매 명령마다 atomic increment해서 *정확히* 누적. 비교 분석 영향: (1) perf 수치는 ±몇% 오차 있음, Redis는 정확. 따라서 perf로 90%인 게 88%일 수 있고 92%일 수 있다. (2) 한 사용자 요청의 L1 hit rate 90%는 *수백 라인 액세스의 평균*이고, Redis hit rate 90%는 *그 요청이 캐시로 해결될 확률*이다 — 의미가 다르다. (3) 트래픽 비교 — Redis가 1000 ops/s일 때 같은 시간 perf는 1000억+ instruction count일 수 있다. *대시보드에서 한 화면에 넣을 때는 정규화 필수* — "초당 hit 수"가 아닌 "hit 비율"로 통일해야 비교 가능.
>
> **Q3.** 역설 시나리오: (1) *bloom filter나 negative caching이 hit rate를 인위적으로 부풀린다* — "없는 데이터의 'null' 캐싱"이 hit으로 카운트되면 hit rate 99%지만 *유의미한 데이터의 hit rate*는 50%일 수도. OKR을 99% 유지하려고 negative caching을 과도하게 사용 → 메모리 낭비 + 일관성 사고. (2) *TTL을 매우 길게 설정해 stale 데이터로 hit rate 유지* — 가격 정보가 stale인데도 hit으로 카운트. 사용자는 잘못된 가격을 봄. OKR은 만족, 사용자는 화남. (3) *워킹 셋이 작은 *읽기 일색* 워크로드만 측정* — 쓰기 트래픽이 들어오면 hit rate가 자연히 떨어지는데, 쓰기를 *intentionally* 우회하거나 별도 시스템으로 보내 OKR 수치만 지킴. (4) *캐시 capacity를 거대하게 설정* — 사용 안 하는 데이터까지 다 채우면 hit rate는 높지만 비용 폭주. 함께 넣어야 하는 지표: (a) *데이터의 staleness 분포* — 95th percentile age, max age. 너무 오래된 데이터를 hit로 세지 말 것. (b) *p99/p99.9 latency* — hit rate 99%여도 p99가 폭증하면 의미 없음. (c) *eviction rate + capacity utilization* — 워킹 셋이 fit하는지 신호. (d) *cache cost* — 인프라 비용 ($ per req). (e) *사용자 perceived latency* (LCP, TTFB) — 진짜 KPI. 올바른 OKR: "Cache hit rate ≥ 95% AND p99 latency ≤ 50ms AND staleness p99 ≤ 60초 AND infra cost ≤ $X". *지표 한 줄만 정하면 항상 우회된다*는 Goodhart's law를 캐시 OKR에서 매번 마주친다.

---

<div align="center">

**[⬅️ 이전: 계층 간 재귀 캐싱](./03-recursive-caching.md)** | **[다음: 같은 그림 ➡️](./05-same-picture.md)**

</div>
