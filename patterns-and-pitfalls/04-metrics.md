# 메트릭 — 6레이어를 같은 지표로 동시 관찰하기

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- 캐시의 본질적 지표 4가지(히트율·미스율·축출률·평균 지연)는 왜 *어디서나 같은가*?
- "히트율 99%면 좋다"는 흔한 판단이 왜 *완전히 틀릴 수 있는가*? (latency tail의 함정)
- CPU(perf), DB(InnoDB status), Redis(INFO), CDN(X-Cache 헤더), 앱(Caffeine stats)이 같은 지표를 *어떻게 다르게 노출*하는가?
- 6레이어의 메트릭을 *하나의 대시보드*로 모은다면 어떤 모양이 되는가?
- 캐시 사고는 어떤 *복합 지표 패턴*으로 미리 감지되는가?

---

## 🔍 왜 이게 존재하는가

### 문제: "캐시가 잘 동작하나?"라는 한 줄 질문

```
면접 질문:
  "이 캐시가 효과적으로 동작하고 있는지 어떻게 판단하시겠어요?"

흔한 답: "히트율을 봅니다"
좋은 답: "히트율 + 미스 시 지연 + 축출률 + 응답 지연 분포(p50/p99) 를 봅니다.
         그리고 같은 워크로드를 *상위 레이어*와 *하위 레이어*에서도 같이 봅니다.
         한 레이어의 히트율 99%여도 그 1%의 미스가 모두 *최악의 latency*를 만나면
         사용자 입장에서는 시스템이 느리게 보입니다."
```

### 같은 4가지 지표, 다른 도구

```
모든 캐시에서 본질적으로 같은 4개를 본다:
  ① 히트율 (Hit Ratio)         — hits / (hits + misses)
  ② 미스율 (Miss Ratio)        — 1 - hit ratio (또는 미스 시 latency)
  ③ 축출률 (Eviction Rate)     — 단위 시간당 축출된 항목 수
  ④ 응답 지연 분포              — p50, p95, p99, max

레이어별 도구:
  CPU         : perf (L1/L2/L3 cache misses)
  OS Page Cache: /proc/meminfo, perf, vmstat
  DB BP       : SHOW ENGINE INNODB STATUS, sys.io_global_by_file_by_bytes
  Redis       : INFO stats, INFO memory, MONITOR
  HTTP/CDN    : Nginx log $upstream_cache_status, CDN dashboard X-Cache
  앱          : Caffeine Cache.stats(), Spring Actuator /metrics
  
→ 같은 지표를 *각 레이어가 자기 방언*으로 노출.
→ 통합 대시보드 = 같은 지표 4개를 6 레이어 옆에 나란히
```

### 4문제와의 연결

```
메트릭은 4문제 *진단* 도구이다:
  
  ① 지역성: 히트율이 알려준다 → 낮으면 워크로드/캐시 키 설계 의심
  ② 축출:   축출률이 알려준다 → 높으면 캐시 크기 부족 (working set 초과)
  ③ 쓰기:   set 빈도, dirty key 비율, fsync latency
  ④ 무효화: stale read 비율 (verification 측정), invalidation lag
```

---

## 😱 잘못된 이해 (❌/✅)

### Before: "히트율 99%면 완벽"

```
❌ 흔한 함정
  Redis 히트율 99% 보고 안심
  그런데 사용자 p99 응답 시간이 2초 → 사고

실제:
  99% 히트 (0.5ms) + 1% 미스 (1500ms DB query)
  평균 = 0.99*0.5 + 0.01*1500 = ~15.5ms (괜찮아 보임)
  p99 = 1500ms (사용자가 마주하는 최악)
  
  → 평균만 보면 안 보이는 latency tail
  → "히트율 99%지만 사용자 경험은 형편없음"
```

### Before: "캐시 메모리 사용률만 보면 충분"

```
❌ 잘못
  redis_used_memory_bytes를 보고 "100MB 중 80MB 사용 — 여유 있음"

✅ 실제
  메모리 사용률은 *얼마나 *담겼나*만 알려줌
  중요한 건 *얼마나 자주 hit인가*와 *축출이 얼마나 자주 일어나는가*
  
  사용률 80% + 축출률 1000/s = 메모리는 안 가득 차지만 핫셋이 자주 쫓겨남
  → working set이 메모리보다 크다는 신호
```

