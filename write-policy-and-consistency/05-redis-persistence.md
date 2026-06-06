# Redis 영속성 — RDB(체크포인트)와 AOF(WAL)로 본 메모리 캐시의 쓰기 정책

---

## 🎯 핵심 질문

이 문서를 읽고 나면 다음 질문에 답할 수 있습니다.

- Redis는 "메모리 캐시"라면서 *왜 영속성*이 있는가? 이게 모순이 아닌가?
- RDB 스냅샷과 AOF 로그가 InnoDB의 *체크포인트*와 *redo log*와 어떻게 동형인가?
- `appendfsync always / everysec / no` 세 옵션은 정확히 어떤 결정을 나누는가? InnoDB의 `innodb_flush_log_at_trx_commit`과 어떤 관계인가?
- BGSAVE의 fork(2) + COW(Copy-on-Write)는 어떻게 스냅샷을 *non-blocking*으로 만드는가?
- "Redis가 캐시인가 DB인가"라는 흔한 논쟁의 답은 무엇인가? — 쓰기 정책 관점에서.

---

## 🔍 왜 이게 존재하는가

### 모순처럼 보이는 문제

```
캐시의 정의 = "원본 앞의 빠른 휘발성 저장소"
DB의 정의   = "영속적인 원본 데이터 저장소"

Redis는 어느 쪽인가?
  - "캐시로 쓰세요" 가이드 + DB 앞단 → 캐시
  - INFO persistence + AOF + RDB        → DB
  - SETEX + maxmemory-policy            → 캐시
  - Redis Cluster + replica + persistence → DB

답: 둘 다. *역할이 사용자 선택*.

Redis = "메모리 우선 KV 스토어"
  → 캐시처럼 쓸 수도 있고 (TTL + LRU)
  → DB처럼 쓸 수도 있다 (AOF + RDB + replica)

그래서 영속성은 "옵션"으로 존재.
사용자가 결정: 캐시면 영속성 끔, DB면 켬.
```

### 영속성이 필요한 이유

```
Redis가 *유일한 원본 데이터 저장소*인 경우:
  - 세션 스토어 (사용자 로그인 상태)
  - 큐 (작업 처리 대기열)
  - 카운터 (페이지뷰, 좋아요)
  - 분산 잠금 (Redlock)
  - Pub/Sub 메시지 보관

이런 경우 메모리만 있으면:
  Redis 재시작 → 모든 데이터 소실
  → 사용자 강제 로그아웃, 작업 손실, 카운터 0

따라서 메모리 → 디스크 *쓰기 정책*이 필요.
→ 이는 정확히 Chapter 5의 본체.
```

### 캐시로 쓸 때도 영속성이 의미 있는 이유

```
순수 캐시(DB 앞단)로 쓰는 경우에도:
  - Redis 재시작 시 "콜드 캐시" 상태
  - 모든 키가 miss → DB로 트래픽 폭주 → DB 다운 가능

부분적 영속성(RDB만, AOF 없음):
  마지막 스냅샷부터 일부 복원
  완전 콜드 < RDB 복구 < AOF 풀 복구
  
  → 캐시도 *부팅 시 warm-up* 비용 절감 차원에서 RDB 켜는 게 흔함
```

---

## 😱 잘못된 이해

### Before: "Redis는 메모리니까 데이터 손실은 어쩔 수 없다"

```bash
# ❌ 잘못된 이해
# "Redis 재시작하면 다 날아가는 거 아닌가? 그러니까 캐시로만 써야지."

# ✅ 실제:
# AOF appendfsync=always면 매 명령마다 fsync — InnoDB ACID급 보장.
# 단 처리량이 1/10 ~ 1/50로 줄어든다.
# 보통은 appendfsync=everysec으로 "최대 1초 손실" 절충.
# 진짜 캐시 용도면 영속성 끔 (RDB/AOF 모두 off) — 가장 빠름.
# 즉 Redis의 "영속성"은 *4가지 명확한 옵션* 중 사용자 선택.
```

### Before: "AOF는 그냥 매번 디스크에 쓰는 거 아닌가"

