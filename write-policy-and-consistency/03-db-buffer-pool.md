# DB Buffer Pool — write-back + WAL + 체크포인트로 ACID를 짓다

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- InnoDB Buffer Pool은 *어떻게* write-back인데 ACID의 D(urability)를 보장하는가?
- WAL(Write-Ahead Log) = redo log의 본질은 무엇인가? "쓰기 전에 로그를 먼저" 한 줄이 왜 DB의 일생을 결정하는가?
- `innodb_flush_log_at_trx_commit`의 0/1/2가 의미하는 것이 정확히 무엇인가? 처리량 차이가 왜 100배 이상 나는가?
- 체크포인트(checkpoint)는 정확히 어떤 동작이며, 왜 *주기적*이 아니라 *fuzzy*해야 하는가?
- PostgreSQL의 shared_buffers + WAL은 InnoDB와 어떻게 같고 어떻게 다른가?

---

## 🔍 왜 이게 존재하는가

### 문제: 디스크는 느리다, 트랜잭션은 영속해야 한다

```
디스크의 현실 (2024년):
  NVMe SSD: ~100 μs / IO, ~1M IOPS
  SATA SSD: ~300 μs / IO, ~100K IOPS
  HDD     : ~10 ms / IO, ~100 IOPS

InnoDB 페이지 크기: 16 KB
  → 한 페이지 read/write = 1 IO

만약 매 트랜잭션마다 변경 페이지를 *그 자리에서* 디스크에 쓴다면:
  - HDD: 초당 ~100 트랜잭션
  - SSD: 초당 ~10K 트랜잭션 (그것도 작은 트랜잭션 가정)
  - 페이지 16KB인데 변경된 건 100B라도 16KB 전체를 써야 함
  → 비효율 × 영속성 비용
```

### 두 가지 모순을 동시에 풀기

```
요구사항:
  [A] 쓰기 처리량이 디스크 IO 한계에 묶이지 않아야 함 (성능)
  [B] commit된 트랜잭션은 크래시에도 살아남아야 함 (D, durability)

[A]만 위해서라면: write-back (메모리에만 쓰기) — 빠름
[B]만 위해서라면: write-through (디스크에 즉시) — 안전

두 마리 토끼 잡는 방법:
  Buffer Pool은 write-back (메모리 캐시)
  대신 redo log를 *순차 쓰기*로 작고 빠르게 디스크에 (= WAL)
  
  핵심 통찰:
  - "변경된 페이지를 쓰는 것" (16KB 랜덤 IO)
  - vs "변경 내역을 로그에 쓰는 것" (수십 B 순차 IO)
  
  같은 정보지만 후자가 100배 이상 빠르고 작다.
  commit 시점에 후자만 보장하면 D가 보장된다.
  페이지는 *언젠가* 디스크에 반영하면 된다 (= 체크포인트).
```

---

## 😱 잘못된 이해

### Before: "commit이 끝나면 데이터는 디스크에 있다"

```sql
-- ❌ 잘못된 이해
START TRANSACTION;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
-- "이 시점에 accounts 페이지가 디스크에 쓰여 있을 것"

-- ✅ 실제:
-- COMMIT 시점에 디스크에 쓰인 것은 *redo log* (수십 바이트).
-- accounts 페이지(16KB) 자체는 Buffer Pool에서 dirty 상태일 뿐.
-- 페이지가 실제 디스크에 반영되는 시점:
--   [a] dirty page가 LRU에서 축출될 때
--   [b] 체크포인트가 도래할 때
--   [c] 페이지 클리너 스레드가 처리할 때
-- 그 사이에 크래시가 나도 redo log를 재적용해 복원하므로 안전.
```

### Before: "fsync는 한 번이면 끝"