### Before: "L1 cache miss는 OS의 문제 — 백엔드 개발자 관심사 아님"

```
❌ 잘못
  perf stat은 시스템 엔지니어용

✅ 실제
  매트릭스 전치 같은 hot loop의 L1 miss → 같은 코드가 10배 느려짐
  *백엔드 직렬화/JSON 처리*도 캐시 친화적 데이터 구조로 2배 가능
  
  L1 miss rate > 10% → 자료구조 의심
  LLC miss rate > 5% → 워킹 셋이 LLC보다 큼 (또는 false sharing)
```

### Before: "Cache-Control 헤더만 잘 설정하면 끝"

```
❌ 잘못
  max-age=3600 잘 박았으니 끝

✅ 실제
  X-Cache 응답 헤더로 *실제* hit 여부 확인 필요
  헤더 잘 박아도 Vary, query string, cookies 등으로 cache key 폭발
  → CDN 입장에선 매 요청이 다른 키 → 히트율 0%
  
  Nginx의 $upstream_cache_status = HIT/MISS/BYPASS/EXPIRED/STALE/UPDATING
  CDN 대시보드의 Cache Coverage 그래프
  → "헤더가 의도대로 동작하나"를 *실측*해야 한다
```

---

## ✨ 올바른 이해와 패턴

### 4가지 본질 지표

```
① 히트율 (Hit Ratio)
   정의: hits / (hits + misses)
   목표: 워크로드에 따라 다름 (정적 자원 99%+, 동적 콘텐츠 60~80%)
   주의: 평균만 보면 latency tail 놓침

② 미스 시 지연 (Miss Latency)
   정의: 캐시 미스 시 원본까지 다녀온 시간
   목표: 가능한 낮게, 분포로 봐야 함 (p50/p99)
   주의: 미스의 *원인*(콜드 미스 vs 축출 미스 vs invalidation 미스)도 분리

③ 축출률 (Eviction Rate)
   정의: 단위 시간당 LRU/LFU에서 쫓겨난 항목 수
   목표: 워킹 셋이 캐시에 맞으면 ~0
         축출이 *지속적으로* 일어나면 캐시 크기 늘리거나 정책 바꿈
   주의: 축출률 ↑ + 히트율 ↓ = 워킹 셋 초과 신호

④ 응답 지연 분포 (Latency Distribution)
   정의: 캐시 응답 시간의 p50, p95, p99, max
   목표: p99가 *사용자가 마주하는 최악* — 이것이 진짜 지표
   주의: 평균/p50만 보면 안 됨
```

### 추가로 봐야 하는 부수 지표

```
- 캐시 메모리 사용률 (used / max)
- 키 개수 (key count)
- 평균 TTL (avg_ttl)
- 캐시 자체의 latency (Redis GET/SET p99)
- 키별 히트 분포 (long tail vs hot keys)
- write throughput, dirty keys (write-back인 경우)
- invalidation lag (이벤트 무효화의 지연)
- staleness (캐시 vs 원본 불일치 비율, 검증 측정)
```

### Latency tail의 진실

```
시나리오 1 — 평균은 좋지만 사용자 경험은 나쁨:
  
  히트 (99%): 0.5ms
  미스 ( 1%): 1500ms (DB 풀 고갈로 느림)
  
  평균: 15.5ms ✓ 좋아 보임
  p50 : 0.5ms ✓
  p95 : 0.5ms ✓
  p99 : 1500ms ✗ ← 1%의 사용자가 1.5초 기다림
  
  사용자 체감 = p99 (또는 p99.9)
  → 평균/p50은 *속이는* 지표가 될 수 있다

시나리오 2 — 한 캐시 레이어 안에서는 안 보이는 사고:
  
  Redis 히트율 99%, p99 = 2ms ✓ 완벽해 보임
  그런데 React useMemo가 의존성 잘못 → 매 렌더링 재계산
  → 브라우저 측 latency 폭발
  → 사용자 마주하는 응답: 3초
  
  → 한 레이어만 보면 못 잡음.
     *전체 스택의 latency budget* 관점 필요.
```