```bash
# ❌ 잘못된 이해
# "AOF는 매 쓰기마다 디스크 직행. 그래서 느리다."

# ✅ 실제:
# AOF에는 3단계가 있다:
#   [1] 명령을 AOF buffer에 append (메모리)
#   [2] AOF buffer → AOF file 커널 write (OS page cache까지)
#   [3] AOF file fsync (디스크까지 보장)
#
# appendfsync=always: 매 명령마다 [2]+[3]
# appendfsync=everysec: [2]는 매 명령, [3]은 1초마다 백그라운드 스레드
# appendfsync=no: [2]+[3] OS가 결정 (보통 30초)
#
# → InnoDB의 innodb_flush_log_at_trx_commit 1/2/0과 거의 동일.
```

### Before: "BGSAVE는 그냥 백그라운드 저장이라 별 거 없다"

```bash
# ❌ 잘못된 이해
# "BGSAVE 명령을 치면 백그라운드에서 저장된다. 끝."

# ✅ 실제:
# BGSAVE는 fork(2)를 호출해 *자식 프로세스*를 만든다.
# 자식은 메모리 스냅샷을 디스크에 쓰는 동안
# 부모(메인 Redis)는 계속 명령 처리.
# 가능한 이유: copy-on-write (COW) — 같은 메모리 페이지를 공유하다
# 한쪽이 쓸 때만 페이지 복사.
#
# 함정: 부모가 *대량 쓰기*를 하면 COW로 페이지가 대량 복제 → 메모리 폭발.
# 따라서 Redis 운영의 황금률: maxmemory < 시스템 메모리 / 2
# (BGSAVE 중 메모리 2배 가능성 대비)
```

---

## ✨ 올바른 이해와 패턴

### Redis의 4가지 영속성 모드

```
┌───────────────────────────────────────────────────────────────┐
│ Mode                  설명                                      │
├───────────────────────────────────────────────────────────────┤
│ [1] No persistence    RDB off, AOF off                         │
│                       순수 메모리 캐시. 재시작 = 콜드.            │
│                       가장 빠름. 손실 = 전부.                    │
├───────────────────────────────────────────────────────────────┤
│ [2] RDB only          주기적 스냅샷만 (save 옵션 또는 BGSAVE)   │
│                       재시작 시 마지막 스냅샷 복원.              │
│                       손실 = 마지막 스냅샷 이후 (분~시간 단위)   │
│                       체크포인트형 write-back.                   │
├───────────────────────────────────────────────────────────────┤
│ [3] AOF only          모든 쓰기 명령을 append.                  │
│                       appendfsync 옵션으로 fsync 빈도 조절.    │
│                       복원 = 모든 명령 재생 (느림).              │
│                       WAL형 write-back.                        │
├───────────────────────────────────────────────────────────────┤
│ [4] RDB + AOF         둘 다. 복원 시 AOF가 더 신선해서 우선.    │
│                       AOF rewrite로 크기 관리 (RDB로 압축).     │
│                       가장 안전, 가장 복잡.                      │
└───────────────────────────────────────────────────────────────┘
```

### RDB = 체크포인트

```
RDB 흐름 (BGSAVE):

  부모 프로세스 (메인 Redis)
       │
       │ fork(2)
       ▼
  ┌──────────────┬──────────────┐
  │ 부모           │ 자식           │
  │ (계속 명령 처리)│ (스냅샷 작성)   │
  └──────────────┴──────────────┘
       │              │
       │              │ 메모리 순회
       │              │ → dump.rdb 작성
       │              │
       │     COW 동작:
       │     같은 페이지 공유 → 부모가 쓰면 페이지 복사
       │
       ▼              ▼
  명령 처리       dump.rdb 저장 완료
                  rename(dump.rdb.tmp, dump.rdb) — atomic
                  exit

InnoDB의 체크포인트와 동형:
  InnoDB: dirty 페이지를 디스크에 반영, 체크포인트 LSN 갱신
  Redis : 전체 메모리를 디스크에 스냅샷, RDB 파일 갱신

차이:
  InnoDB는 *증분* (변경된 페이지만)
  Redis는 *전체* (모든 키-값 직렬화)
  → Redis는 정기 스냅샷 비용이 크다 (수 GB 직렬화)
```