```c
// ❌ 잘못된 이해
// write(fd, data, len);
// fsync(fd);  // "이걸로 디스크 보장 끝"

// ✅ 실제:
// write 후 fsync는 *디스크 캐시 비우기* 호출이지만
// 디스크 자체의 write cache(DRAM-backed, ~16~64MB)에 들어갔을 수 있다.
// 진짜 영속을 원하면:
//   [1] OS 페이지 캐시 → 디스크 (fsync)
//   [2] 디스크 컨트롤러 캐시 → NAND/플래터 (FUA, write-through 모드)
//   [3] 디스크 자체 power-loss protection
// 엔터프라이즈 SSD는 supercapacitor로 [2]를 보장.
// 컨슈머 SSD는 안 보장 — fsync 후에도 데이터 손실 가능.
```

### Before: "WAL은 그냥 로그 파일"

```sql
-- ❌ 잘못된 이해
-- "WAL은 트랜잭션 로그를 텍스트로 적는 거 아닌가?"

-- ✅ 실제:
-- WAL = Write-Ahead Log
-- 핵심은 "Ahead" — *페이지 쓰기 *전에* 변경 의도를 먼저 기록*
-- 순서:
--   [1] 메모리에서 페이지 수정 + dirty 표시
--   [2] redo log buffer에 변경 내역 append
--   [3] COMMIT 호출
--   [4] redo log buffer → redo log 파일에 fsync (이 시점이 영속 보장)
--   [5] 응답 반환
--   ...
--   [N] 한참 뒤, 체크포인트 또는 페이지 클리너가 페이지 자체를 디스크에 반영
--
-- 즉 WAL은 "페이지 쓰기를 미루기 위한 안전망".
-- 단순한 로그가 아니라 *recovery의 진실 소스*.
```

---

## ✨ 올바른 이해와 패턴

### Buffer Pool의 본체

```
InnoDB Buffer Pool 구조:

  ┌─────────────────────────────────────────────────┐
  │  Buffer Pool (default 128MB ~ GB 단위)            │
  │  ┌────────────────────────────────────────────┐  │
  │  │  16KB page slots × N개                     │  │
  │  │                                            │  │
  │  │  ┌────────┐  ┌────────┐  ┌────────┐         │  │
  │  │  │ Page A  │  │ Page B │  │ Page C │ ...   │  │
  │  │  │ dirty=0│  │ dirty=1│  │ dirty=0│         │  │
  │  │  │ LSN=...│  │ LSN=...│  │ LSN=...│         │  │
  │  │  └────────┘  └────────┘  └────────┘         │  │
  │  └────────────────────────────────────────────┘  │
  │                                                  │
  │  ┌──────────────┐  ┌───────────────────────┐    │
  │  │ LRU 리스트    │  │ Flush 리스트(dirty 페이지)│    │
  │  │ (young+old)  │  │ (LSN 순서)             │    │
  │  └──────────────┘  └───────────────────────┘    │
  └─────────────────────────────────────────────────┘

각 페이지 메타데이터:
  - page_id (테이블스페이스 + 페이지 번호)
  - dirty bit (변경 여부)
  - LSN (Log Sequence Number) = 이 페이지에 적용된 가장 최근 redo log 위치
  - 잠금 (latch)
  - LRU position
```

### Write-Ahead Logging (WAL) 흐름

```
트랜잭션 처리 흐름:

  [client] ──BEGIN──▶ [InnoDB]
  
  UPDATE t SET x=1 WHERE id=42;
  
  ┌──────────────────────────────────────────┐
  │ 1. Buffer Pool에서 페이지 가져오기 (miss면 │
  │    디스크에서 read — 한 번만)              │
  │ 2. 페이지 내 행 수정 (메모리)              │
  │ 3. dirty bit = 1, page LSN 갱신          │
  │ 4. redo log buffer에 변경 기록            │
  │    (page_id, before/after, LSN)         │
  └──────────────────────────────────────────┘
  
  COMMIT;
  
  ┌──────────────────────────────────────────┐
  │ 5. redo log buffer → log file에 flush    │
  │    (innodb_flush_log_at_trx_commit=1일 때│
  │     매 commit에 fsync)                  │
  │ 6. 클라이언트에 OK 응답                    │
  └──────────────────────────────────────────┘
  
  ★ 이 시점에 페이지(16KB)는 *아직 디스크에 없음*
  ★ 그러나 redo log(수십 B)는 디스크에 있음 → D 보장
  
  ────── 한참 뒤 ──────
  
  [페이지 클리너 스레드 or 체크포인트]
  
  ┌──────────────────────────────────────────┐
  │ 7. Flush 리스트에서 오래된 dirty 페이지 선택│
  │ 8. 16KB 페이지를 디스크에 쓰기             │
  │ 9. dirty bit = 0                        │
  │ 10. 체크포인트 LSN 갱신                   │
  └──────────────────────────────────────────┘
```