---

## 🔬 레이어 가로지르기

### 6레이어에서 같은 지표를 어떻게 보는가

| 지표 | CPU | OS Page Cache | DB Buffer Pool | Redis | CDN/HTTP | React/앱 |
|------|-----|--------------|---------------|-------|----------|----------|
| **히트율** | `perf stat` L1/LLC | `pgmajfault`/`pgfault` | `SHOW ENGINE INNODB STATUS` Buffer pool hit rate | `INFO stats` keyspace_hits | X-Cache: HIT, `cf-cache-status` | Caffeine `hitRate()` |
| **미스 지연** | LLC miss penalty (~100ns) | major fault (~ms) | disk page read (~ms) | DB fallback (~10ms) | origin fetch (~100ms+) | API call (~수십~수백ms) |
| **축출률** | (관찰 어려움) | `pageoutrun` (kswapd) | `pages_evicted` | `evicted_keys` | (provider 대시보드) | Caffeine `evictionCount()` |
| **지연 분포** | (마이크로벤치) | iostat, blktrace | p99 query latency | `LATENCY HISTORY`, redis-exporter | RUM, browser timing API | React Profiler, Sentry |

### 도구별 명령 정리

```bash
# === CPU ===
perf stat -e \
  L1-dcache-loads,L1-dcache-load-misses,\
  LLC-loads,LLC-load-misses,\
  cache-misses,cache-references \
  ./your-app

# 예 출력:
#   L1-dcache-loads               1,234,567,890
#   L1-dcache-load-misses            12,345,678   (1.00% of all L1-dcache hits)
#   LLC-loads                       123,456,789
#   LLC-load-misses                     123,456   (0.10% of all LL-cache hits)

# === OS Page Cache ===
free -h                  # buff/cache 컬럼
cat /proc/meminfo | grep -E '^(Cached|Buffers|Active|Inactive)'
vmstat 1                 # bi/bo (block in/out), si/so
sar -B 1                 # pgpgin/pgpgout, fault, pgsteal
echo 3 > /proc/sys/vm/drop_caches  # 캐시 비우기 (실험용)

# === DB Buffer Pool (MySQL/InnoDB) ===
SHOW ENGINE INNODB STATUS\G
# BUFFER POOL AND MEMORY 섹션:
#   Buffer pool hit rate 999 / 1000, young-making rate ...
#   Pages read ahead ...
#   Pages evicted from buffer pool ...

SELECT * FROM information_schema.INNODB_BUFFER_POOL_STATS\G
# pool_size, pages_data, pages_dirty, pages_misc
# pages_made_young, pages_not_made_young
# number_pages_read, number_pages_created
# database_pages, free_buffers

# === Redis ===
redis-cli INFO stats
# keyspace_hits, keyspace_misses
# evicted_keys, expired_keys
# total_commands_processed
# instantaneous_ops_per_sec

redis-cli INFO memory
# used_memory, maxmemory, mem_fragmentation_ratio

redis-cli INFO commandstats
# cmdstat_get: calls=1234, usec=12345, usec_per_call=0.01

redis-cli LATENCY HISTORY event
redis-cli --latency-history -i 1   # 실시간 latency

# === Nginx / HTTP ===
# /etc/nginx/nginx.conf log_format:
log_format cache '$remote_addr - $upstream_cache_status [$time_local] '
                  '"$request" $status $body_bytes_sent';

# access log에서 cache status 카운트:
awk '{print $6}' access.log | sort | uniq -c
# 출력:
#   12345 HIT
#    1234 MISS
#     123 EXPIRED
#      12 BYPASS
#       3 UPDATING
# → hit ratio = 12345 / (12345 + 1234) = ~91%

# 응답 헤더로 즉시 확인
curl -I https://example.com/style.css | grep -i 'x-cache\|age\|cf-cache-status'
# X-Cache: HIT
# Age: 1234
# CF-Cache-Status: HIT

# === Chrome DevTools ===
# Network 탭: Size 컬럼이 "(from disk cache)", "(from memory cache)"
# Performance 탭: Network 트랙에서 캐시 응답은 색이 다름

# === V8 Inline Cache ===
node --trace-ic app.js 2>&1 | head -50
# [IC in ...] 형식의 상태 전이 (Mono/Poly/Mega)

# === React useMemo ===
# React DevTools Profiler:
# 컴포넌트별 commit 시간, "Why did this render?"
# useMemo 의존성 변경 빈도
```