### AOF = WAL

```
AOF 흐름:

  명령 도착 (SET x 1)
       │
       ▼
  [1] 명령 처리 (메모리)
       │
       ▼
  [2] AOF buffer에 append (직렬화: *3\r\n$3\r\nSET\r\n$1\r\nx\r\n$1\r\n1\r\n)
       │
       ▼
  [3] (이벤트 루프 종료 시 또는 명령 단위)
       AOF buffer → write() → OS page cache
       │
       ▼
  [4] (appendfsync 정책에 따라)
       fsync() → 디스크 보장

복원 시:
  AOF 파일을 순차 재생 → 같은 상태로 복원

InnoDB의 redo log와 동형:
  InnoDB: 변경 내역(before/after)을 redo log buffer → file → fsync
  Redis : 명령 자체를 AOF buffer → file → fsync
  
  → 둘 다 "메모리 상태 변경을 디스크 로그로 보강"
  → 복구 시 로그 재생으로 상태 복원
```

### appendfsync 세 옵션 — InnoDB와의 완벽한 대응

```
┌──────────────┬─────────────────────────────────┬──────────────────────┐
│ Redis 옵션    │ 동작                              │ InnoDB 대응           │
├──────────────┼─────────────────────────────────┼──────────────────────┤
│ always       │ 매 명령 후 write + fsync         │ commit=1 (ACID)      │
│              │ 손실: 0                          │ 가장 안전, 가장 느림   │
├──────────────┼─────────────────────────────────┼──────────────────────┤
│ everysec     │ 매 명령 write, 1초마다 fsync     │ commit=2             │
│              │ 손실: 최대 ~1초                  │ 권장값 (기본값)       │
├──────────────┼─────────────────────────────────┼──────────────────────┤
│ no           │ write 후 fsync는 OS가 결정        │ commit=0             │
│              │ 손실: OS 정책에 따라 최대 ~30초    │ 가장 빠름, 가장 위험  │
└──────────────┴─────────────────────────────────┴──────────────────────┘

★ Ch5-03에서 본 정확히 같은 세 점.
"메모리에 쓴 변경을 언제 디스크에 영속화하는가"의 보편적 답.
```

### AOF rewrite — log compaction

```
시간이 지나면 AOF 파일이 무한히 커진다:
  SET x 1
  SET x 2
  SET x 3
  ...
  SET x 1000   ← 사실 x=1000만 알면 됨

AOF rewrite (BGREWRITEAOF):
  현재 메모리 상태를 *최소한의 명령*으로 다시 만들 수 있는 AOF로 압축
  fork(2) 후 자식이 새 AOF 작성, 부모는 작업 큐에 누적된 명령을 받음
  자식 완료 시 새 AOF + 큐의 추가 명령 → 새 파일로 교체

InnoDB의 redo log 재활용과 동형:
  체크포인트 LSN 이전 redo log는 더 이상 필요 없음 → 순환 재사용
  AOF rewrite: 현재 상태 dump + 이후 변경만 유지

→ "로그 + 체크포인트"의 두 메커니즘이 함께 동작
   AOF + BGREWRITEAOF = redo log + checkpoint
```

---

## 🔬 레이어 가로지르기

### InnoDB와 Redis 영속성 비교

```
┌─────────────────────┬────────────────────────┬────────────────────────┐
│ 개념                  │ InnoDB                  │ Redis                  │
├─────────────────────┼────────────────────────┼────────────────────────┤
│ 단위                  │ 16KB 페이지              │ 명령 또는 키-값          │
│ write-back 대상       │ Buffer Pool dirty 페이지 │ 메모리 데이터 구조        │
│ WAL (로그)            │ redo log               │ AOF                    │
│ fsync 옵션            │ flush_log_at_trx_commit│ appendfsync            │
│ 체크포인트              │ fuzzy checkpoint        │ RDB BGSAVE             │
│ 로그 압축              │ 순환 재사용              │ BGREWRITEAOF           │
│ 복구                  │ redo + undo            │ AOF 재생 또는 RDB 로드   │
│ 동시 스냅샷 방식        │ 페이지별 LSN 비교         │ fork(2) + COW          │
└─────────────────────┴────────────────────────┴────────────────────────┘

본질: 동일.
구현: 단위와 메커니즘이 다를 뿐.
이유: 둘 다 "쓰기-기반 시스템의 영속성"이라는 같은 문제를 푸므로.
```