### "Ahead"의 정확한 의미

```
WAL의 두 가지 ordering 보장:

  [Rule 1] 페이지 P를 디스크에 쓰기 전에,
           P에 적용된 *모든 redo log 레코드*가 먼저 디스크에 있어야 한다.
           = log LSN ≥ page LSN

  [Rule 2] COMMIT을 클라이언트에게 ACK하기 전에,
           해당 트랜잭션의 모든 redo log가 디스크에 있어야 한다.

Rule 1: 크래시 후 redo log를 재적용해 페이지를 복원 가능
Rule 2: COMMIT된 트랜잭션은 절대 사라지지 않음 (D)

순서가 뒤바뀌면:
  Rule 1 위반 → 페이지가 절반만 쓰인 채 크래시 → 복원 불가능
  Rule 2 위반 → COMMIT ack 후 크래시 → 트랜잭션 손실 (D 위반)
```

### 체크포인트 — "지금까지 페이지가 디스크에 있다는 기준점"

```
체크포인트 LSN의 의미:
  "이 LSN 이전의 모든 변경은 디스크 페이지에 반영되어 있다"
  = 그 LSN 이전의 redo log는 더 이상 필요 없다 (재활용 가능)

복구 시:
  [1] 체크포인트 LSN부터 시작
  [2] 그 이후의 redo log를 모두 재적용 (redo)
  [3] 미커밋 트랜잭션 롤백 (undo)
  [4] 정상 서비스 재개

체크포인트가 잦으면:
  - 복구 시간 짧음
  - 평시 IO 부담 큼 (dirty 페이지 자주 flush)

체크포인트가 드물면:
  - 평시 빠름
  - 복구 시간 김 (재적용할 log 많음)
  - redo log 공간 부족 시 강제 체크포인트 → 응답 정지(stall)

→ Fuzzy checkpoint: *작업 분산* — 체크포인터가 매 순간 조금씩 진행
   (Sharp checkpoint = "그 순간 모든 dirty 페이지 flush" → 응답 정지)
```

---

## 🔬 레이어 가로지르기

### CPU 캐시 ↔ InnoDB Buffer Pool 동형성

```
┌────────────────┬──────────────────────┬──────────────────────────┐
│ 개념            │ CPU 캐시              │ InnoDB Buffer Pool       │
├────────────────┼──────────────────────┼──────────────────────────┤
│ 단위            │ 라인 64 B             │ 페이지 16 KB              │
│ 쓰기 정책        │ write-back            │ write-back               │
│ dirty 표시      │ MESI의 M 상태          │ dirty bit per page       │
│ flush 시점       │ 라인 축출 시           │ 체크포인트 / LRU 축출 / cleaner│
│ 일관성 보조      │ MESI broadcast         │ WAL (redo log)           │
│ 영속 보장        │ 없음 (DRAM은 휘발성)    │ fsync on commit          │
│ 다른 사본 동기   │ snoop → invalidate    │ MVCC + 페이지 잠금          │
└────────────────┴──────────────────────┴──────────────────────────┘

차이의 핵심:
  CPU는 *멀티코어 일관성*이 주 문제 → MESI
  DB는 *영속성*이 주 문제 → WAL
  
  공통: write-back을 채택하고 보조 메커니즘으로 약한 부분 보강
```

### Linux Page Cache ↔ InnoDB Buffer Pool