---

## 💻 실험으로 확인하기

### 실험 1: perf로 L1 cache miss 측정 (CPU)

```c
// row_vs_col.c — 같은 데이터를 행 우선 / 열 우선으로 접근
#include <stdio.h>
#define N 4096
int arr[N][N];

int main() {
    long sum = 0;
    for (int i = 0; i < N; i++)
        for (int j = 0; j < N; j++)
            sum += arr[i][j];  // 행 우선
    printf("%ld\n", sum);
    return 0;
}

// 컴파일 & 측정
$ gcc -O0 row_vs_col.c -o row
$ perf stat -e cache-references,cache-misses ./row
#   cache-references     12,345,678
#   cache-misses            123,456    (1.0%)

// j 우선으로 바꾸면 (열 우선)
//   for (int j = 0; j < N; j++)
//     for (int i = 0; i < N; i++)
//   cache-misses: ~5,000,000 (40%) — 40배 증가
//   wall time: 2~3배 느려짐
```

### 실험 2: MySQL Buffer Pool 히트율 (DB)

```sql
-- 워크로드: 100만 행 테이블에서 랜덤 1만 row 조회
CREATE TABLE t (id INT PRIMARY KEY, payload VARCHAR(200));
INSERT INTO t SELECT n, REPEAT('x', 200) FROM (
    WITH RECURSIVE cte AS (SELECT 1 AS n UNION ALL SELECT n+1 FROM cte WHERE n < 1000000)
    SELECT n FROM cte
) s;

-- 초기 상태: BP cold
RESTART;  -- 재시작

-- 워크로드 실행 (cli script or stored procedure)
-- (1만 랜덤 ID 조회)

-- 히트율 확인
SHOW ENGINE INNODB STATUS\G
-- 일부 출력:
-- ----------------------
-- BUFFER POOL AND MEMORY
-- ----------------------
-- Total large memory allocated 137363456
-- Buffer pool size   8192
-- Free buffers       4096
-- Database pages     4090
-- Old database pages 1510
-- Modified db pages  0
-- Pages made young 5234, not young 0
-- Pages read 8123, created 0, written 0
-- Buffer pool hit rate 991 / 1000  ← 여기
-- ...

-- BP 크기를 키운 뒤 다시 실험 → 히트율 변화 관찰
SET GLOBAL innodb_buffer_pool_size = 256 * 1024 * 1024;
```

### 실험 3: Redis 메트릭 실시간 (Redis)

```bash
# 실시간 메트릭 polling
watch -n 1 'redis-cli INFO stats | grep -E "hits|misses|evicted|expired"'

# 출력 예:
# keyspace_hits:12345678
# keyspace_misses:123456
# evicted_keys:0
# expired_keys:34567

# 1초 간격 hit/miss 차이로 instantaneous hit ratio 계산
prev_hits=0; prev_misses=0
while true; do
  hits=$(redis-cli INFO stats | awk -F: '/keyspace_hits/{gsub(/\r/,""); print $2}')
  misses=$(redis-cli INFO stats | awk -F: '/keyspace_misses/{gsub(/\r/,""); print $2}')
  dh=$((hits - prev_hits))
  dm=$((misses - prev_misses))
  total=$((dh + dm))
  if [ $total -gt 0 ]; then
    ratio=$(awk "BEGIN{printf \"%.3f\", $dh/$total}")
    echo "$(date +%T)  hits=$dh misses=$dm hit_ratio=$ratio"
  fi
  prev_hits=$hits; prev_misses=$misses
  sleep 1
done

# Latency 히스토그램
redis-cli --latency-history -i 1 -t 30
# 1초 간격으로 30초간 측정
# 출력: min, max, avg, samples
```

### 실험 4: CDN/Nginx 캐시 hit 분석