### Page Cache, InnoDB BP, Redis의 fsync 트레이드오프

```
세 시스템 모두 같은 결정 트리:

  Q: "메모리에 쓴 데이터를 언제 디스크 fsync 할 것인가?"
  
  ─ 매 변경마다 → 안전, 느림
  ─ 주기적 (N초)  → 절충 (권장)
  ─ OS에 위임    → 가장 빠름, 가장 위험

Page Cache : dirty_writeback_centisecs (5초 기본)
InnoDB     : flush_log_at_trx_commit (1/2/0)
Redis      : appendfsync (always/everysec/no)

→ 모든 영속성 있는 메모리 시스템의 공통 결정.
```

### 6레이어 갱신: 이 챕터의 완성판

```
                  쓰기 정책               영속/일관 보조
──────────────────────────────────────────────────────────
CPU L1            write-back              MESI broadcast
Page Cache        write-back              fsync, dirty_ratio
InnoDB BP         write-back              WAL + checkpoint
Redis             write-back (메모리)      AOF + RDB              ★
HTTP/CDN          write-around / SWR      Cache-Control headers
React useMemo     N/A                     deps 비교

★ Redis는 "메모리에 즉시 쓰기"가 본체이지만,
  메모리 → 디스크 관점에서 다시 write-back.
  AOF가 WAL 역할, RDB가 체크포인트 역할.
  InnoDB와 사실상 같은 구조.
```

---

## 💻 실험으로 확인하기

### 실험 1: redis.conf 설정 비교

```conf
# /etc/redis/redis.conf 핵심 옵션

# === 모드 [1]: No persistence (순수 캐시) ===
save ""                              # RDB 비활성
appendonly no                        # AOF 비활성
# 가장 빠름. 재시작 = 콜드.

# === 모드 [2]: RDB only ===
save 3600 1                          # 1시간에 1개 키 변경 시 dump
save 300 100                         # 5분에 100개 변경 시 dump
save 60 10000                        # 1분에 1만 개 변경 시 dump
appendonly no
dbfilename dump.rdb
dir /var/lib/redis

# === 모드 [3]: AOF only ===
save ""
appendonly yes
appendfsync everysec                 # always / everysec / no
appendfilename "appendonly.aof"
auto-aof-rewrite-percentage 100      # 100% 증가 시 rewrite
auto-aof-rewrite-min-size 64mb

# === 모드 [4]: AOF + RDB (가장 안전) ===
save 3600 1
appendonly yes
appendfsync everysec
aof-use-rdb-preamble yes             # AOF 시작에 RDB 임베드 (빠른 복원)
```

### 실험 2: appendfsync별 처리량 측정

```bash
# 각 옵션으로 Redis 띄우고 redis-benchmark
$ redis-benchmark -h localhost -p 6379 -n 1000000 -t set -P 1

# appendfsync=no
# SET: 350,000 ops/sec

# appendfsync=everysec
# SET: 280,000 ops/sec

# appendfsync=always (매 명령 fsync)
# SET: 3,500 ops/sec   ← 100배 차이!

# 이유:
# always: 매 SET 후 fsync() → NVMe ~100μs × N
# everysec: 백그라운드 스레드가 1초마다 fsync, 메인 영향 적음
# no: fsync 호출 없음, OS가 결정 (30초 기본)
```

### 실험 3: BGSAVE 동작 확인

```bash
# 큰 데이터셋 준비
$ redis-cli -n 0 EVAL "for i=1,1000000 do redis.call('SET', 'k'..i, 'value-'..i) end" 0

# 메모리 확인
$ redis-cli INFO memory | grep used_memory_human
used_memory_human:120.45M

# BGSAVE 실행
$ redis-cli BGSAVE
Background saving started

# 자식 프로세스 관찰
$ ps -ef | grep redis-server
redis   12345  ... redis-server *:6379
redis   12389  12345 ... redis-rdb-bgsave   ← fork된 자식
                  ↑ PPID = 부모 PID

# 동안 부모는 계속 명령 처리
$ redis-cli PING
PONG          ← non-blocking

# 마지막 저장 시각 확인
$ redis-cli LASTSAVE
(integer) 1717663200
```