```
Linux Page Cache:
  - OS가 관리하는 페이지 캐시 (4KB)
  - write-back + vm.dirty_ratio threshold
  - fsync로 강제 flush
  - 단점: DB가 캐시 정책을 *제어 못 함*

InnoDB:
  - 자기만의 Buffer Pool 가짐
  - O_DIRECT로 페이지 캐시 *우회* (이중 캐싱 방지)
  - 이유: DB가 더 잘 안다 — 어느 페이지가 핫한지, 언제 flush할지
  - "We know better than the OS" 원칙

PostgreSQL:
  - shared_buffers + OS page cache *둘 다* 사용
  - O_DIRECT 안 씀
  - 단순 + OS 캐시도 활용 (RAM에 두 번 들어갈 수도)
  - 단점: 캐시 정책을 OS가 결정
```

### 6레이어 write 정책 비교 (이 챕터 기준 갱신)

```
                   write 정책          영속 보조           단위
─────────────────────────────────────────────────────────────────
CPU L1            write-back          MESI (휘발성)        64 B
Page Cache        write-back          fsync               4 KB
InnoDB BP         write-back          WAL + checkpoint    16 KB  ★
Redis             memory              AOF + RDB           가변
HTTP/CDN          write-around        Cache-Control       URL
useMemo           N/A                 deps                deps
```

---

## 💻 실험으로 확인하기

### 실험 1: innodb_flush_log_at_trx_commit 비교

```ini
# my.cnf 옵션
[mysqld]
innodb_buffer_pool_size = 1G

# 핵심 옵션
innodb_flush_log_at_trx_commit = 1   # 0/1/2 (테스트별 변경)
innodb_flush_method = O_DIRECT       # OS page cache 우회
sync_binlog = 1                      # binlog도 매 commit fsync
```

```bash
# sysbench로 OLTP 측정
$ sysbench oltp_write_only \
    --mysql-host=127.0.0.1 \
    --mysql-user=root \
    --mysql-password=root \
    --tables=10 --table-size=100000 \
    --threads=8 --time=60 run

# 결과 (M1 Pro, NVMe SSD)
#
# innodb_flush_log_at_trx_commit = 1 (안전, 매 commit fsync)
#   TPS: ~1,500
#   p99 latency: 15 ms
#
# innodb_flush_log_at_trx_commit = 2 (commit마다 write, 1초마다 fsync)
#   TPS: ~8,000
#   p99 latency: 3 ms
#   위험: OS 크래시 시 최대 1초 손실 (MySQL 크래시는 안전)
#
# innodb_flush_log_at_trx_commit = 0 (1초마다 write + fsync)
#   TPS: ~12,000
#   p99 latency: 2 ms
#   위험: MySQL 크래시 시 최대 1초 손실

# → 100배까지 차이 가능. fsync 비용이 OLTP TPS의 본질.
```

### 실험 2: dirty 페이지 관찰

```sql
-- dirty 페이지 수 확인
SHOW ENGINE INNODB STATUS\G

-- 출력 일부:
-- BUFFER POOL AND MEMORY
-- ----------------------
-- Total large memory allocated 137363456
-- Database pages     7892
-- Old database pages 2901
-- Modified db pages  1245     ← dirty 페이지 수
-- Pending reads      0
-- Pending writes: LRU 0, flush list 5, single page 0

-- 또는 INFORMATION_SCHEMA에서
SELECT 
    POOL_ID,
    POOL_SIZE,
    DATABASE_PAGES,
    MODIFIED_DATABASE_PAGES,
    PAGES_MADE_YOUNG,
    PAGES_NOT_MADE_YOUNG
FROM information_schema.INNODB_BUFFER_POOL_STATS;

-- 페이지 클리너 활동
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_flushed';
SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_pages_dirty';
```

### 실험 3: redo log fsync 빈도 측정

```bash
# strace로 fsync 호출 카운트
$ strace -e fsync,fdatasync -c -p $(pgrep mysqld) sleep 30

# 트래픽이 있는 동안 30초 측정
# 출력 예 (commit=1):
#   fsync     45230 calls   30.000s   ~1500/sec
# 
# 출력 예 (commit=2):
#   fsync       30 calls    30.000s   ~1/sec (1초마다 1회)
#
# → 100배 정도 빈도 차이가 100배 TPS 차이로 직결
```

### 실험 4: PostgreSQL과 비교