```bash
# Nginx access log에서 cache 상태 추출
awk '$NF ~ /HIT|MISS|EXPIRED|BYPASS|UPDATING/ {print $NF}' /var/log/nginx/access.log \
  | sort | uniq -c | sort -rn

# 출력 예:
#   125000 HIT
#    12500 MISS
#     1250 EXPIRED
#      125 BYPASS
#       12 UPDATING
# hit ratio = 125000 / 138887 ≈ 90%

# 시간대별 hit ratio 그래프
awk '{
  # 시간:분 추출 + cache 상태
  split($4, t, ":"); 
  key = t[2]":"t[3];
  status = $NF;
  count[key][status]++
} END {
  for (k in count) {
    hit = count[k]["HIT"]+0
    miss = count[k]["MISS"]+0+count[k]["EXPIRED"]+0
    total = hit + miss
    if (total > 0)
      printf "%s  ratio=%.3f  (%d/%d)\n", k, hit/total, hit, total
  }
}' /var/log/nginx/access.log | sort
```

### 실험 5: Caffeine 앱 캐시 stats

```java
import com.github.benmanes.caffeine.cache.*;
import com.github.benmanes.caffeine.cache.stats.CacheStats;

Cache<Long, User> cache = Caffeine.newBuilder()
    .maximumSize(10_000)
    .expireAfterWrite(Duration.ofMinutes(5))
    .recordStats()  // ← 통계 켜기
    .build();

// 사용 후 통계 확인
CacheStats s = cache.stats();
System.out.printf("hitCount=%d missCount=%d hitRate=%.3f%n",
    s.hitCount(), s.missCount(), s.hitRate());
System.out.printf("evictionCount=%d avgLoadPenalty=%.1fns%n",
    s.evictionCount(), s.averageLoadPenalty());

// Spring Actuator로 노출
// application.yml:
//   management.endpoints.web.exposure.include: caches,metrics
// → GET /actuator/metrics/cache.gets?tag=cache:users
//   → COUNT, totalTime
```

### 통합 대시보드 모형 — 6레이어를 한 화면에

```
┌────────────────────────────────────────────────────────────────────┐
│  CACHE OBSERVABILITY — Last 1h                              [LIVE] │
├────────────────────────────────────────────────────────────────────┤
│ Layer            │ HitRate │ MissLat │ Evictions│ p99 lat │ State │
├──────────────────┼─────────┼─────────┼──────────┼─────────┼───────┤
│ ① CPU L1         │  98.2%  │ ~100ns  │   N/A    │   N/A   │   ✅  │
│   CPU LLC        │  92.5%  │ ~30ns   │   N/A    │   N/A   │   ✅  │
│ ② OS Page Cache  │  99.8%  │ ~10ms   │   42/s   │   N/A   │   ✅  │
│ ③ InnoDB BP      │  99.1%  │  5ms    │   12/s   │   8ms   │   ⚠ │ ← young/old churn
│ ④ Redis (cluster)│  94.7%  │ 12ms    │   ↑1.2k/s│  1.2ms  │   ⚠ │ ← evicted 급증
│ ⑤ CDN edge       │  88.3%  │ 145ms   │   N/A    │  180ms  │   ✅  │
│   Origin Shield  │  76.1%  │ 220ms   │   N/A    │  240ms  │   ✅  │
│ ⑥ React useMemo  │  ~73%   │ +30ms   │   ~0     │   N/A   │   ✅  │
├──────────────────┴─────────┴─────────┴──────────┴─────────┴───────┤
│  END-TO-END                                                        │
│  User-visible p50: 22ms        User-visible p99: 480ms             │
│  Stack hit ratio (cumulative): 99.97%                              │
│                                                                    │
│  ALERTS:                                                           │
│  ⚠ Redis evictions ↑ 4.8x — working set 초과 가능성                │
│  ⚠ InnoDB BP young-making rate ↑ — old sublist churn               │
└────────────────────────────────────────────────────────────────────┘
```

---

## 📊 측정

### Prometheus + Grafana로 6레이어 통합