### 실험 4: fork + COW 메모리 비교

```bash
# /proc/<pid>/status로 메모리 확인
$ cat /proc/12345/status | grep -E 'VmRSS|VmSize'
VmSize:    1234560 kB        # 가상 메모리 1.2GB
VmRSS:      130000 kB        # 실제 사용 130MB

# BGSAVE 동안
$ cat /proc/12345/status | grep VmRSS
VmRSS:      130000 kB        # 부모 RSS 유지

$ cat /proc/12389/status | grep VmRSS  # 자식
VmRSS:        2000 kB        # 자식은 처음엔 거의 0
                              # (페이지 공유, COW)

# 부모가 대량 쓰기 → COW 발생, 자식 RSS 증가
$ redis-cli EVAL "for i=1,500000 do redis.call('SET', 'k'..i, 'X') end" 0

$ cat /proc/12345/status | grep VmRSS
VmRSS:      130000 kB

$ cat /proc/12389/status | grep VmRSS
VmRSS:       65000 kB        # 페이지 절반이 분리됨

# → 총 RSS = 부모 130MB + 자식 65MB = 195MB (메모리 50% 추가)
# 만약 모든 페이지가 쓰기되면 200% (메모리 2배)
# → maxmemory < 시스템 메모리 / 2 룰의 근거
```

### 실험 5: AOF 파일 직접 보기

```bash
# AOF는 사람이 읽을 수 있는 RESP 프로토콜
$ cat /var/lib/redis/appendonly.aof | head -20

*2
$6
SELECT
$1
0
*3
$3
SET
$1
x
$5
hello
*3
$3
SET
$1
y
$5
world

# 의미:
# *N = 배열 길이 N
# $M = 문자열 길이 M
# 한 명령: *<args+1> $<len> <cmd> $<len> <arg1> ...

# 즉 AOF = "Redis 명령을 그대로 텍스트로 저장한 redo log"
```

---

## 📊 측정

### 영속성 모드별 처리량/지연

```
환경: Redis 7, NVMe SSD, M1 Pro, 단일 인스턴스

Mode               SET ops/sec   p50    p99    재시작 후 손실
─────────────────────────────────────────────────────────────
no persistence       400,000    20μs   50μs    전체
RDB only (60 10000)  380,000    20μs   50μs    최대 1분
AOF everysec         280,000    25μs   100μs   최대 1초
AOF always             3,500    250μs  500μs   0
AOF + RDB everysec   270,000    25μs   100μs   최대 1초

→ everysec이 사실상 표준값.
→ always는 ACID급이지만 처리량 100배 감소.
→ RDB만으로는 *분 단위 손실 허용 가능한* 캐시에 적합.
```

### BGSAVE 비용

```
데이터 크기      BGSAVE 시간   추가 메모리 (피크)
─────────────────────────────────────────────────
100 MB          0.5 sec       10 MB (COW)
1 GB            5 sec         100 MB
10 GB           60 sec        2 GB (쓰기 워크로드 시)

큰 데이터셋 + 활발한 쓰기 → BGSAVE가 메모리 2배 가까이 사용
→ OOM killer 위험
→ 운영 룰: maxmemory < (시스템 메모리 / 2)
```

### AOF 크기와 rewrite 효과

```
1시간 워크로드:
  10K SET/sec × 3600s = 36M 명령
  AOF 파일: ~5 GB (직렬화된 RESP)

BGREWRITEAOF 후:
  현재 메모리 상태만 표현: ~100 MB
  50배 압축

자동 트리거:
  auto-aof-rewrite-percentage 100
  → 마지막 rewrite보다 100% 커지면 자동 rewrite
```

### Redis vs InnoDB 정량 비교 (작은 INSERT/UPDATE)