```ini
# postgresql.conf
shared_buffers = 1GB
synchronous_commit = on              # InnoDB의 commit=1 등가
wal_sync_method = fsync              # 또는 fdatasync, open_datasync
checkpoint_timeout = 5min
max_wal_size = 1GB
checkpoint_completion_target = 0.9   # fuzzy checkpoint
```

```sql
-- dirty buffer 관찰 (확장 필요)
CREATE EXTENSION pg_buffercache;

SELECT 
    count(*) as total,
    count(*) FILTER (WHERE isdirty) as dirty,
    pg_size_pretty(count(*) * 8192) as total_size
FROM pg_buffercache;

-- 체크포인트 통계
SELECT * FROM pg_stat_bgwriter;
-- checkpoints_timed | checkpoints_req | checkpoint_write_time | ...
-- → timed 비율이 높을수록 안정적, req 비율이 높으면 부하 초과
```

---

## 📊 측정

### fsync 시간이 지배한다

```
환경: NVMe SSD, MySQL 8.0, sysbench oltp_write_only

innodb_flush_log_at_trx_commit  TPS         p50    p99    fsync/sec
─────────────────────────────────────────────────────────────────
0 (1초마다 group)                  12,000    1ms    2ms    1
1 (매 commit, 안전)                  1,500    5ms   15ms    ~1500
2 (매 commit write + 1초 fsync)     8,000    2ms    3ms    1

추가 옵션:
+ innodb_flush_method=O_DIRECT       ↑ 10~20% (이중 캐싱 제거)
+ innodb_log_file_size=2G            ↑ 5% (체크포인트 덜 자주)
+ innodb_io_capacity=10000           ↑ 5% (페이지 클리너 적극적)
+ sync_binlog=0                       ↑ 30% (binlog fsync 제거, replication 위험)

→ ACID(D)의 비용은 fsync 시간. 모든 튜닝은 fsync를 *언제* 부르는가의 문제.
```

### Buffer Pool 히트율 vs 페이지 IO

```
Buffer Pool 1GB, dataset 10GB:

읽기 워크로드:
  hit ratio: 92%
  10% miss × ~100μs (NVMe) = 평균 ~10μs/read
  → 99% hit이면 1μs/read, 80% hit이면 20μs/read 차이

쓰기 워크로드:
  Buffer Pool에는 항상 hit (allocate되니까)
  중요한 건 *dirty 페이지 누적 속도 vs flush 속도*
  
  쓰기 처리량 > 페이지 클리너 처리량 → dirty 페이지 증가 → 메모리 압박
  → 강제 sync flush → 응답 stall

→ "쓰기 워크로드에서 Buffer Pool 크기는 *dirty 버퍼* 한도가 본질"
```

---

## 🤔 트레이드오프

```
Buffer Pool + WAL (InnoDB 방식):
  ✅ 쓰기 처리량을 디스크 IOPS의 10~100배로 확장
  ✅ ACID의 D를 redo log fsync만으로 보장
  ✅ 같은 페이지의 연속 쓰기를 합침 (write coalescing 효과)
  ✅ 체크포인트로 복구 시간 제어 가능
  ❌ 복잡함 (redo log + undo log + binlog + 체크포인트 4종 로그)
  ❌ fsync 비용이 곧 TPS 상한
  ❌ Buffer Pool 사이즈 튜닝 + dirty ratio 튜닝 필요
  ❌ 페이지 단위(16KB)가 작은 행 쓰기에 비효율 (write amplification)

OS Page Cache 사용 (PostgreSQL 일부 경로):
  ✅ 구현 단순
  ✅ OS가 메모리 관리 — 다른 프로세스와 공유
  ❌ DB의 정책 제어력 약함
  ❌ 이중 캐싱 가능 (shared_buffers + page cache 둘 다 같은 데이터)

write-through (이론, 실제 DB 없음):
  ✅ commit = 페이지 디스크 = 즉시 영속
  ✅ 복구 단순 — redo log 불필요
  ❌ 매 commit이 16KB 디스크 쓰기 → IOPS의 분수 수준 TPS
  ❌ 같은 페이지 연속 commit이 매번 디스크 IO

이런 비용 때문에 *모든 주류 DB는 write-back + WAL*을 채택.
어떤 DB는 LSM-tree로 다른 트레이드오프 (RocksDB 등) — 쓰기는 항상 새 SSTable로,
read amplification 받아들이고 write를 순차로 변환.
```