```yaml
# prometheus.yml
scrape_configs:
  - job_name: 'node-exporter'      # OS 메트릭 (page cache, vmstat)
    static_configs: [{targets: ['localhost:9100']}]
  - job_name: 'mysqld-exporter'    # MySQL/InnoDB BP
    static_configs: [{targets: ['localhost:9104']}]
  - job_name: 'redis-exporter'     # Redis INFO 메트릭
    static_configs: [{targets: ['localhost:9121']}]
  - job_name: 'nginx-vts'          # Nginx upstream cache status
    static_configs: [{targets: ['localhost:9913']}]
  - job_name: 'app'                # Caffeine, useMemo 등 앱 캐시
    static_configs: [{targets: ['localhost:8080']}]
```

```promql
# Redis hit ratio
sum(rate(redis_keyspace_hits_total[5m]))
  / (sum(rate(redis_keyspace_hits_total[5m]))
     + sum(rate(redis_keyspace_misses_total[5m])))

# InnoDB buffer pool hit ratio
1 - (rate(mysql_global_status_innodb_buffer_pool_reads[5m])
     / rate(mysql_global_status_innodb_buffer_pool_read_requests[5m]))

# Nginx cache hit ratio
sum(rate(nginx_vts_upstream_cache_total{status="hit"}[5m]))
  / sum(rate(nginx_vts_upstream_cache_total[5m]))

# OS page cache pressure (proxy via major faults)
rate(node_vmstat_pgmajfault[5m])

# Application cache hit ratio (Spring Actuator)
sum(rate(cache_gets_total{result="hit"}[5m]))
  / sum(rate(cache_gets_total[5m]))

# Alert: working set 초과 감지
- alert: RedisEvictionsHigh
  expr: rate(redis_evicted_keys_total[5m]) > 100
  for: 10m
  annotations:
    summary: "Redis 축출률 비정상 — 메모리 부족 또는 working set 초과"
```

### 합성 지표 — Stack Cumulative Hit Ratio

```
정의: 전체 요청 중 *원본까지 가지 않은* 비율
공식: 1 - (origin_requests / total_user_requests)

계산 예:
  사용자 요청: 1,000,000
  CDN miss: 100,000 → origin server로
  origin에서 처리 후 응답: 100,000
  
  CDN hit ratio = 90%
  
  Origin 단:
    Redis hit: 90,000
    Redis miss: 10,000 → DB
    
  Stack cumulative hit ratio 
    = 1 - (요청이 *최종* 원본 DB까지 간 비율)
    = 1 - (10,000 / 1,000,000)
    = 99.0%
  
→ 각 층의 히트율이 *곱셈으로* 작용
→ 한 층만 보면 90%여도 합치면 99%+ 가능
```

### Alert 신호 조합

```
정상 → 사고 전조의 패턴:

[A] Redis 히트율 안정적 (90%+) + 미스 시 DB latency p99 ↑↑
    → DB가 답을 늦게 줌. miss 1%여도 사용자엔 큰 영향
    조치: DB index, slow query, connection pool 점검

[B] Redis 축출률 ↑ + Redis 메모리 사용률 100% + 히트율 ↓
    → working set 초과
    조치: 메모리 늘리거나 정책 변경 (LFU로?)

[C] CDN 히트율 ↓ + origin QPS ↑ + 배포 직후
    → 캐시 키 폭발 (Vary, query string 잘못)
    조치: 캐시 키 정규화

[D] OS major fault ↑ + 디스크 IO ↑
    → page cache 미스가 디스크로
    조치: 메모리 추가 또는 캐시 가능한 쿼리

[E] LLC miss rate ↑ + CPU% 정상이지만 처리량 ↓
    → 캐시 친화적 자료구조 또는 false sharing 의심
    조치: perf로 hot loop 분석
```

---

## 🤔 트레이드오프

```
관측 자체의 비용
  perf: 마이크로 오버헤드 (~%) — production에서 항상 켜기 부담
  Redis INFO stats: 가벼움 (구조화된 카운터)
  CDN 분석: provider 대시보드는 무료, 세부 로그는 비쌈
  React Profiler: 켜면 응답 시간 ↑ (production에선 sampling)

기록의 깊이 vs 비용
  요청별 cache hit/miss를 모두 기록 → 비싼 logs
  카운터만 → 싸지만 분포 못 봄
  히스토그램 (HDR Histogram) → 좋은 절충

Sampling
  100% 추적은 어렵 → 1% sampling으로 분포 추정
  단 p99 추정은 부정확해질 수 있음 (충분한 표본 필요)

Cardinality 폭발
  메트릭 라벨에 user_id, request_id를 넣으면 시리즈 수 폭발
  → Prometheus 메모리 폭발, 비용 ↑
  적절한 추상화: HTTP status code, method, route 정도까지만
```