```
환경: 작은 키 SET / 단순 row UPDATE, 매 commit/명령

작업           Redis (everysec)   InnoDB (commit=1)   InnoDB (commit=2)
─────────────────────────────────────────────────────────────────────
초당 처리량      280K              1.5K                 8K
평균 지연        25μs              5ms                  2ms
영속 보장        1초 최대 손실      0 (ACID D)           OS 크래시 시 1초
복구 시간        AOF 재생 (큼)      redo 적용 (작음)     redo 적용 (작음)

→ 같은 워크로드에서 Redis가 100배 빠른 핵심:
   [a] 메모리 자료구조 직접 조작 (페이지 IO 없음)
   [b] 단일 스레드 — 락 경합 없음
   [c] fsync는 백그라운드 스레드 (everysec)
→ 안전성 비용을 다르게 분배. 둘 다 같은 트레이드오프 곡선 위.
```

---

## 🤔 트레이드오프

```
No persistence:
  ✅ 가장 빠름 (400K ops/sec)
  ✅ 가장 단순
  ✅ 디스크 IO 0
  ❌ 재시작 시 전체 손실
  ❌ Cache stampede 위험 (콜드 캐시 → DB 폭주)
  → 순수 캐시 (DB 앞단, 짧은 TTL)

RDB only:
  ✅ 빠름 (380K ops/sec, 평시 IO 거의 없음)
  ✅ 컴팩트 파일 (메모리 상태 직렬화)
  ✅ 빠른 복원 (파싱 한 번)
  ❌ 손실 가능 (분~시간 단위)
  ❌ BGSAVE 시 메모리 2배 위험
  ❌ 큰 데이터셋에서 BGSAVE 비쌈
  → 캐시 + warm-up 보조, 분 단위 손실 허용

AOF everysec:
  ✅ 1초 손실 보장 (대부분 충분)
  ✅ 처리량 충분 (280K ops/sec)
  ✅ 명시적 백업 가능
  ❌ AOF 파일 크기 무한 증가 (rewrite로 관리)
  ❌ 복원 시간 김 (AOF 재생)
  ❌ AOF rewrite 시 추가 IO
  → 권장 기본값 (대부분의 경우)

AOF always:
  ✅ ACID급 보장 (0 손실)
  ❌ 처리량 100배 감소
  ❌ p99 지연 폭증
  → 금융 / 분산 잠금 등 정합성 절대 우선

AOF + RDB:
  ✅ 가장 안전 + 가장 빠른 복원 (RDB로 베이스, AOF로 incremental)
  ✅ aof-use-rdb-preamble로 AOF 시작에 RDB 임베드
  ❌ 디스크 사용량 2배
  ❌ 운영 복잡도
  → 미션 크리티컬 + 빠른 복원 필요
```

### "Redis가 캐시인가 DB인가" 답하기

```
질문이 잘못된 것 — 사용자가 결정한다:

  순수 메모리 캐시 (Memcached급):
    no persistence + maxmemory-policy=allkeys-lru
    → "캐시 그 자체"

  warm-cache:
    RDB only + maxmemory-policy=allkeys-lru
    → "재시작에서 부분 복원되는 캐시"

  데이터 저장소 (KV DB):
    AOF everysec + maxmemory-policy=noeviction
    → "메모리 기반 NoSQL"

  ACID 저장소:
    AOF always + replica + sentinel
    → "고가용 KV DB"

→ 같은 Redis 바이너리, 다른 정책 조합.
→ "쓰기 정책 선택"이 곧 "Redis의 정체성 선택".
```

---

## 📌 핵심 정리