### `innodb_flush_log_at_trx_commit` 세 값의 의미

```
값  매 commit에 하는 것                            손실 가능 시점
─────────────────────────────────────────────────────────────────
0   log buffer에 append만, 1초마다 write + fsync   MySQL/OS 크래시 시 ~1초
1   log buffer → file write → fsync (ACID 표준)    없음
2   log buffer → file write (OS 캐시까지), 1초 fsync OS 크래시 시 ~1초

선택 기준:
  금융/결제                   → 무조건 1
  세션/카트                   → 2 (성능 + MySQL 크래시는 안전)
  통계/로그                   → 0 (성능 우선)
  
  *법적/규제 요구* 있으면 1 이외 선택지 없음.
```

---

## 📌 핵심 정리

```
InnoDB Buffer Pool = "write-back + WAL"의 교과서적 구현
  쓰기 → 메모리 페이지 갱신 + redo log buffer 기록
  COMMIT → redo log fsync (이 시점에 D 보장)
  페이지 → 한참 뒤 체크포인트/축출/cleaner가 디스크 반영

WAL의 한 줄 본질
  "페이지를 디스크에 쓰기 *전에* 변경 의도를 로그에 먼저 기록"
  = 페이지 쓰기를 *안전하게* 미룰 수 있는 보험

innodb_flush_log_at_trx_commit
  = "어디까지 fsync해야 commit으로 인정할 것인가"
  1 = file fsync 완료까지 (ACID 표준, 느림)
  2 = OS write까지 (MySQL 크래시 안전, OS 크래시 위험, 빠름)
  0 = log buffer까지 (1초마다 group fsync, 가장 빠름, 위험)
  → TPS 100배 차이 가능

체크포인트 = "이 LSN까지는 페이지가 디스크에 있다"
  너무 자주: 평시 IO 부담
  너무 드물: 복구 시간 김 + redo log 공간 부족 시 응답 stall
  → Fuzzy checkpoint로 작업 분산

CPU 캐시와의 동형성
  단위만 다름 (64B vs 16KB)
  write-back + dirty + flush의 구조는 동일
  CPU는 MESI로 일관성, DB는 WAL로 영속성

다음 챕터 예고
  04 → HTTP/CDN의 stale-while-revalidate
       : 같은 비동기 갱신 패턴이 *읽기 쪽*에 어떻게 나타나는가
```

---

## 🤔 생각해볼 문제

**Q1.** WAL이 없는 DB가 *이론적으로* 가능한가? 가능하다면 어떤 트레이드오프를 받아들여야 하는가? (힌트: shadow paging, copy-on-write FS)

**Q2.** `innodb_flush_log_at_trx_commit=2`로 운영 중인 MySQL이 OS 크래시 후 *1초 안에 commit된 트랜잭션 일부가 손실*되었다. 이 데이터로 *어떤 종류의 애플리케이션*은 안전하고 *어떤 애플리케이션은 큰일*인지 분류해보라. 단순한 "안전/불안전"이 아닌 정량적 기준은?

**Q3.** Redis의 AOF appendfsync 옵션(always/everysec/no)은 `innodb_flush_log_at_trx_commit` 1/2/0과 거의 일대일 대응한다. 이게 우연인가 아니면 필연인가? 두 시스템이 *완전히 다른 도메인*인데 왜 같은 세 가지 선택지가 등장하는가?