---

## 📌 핵심 정리

```
4가지 본질 지표 (어디서나 같음)
  ① 히트율 — hits / (hits + misses)
  ② 미스 지연 — 미스 시 원본 다녀온 시간 (분포 중요)
  ③ 축출률 — 단위 시간당 쫓겨난 항목
  ④ 응답 지연 분포 — p50, p95, p99, max

히트율만 보면 안 되는 이유
  Latency tail — 1% 미스가 1500ms면 평균은 좋아 보여도 p99는 사고
  사용자 체감 = p99 (또는 p99.9)
  
도구별 같은 지표 노출 방식
  CPU         : perf stat (L1/LLC misses)
  OS          : /proc/meminfo, vmstat, sar
  DB BP       : SHOW ENGINE INNODB STATUS
  Redis       : INFO stats, INFO memory, LATENCY
  Nginx/HTTP  : $upstream_cache_status, X-Cache 헤더
  CDN         : provider 대시보드, CF-Cache-Status
  앱 (Caffeine): Cache.stats() — hitRate, evictionCount
  React       : DevTools Profiler

통합 대시보드의 가치
  6레이어를 한 화면에 → cumulative hit ratio 계산 가능
  한 레이어 사고가 다른 레이어의 미스율을 어떻게 흔드는지 보임
  Stack 전체의 latency budget 관점

사고 전조 패턴
  Redis 축출률 ↑ + 메모리 100% + 히트율 ↓ → working set 초과
  CDN 히트율 ↓ + origin QPS ↑ → 캐시 키 폭발
  LLC miss ↑ + 처리량 ↓ → 자료구조 또는 false sharing
  Redis 히트율 OK + DB p99 ↑ → 미스 시 DB 사고

관측의 트레이드오프
  perf overhead, log 비용, sampling 정확도, cardinality 폭발
  → "모두 기록"이 아니라 "필요한 것을 잘"
```

---

## 🤔 생각해볼 문제

**Q1.** 한 서비스가 Redis hit ratio 99%로 안정적인데, 사용자 p99 응답 시간이 2초로 사고 알람. 어떤 메트릭 조합을 *순서대로* 봐야 사고의 정체를 파악할 수 있는가? 가능한 원인 시나리오 3가지는?

**Q2.** "캐시 메모리 사용률 80% + 축출률 0/s" 와 "사용률 80% + 축출률 1000/s" — 같은 사용률이지만 본질적으로 다른 상황이다. 각각이 의미하는 바를 *워킹 셋과 메모리의 관계*로 설명하라.

**Q3.** 6레이어의 히트율이 각각 *공식적으로* 80%/90%/95%/95%/90%/70%로 측정됐다. Stack cumulative hit ratio는 어떻게 계산되며, 이 숫자가 "사용자 경험"과 어떤 관계인가? 한 레이어의 히트율 ↑가 *다른 레이어의 히트율을 떨어뜨리는* 시나리오는?