```
Redis = "메모리 우선 KV"
  쓰기는 본질적으로 *메모리 자료구조 갱신*
  영속성은 *옵션* — 사용자가 4가지 모드에서 선택

영속성 = 메모리 → 디스크 쓰기 정책
  쓰기는 항상 메모리(write-back),
  디스크 반영을 어떻게/언제 할지가 정책

RDB = 체크포인트형
  주기적 전체 스냅샷
  fork(2) + COW로 non-blocking
  컴팩트, 빠른 복원
  손실: 마지막 스냅샷 이후

AOF = WAL형
  모든 쓰기 명령을 append
  appendfsync로 fsync 시점 선택
  rewrite로 크기 관리
  세밀한 손실 제어

appendfsync 세 옵션 = InnoDB와 같은 결정 트리
  always   ≈ commit=1 (ACID, 100배 느림)
  everysec ≈ commit=2 (권장값, 1초 손실)
  no       ≈ commit=0 (가장 빠름, OS에 위임)

InnoDB와의 동형성
  Redis AOF        ≡ InnoDB redo log
  Redis RDB        ≡ InnoDB checkpoint
  Redis appendfsync ≡ InnoDB flush_log_at_trx_commit
  Redis BGREWRITEAOF ≡ InnoDB redo log 순환 재사용
  → 같은 패턴, 다른 단위

fork + COW의 의미
  스냅샷을 메인 처리와 병렬화
  단 부모 쓰기가 많으면 메모리 2배 위험
  → maxmemory < 시스템 메모리 / 2

전체 챕터 정리
  CPU      : write-back + MESI            (단위 64B, 일관성 문제)
  Page Cache: write-back + fsync           (단위 4KB)
  InnoDB BP : write-back + WAL + checkpoint(단위 16KB, ACID)
  HTTP/CDN : write-around + SWR            (URL 단위, 비동기 갱신)
  Redis    : memory + AOF + RDB            (가변, 캐시 ↔ DB 선택)
  
  ★ 모든 레이어가 "메모리 우선 + 비동기 영속" 변형
  ★ 단위/일관성 요구가 보조 메커니즘을 결정
  ★ "fsync를 언제 부르는가"가 거의 모든 시스템의 핵심 결정

다음 챕터 예고
  Ch6 → 무효화 (the hardest)
    : 이번 챕터가 "내 쓰기"라면, 다음은 "남이 쓴 것에 어떻게 반응할까"
```

---

## 🤔 생각해볼 문제

**Q1.** Redis의 fork + COW가 *깜빡* 잘못 동작하는 시나리오를 생각해보라. 어떤 워크로드에서 BGSAVE 도중 OOM이 발생하기 쉬운가? 어떻게 운영적으로 방어할 수 있는가?

**Q2.** AOF only로 운영하던 Redis가 4시간 동안 200만 SET을 받았다. 갑자기 재시작이 필요한 상황. AOF 재생 시간이 약 3분 걸린다 — 이게 운영에 미치는 영향은? 어떻게 개선할 수 있는가?

**Q3.** "Redis로 세션을 저장한다"는 시나리오에서 (a) 캐시 모드(no persistence), (b) RDB only, (c) AOF everysec 각각의 사용자 경험은 어떻게 다른가? 어떤 모드를 추천하고 그 이유는?