> 💡 **해설**
>
> **Q1.** 가능하다. (1) Shadow paging: 페이지를 in-place 갱신하지 않고 *새 위치*에 쓴 뒤 commit 시 메타데이터의 페이지 포인터만 atomic하게 바꾼다 — SQLite의 WAL 이전 모드, LMDB가 사용. WAL 불필요 — 새 페이지 자체가 변경된 상태이고, 메타데이터 한 페이지 atomic 갱신이 commit. 트레이드오프: 페이지 복제로 공간 사용 증가, 가비지 컬렉션 필요. (2) Copy-on-write FS (ZFS, btrfs) 위에 DB를 올리면 파일시스템이 shadow paging을 해주므로 *DB 레이어에서 WAL 없이도 atomic commit* 가능. 단 fsync 비용은 어디든 존재. (3) LSM-tree (RocksDB, Cassandra): 쓰기를 *모두* 새 SSTable에 append. 사실 이건 *WAL이 본체*가 된 형태 — 메모리 memtable이 페이지, append-only가 redo log를 겸함. 결국 어떤 형태로든 "변경을 atomic하게 영속화하는 메커니즘"이 필요하다. WAL은 그 중 *제자리 갱신 + 별도 로그*의 형태일 뿐. 트레이드오프는 (a) 공간 효율 vs 쓰기 효율, (b) read amplification vs write amplification, (c) compaction/vacuum 비용. 모든 DB가 어떤 형태로든 "쓰기를 일단 어딘가 안전한 곳에 둔 뒤, 천천히 정리"하는 동일한 패턴을 변주한다.
>
> **Q2.** 안전한 경우: (a) *멱등(idempotent)* 트랜잭션 — 클라이언트가 재시도하면 같은 결과. 예: "user 42의 이메일을 foo@bar로 설정". 손실되어도 재시도로 복원. (b) *외부 source of truth*가 있는 경우 — 예: 결제 게이트웨이 응답을 캐싱한 것이라면, 외부 게이트웨이에 다시 물으면 됨. (c) *통계/카운터의 근사값* 허용 — 1초 손실이 비즈니스 임팩트 미미. 큰일인 경우: (a) *비멱등 누적*: "user 42의 잔액에 +100" 트랜잭션이 클라이언트 응답까지 받았으나 손실 — 재시도하면 +200이 되거나, 재시도 안 하면 손실. (b) *외부 부작용 트리거*: "주문 commit → 배송 이벤트 발행"에서 commit 응답을 받아 배송은 시작되었으나 DB에는 주문 기록 없음 → 데이터 부정합. (c) *법적 책임*: 금융 거래, 의료 기록. 정량 기준: "트랜잭션 손실 1건의 *복구 비용*(인력 시간 × 빈도) > 1년치 100배 TPS의 이득"이면 commit=1로 가야 한다. 트래픽 분포 × 손실 확률 × 건당 비용으로 계산.
>
> **Q3.** 필연이다. 둘 다 같은 본질적 문제를 풀고 있다: "메모리에 쓴 변경을 *언제* 디스크에 영속화할 것인가". 이 문제에는 세 가지 의미 있는 답만 존재한다: (1) *매 변경마다 동기 fsync* — 안전, 가장 느림 (commit=1, appendfsync=always), (2) *매 변경에 write하되 주기적 fsync* — OS 크래시까지 최대 N초 손실, 빠름 (commit=2, appendfsync=everysec), (3) *주기적 write + fsync* — 프로세스 크래시도 N초 손실, 가장 빠름 (commit=0, appendfsync=no). 1/2/3 분기는 "어디서 fsync 경계가 위치하는가"의 분류 — 매 트랜잭션 / 매 write이지만 fsync는 주기 / write 자체도 주기. 같은 결정 트리에 같은 세 가지 답이 등장한다. 이는 fsync의 비용 구조가 시스템 종류와 무관하기 때문이다 — POSIX의 fsync는 어디서 호출하든 같은 비용 모델을 가지며, "안전 vs 처리량"의 트레이드오프 곡선도 같은 형태. 모든 영속성 있는 시스템(DB, KV 스토어, 파일시스템 저널)이 같은 세 점을 거치는 이유. 4문제 프레임에서 보면 "쓰기 정책(write-back)이 일관/영속과 만나는 지점"의 보편적 구조이다.

---

<div align="center">

**[⬅️ 이전: CPU 캐시 쓰기](./02-cpu-write-back.md)** | **[다음: HTTP/CDN — SWR ➡️](./04-http-cdn-swr.md)**

</div>