> 💡 **해설**
>
> **Q1.** 순서:
> (1) Redis `LATENCY HISTORY` 또는 `--latency`: Redis 자체가 느려졌나? 자체는 1ms이하라면 Redis는 무죄. 
> (2) Redis miss 시 DB query latency 분포: hit ratio 99%여도 1% 미스가 *어디서* 오는가? 미스율의 절대값(QPS × 1%)은 얼마인가? 
> (3) DB의 connection pool 사용률, slow query log: 미스가 DB에 도달했을 때 DB가 답을 늦게 주는가?
> (4) 앱 서버의 GC pause, thread pool 포화: 미들웨어 단의 latency 누적?
> (5) CDN/네트워크 단: 사용자 ~ 앱 서버 RTT
> 가능한 원인 3가지:
> ① **DB latency 폭증** — 미스 1%가 모두 1500ms걸리는 풀스캔. 평균 15ms, p99 1500ms.
> ② **GC pause** — Redis는 빠른데 앱 서버의 GC stop-the-world 1초 발생. 캐시 히트 응답이라도 그 사이 멈춤.
> ③ **CDN miss로 origin까지** — Redis 히트율은 origin 측의 지표. CDN 히트 못하면 사용자가 origin까지 RTT 1초. CDN 히트율도 봐야 함.
> 핵심: "캐시가 잘 동작한다 ≠ 사용자가 빠르다". 전체 스택의 latency budget을 추적해야 함.
>
> **Q2.** **80% + 축출률 0**: 캐시에 80%만큼 들어있고 *공간 여유*가 있으며, *축출 없이* 데이터가 보존됨. 의미: 워킹 셋이 메모리보다 작거나 같음. 모든 핫 데이터가 들어있고 cold 데이터는 자연 만료. 이상적 상태.
> **80% + 축출률 1000/s**: 사용률은 같지만 매초 1000개가 *쫓겨나며* 새 항목이 *채워짐* (저글링). 의미: 워킹 셋이 메모리보다 큼. 핫 셋이 계속 회전 중. 들어왔다가 다음 미스에 의해 다른 항목이 들어오면 그게 또 쫓겨남 — 결국 *그것도 핫 셋이었을 수도*. 캐시 안의 80%는 *전체 워킹 셋의 80%가 아니라*, 매번 새로 채워진 *최근 80%*다. 히트율도 함께 떨어짐. 처방: 메모리 증설, 정책 변경 (LFU로 자주 쓰는 것 우선 보존), 또는 워킹 셋 축소 (캐시 키 더 정교화).
>
> **Q3.** Stack cumulative hit ratio는 *각 층이 바로 아래 층의 미스를 흡수*하는 누적이다. 한 요청이 6 레이어를 순차적으로 거치면:
> 누적 hit ratio = 1 - ∏(1 - hit_rate_i) ? 아니다. 그건 *모든 층이 같은 요청을 처리*할 때.
> 실제 스택: 사용자 → React → CDN → 앱 → Redis → DB BP → OS → Disk
> 한 요청이 *최종적으로 가장 깊은 곳까지 도달한 비율* = ∏(1 - hit_rate_i)
> 사용자 입장 cumulative miss = 0.20 × 0.10 × 0.05 × 0.05 × 0.10 × 0.30 = 0.0000015 (0.00015%)
> → cumulative hit ratio = 99.99985%
> 이 숫자가 의미하는 바: 모든 사용자 요청 중 *원본 디스크까지 간 비율*. 그러나 latency 관점에선 *어느 층에서 멈췄는가*가 더 중요. CDN hit (10ms) vs Redis hit (50ms) vs DB hit (200ms). 사용자 체감 = 각 층의 hit 시 latency를 weight로.
> 한 레이어 ↑가 다른 레이어 ↓를 만드는 시나리오:
> ① **CDN 히트율 ↑ → Redis는 한가, 그러나 그만큼 *콜드 키*가 쌓여 워밍 부족 → Redis 히트율 ↓** (CDN이 hot path를 흡수하면 Redis는 less-hot만 봄).
> ② **Redis 적중률 ↑ → DB BP는 적게 호출됨 → InnoDB BP의 *워킹 셋이 줄어듦*. 그러나 BP가 cold해진 후 갑작스러운 Redis 캐시 무효화 시 BP까지 cold → DB 폭증** (계층적 캐시의 위험).
> ③ **useMemo 적중률 ↑ → 동일 결과 재사용으로 API 호출 ↓ → CDN/Redis hit 카운터도 ↓** (단순히 *덜 묻는다*는 의미).
> 결론: 캐시 계층은 *독립적이지 않다*. 한 층의 동작이 다른 층의 워크로드를 *모양 바꾼다*. cumulative만 보면 안 되고, *어느 층이 hot path를 흡수하고 있는지*를 알아야 한다.

---

<div align="center">

**[⬅️ 이전: 부정 캐싱](./03-negative-cache.md)** | **[다음: 종합 실험 ➡️](./05-end-to-end.md)**

</div>