> 💡 **해설**
>
> **Q1.** OOM 발생 조건: (1) BGSAVE 시작 직후 *대량 쓰기 워크로드*가 들어오는 경우. COW로 인해 부모가 건드리는 모든 페이지가 복사되어 자식과 분리됨. 극단적으로 모든 페이지가 쓰기되면 메모리 2배 사용 → 시스템 메모리 초과 → OOM killer가 Redis 종료. (2) maxmemory 설정이 시스템 메모리에 가깝거나 같은 경우. 예: 64GB 시스템에 maxmemory=60GB로 운영 → BGSAVE 중 ~120GB 필요 가능 → 즉시 OOM. (3) 자식이 디스크 쓰기에 오래 걸리는 동안 (느린 디스크 또는 큰 RDB) 부모는 계속 쓰기 → COW 누적. 운영 방어: (a) `maxmemory < 시스템 메모리 / 2` 룰 (보수적으로 / 3). (b) `vm.overcommit_memory=1` 설정 — 리눅스가 메모리 commit 과대 허용. fork 시 가상 메모리 commit 실패로 BGSAVE 자체가 실패할 수 있는 문제 회피. (c) `THP (Transparent Huge Pages) 비활성화` — Redis 공식 권장, 큰 페이지가 COW를 더 비싸게 만듦. (d) `appendonly yes` + `no-appendfsync-on-rewrite yes` — BGSAVE 중 AOF fsync 비활성화로 IO 부하 분산. (e) Redis Cluster로 샤딩 — 단일 인스턴스 크기를 줄여 BGSAVE 비용 분산. (f) `latency-monitor-threshold` + `LATENCY HISTORY fork`로 fork 비용 모니터링. (g) replica를 두고 replica에서 RDB 받기 → 마스터의 BGSAVE 자체 회피.
>
> **Q2.** 영향: 3분간 Redis가 응답 못함 → 모든 의존 서비스 5xx 에러 → 세션 사용자 강제 로그아웃, 카운터/큐 처리 중단, Cache stampede로 DB 폭주(콜드 캐시 효과). 운영적으로 RTO(Recovery Time Objective) 3분은 SaaS에선 사실상 다운타임. 개선책: (1) AOF + RDB 동시 사용 + aof-use-rdb-preamble. 복원이 RDB 로드 후 *증분 AOF만* 재생 → 보통 10초 미만. (2) Redis Cluster 또는 Sentinel + replica. 마스터 재시작 시 replica가 즉시 승격 → RTO ≈ 수초. AOF 재생은 백그라운드. (3) AOF rewrite 빈도 조정 — auto-aof-rewrite-percentage를 작게 하면 AOF 파일이 작게 유지되어 재생 시간 짧음. 단 rewrite IO 비용 증가. (4) 정기 RDB 강제 (cron BGSAVE) — RDB가 신선하면 AOF 재생 분량 줄어듦. (5) 데이터 분할 — 휘발성 캐시는 별도 인스턴스(no persistence), 영속 데이터는 별도 인스턴스(AOF). 캐시 인스턴스 재시작은 빠르고 콜드 재구축. (6) 워밍업 스크립트 — 재시작 직후 핵심 키를 미리 로드해 5xx 대량 발생 회피. 핵심 통찰: AOF 재생 시간은 *데이터 크기보다 명령 수*에 비례 → INCR/HSET 등을 LSET/MSET으로 합치는 등 명령 효율화도 효과.
>
> **Q3.** (a) no persistence: 가장 빠른 응답. 단 Redis 재시작 시 *전체 사용자 강제 로그아웃*. 배포/장애 시점에 모든 사용자 영향. 신규 서비스나 트래픽 적을 때 OK이지만 정상 운영에선 부적합. (b) RDB only (save 60 10000 같은 정책): 부분 보호. 마지막 스냅샷 이후 변경된 세션(주로 *방금 로그인한 사용자*)이 손실 — 가장 신규 사용자에게 영향. UX는 "방금 로그인한 사람만 다시 로그인하면 됨". 운영적으론 미묘 — 캠페인/이벤트 직후 큰 영향 가능. (c) AOF everysec: 최대 1초의 세션 손실. 1초 내 로그인한 사람만 영향, 사실상 거의 0. 처리량은 (a) 대비 ~30% 정도 감소이지만 세션 SET이 그렇게 빈번하지 않으므로 실측 영향 미미. 추천: **(c) AOF everysec** + 가능하면 + replica/Cluster. 이유: (1) 세션은 사용자에게 가시적인 데이터 — 손실 시 즉각적인 불편(다시 로그인), (2) 1초 손실 보장은 비용 대비 효과가 극단적으로 좋음 (처리량 30% 감소, 손실 99.9% 감소), (3) 세션 워크로드는 일반적으로 CPU/네트워크 바운드가 아니라 처리량 ceiling이 문제되지 않음, (4) 영속 보장이 있어야 무중단 배포가 가능 (재시작 후에도 세션 유지). 만약 처리량이 진짜 문제라면 (b) RDB only + maxmemory-policy=allkeys-lru를 *명시적으로 세션 토큰을 짧은 TTL로 운영*하면서 받아들이는 선택지도 있다 — "1시간 이상 안 쓴 세션은 어차피 만료" 정책과 결합해 RDB 손실 영향을 최소화. 즉 답은 "AOF everysec이 기본, RDB only는 세션 짧은 TTL과 함께".

---

<div align="center">

**[⬅️ 이전: HTTP/CDN — SWR](./04-http-cdn-swr.md)** | **[홈으로 🏠](../README.md)**

</div>
