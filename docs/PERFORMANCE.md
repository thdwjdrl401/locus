# 성능 측정 요약

실시간 디바이스 텔레메트리 파이프라인의 성능을 마일스톤별로 측정하고 개선한 기록입니다.
각 단계에서 병목 후보를 하나 정해 그 지표를 측정하고, 변경 후 같은 지표와 최대 처리량이 함께 달라지는지 확인했습니다. 해결한 뒤에는 다음 병목을 다시 측정했습니다.

모든 수치는 단일 서버(SUT)에서 측정했습니다. 사양은 i7-6700HQ 4c/8t, 8GB, 5400rpm HDD(단일 회전 디스크)입니다.
절대값은 이 디스크에 영향을 받으므로 구조와 쿼리 사이의 비율로 읽어야 합니다.
상세 수치, 해석, 원본 데이터는 각 절 끝의 `measurements/Mx.md`에 있습니다.

---

## 단계별 요약

| 단계 | 병목 | 근거 | 변경 | 결과 | 다음 병목 |
|---|---|---|---|---|---|
| ① M0 수집 baseline | HDD `fsync` | CPU 유휴 2~8%, 디스크 `%util` 97%, `f_await` 25ms, 계산 일치(40 fsync/s ÷ 1.2 fsync/req ≈ 33) | 단건 insert, 커밋마다 `fsync` | 33 req/s | `fsync` 횟수 |
| ② M1 배치 적재 | `fsync` 횟수 | fsync/req 1.2 → 0.059 | 인메모리 큐와 배치 워커 | 1,437 req/s (약 44배) | InnoDB B-tree 랜덤 위치 쓰기 |
| ③ M2 순차 저장 | 랜덤 위치 쓰기 | 디스크 평균 쓰기 200KB(순차), 피크 59%(미포화) | TimescaleDB 하이퍼테이블(순차 append) | 5,459 rows/s (약 3.8배) | 단일 배치 워커(HikariCP active=1) |
| ④ M2-par 워커 병렬화 | 단일 워커, device 행 락 | 워커 N=1~8 처리량 확장, 데드락 재현 | 워커 N=4, `TreeMap` 락 순서, 큐 200k | 도착 10k rows/s 무손실 | 시간에 따른 DB 성장 |
| ⑤ M2-sustain 지속 적재 | DB 성장(현재 청크 인덱스가 `shared_buffers` 초과) | 디스크 읽기 약 0, 63분 편차 ±1% | 청크 7일 → 5분, retention 12시간 | 63분간 10k 유지, 드롭 0 | 읽기 경로 |
| ⑥ M4a 읽기 경로 | 쿼리 복잡도(일의 양이 전체 행 수에 비례) | `EXPLAIN` loops=1M, external merge spill | 상관 서브쿼리 → `LATERAL` | 8.65s → 35ms (약 250배), 캐시 없이 | 응답 페이로드 425KB |
| ⑦ M4b 실시간 | 적재 경로에 push 부착 | 데모에서 커넥션 풀 고갈 | Redis Streams fan-out(`storage`, `monitoring` 컨슈머 그룹), WebSocket push | 워커 4로 10k 무손실, 재시작 시 at-least-once | Redis 버퍼(MAXLEN과 maxmemory), storage 워커, 디스크 |
| ⑧ M-MQTT 수집 프로토콜 | 수집 어댑터(단일 구독 콜백 스레드) | 같은 스토리지가 HTTP로는 9.7K를 디스크 65%로 처리, MQTT 3.25K에서는 디스크 90%, 배치 28행, 커밋 102/s | 처리 오프로드(워커 8), shared subscription(연결 4) | 3.25K → 약 9K (2.8배) | 브로커(mosquitto 단일 스레드) |
| ⑨ M-http-capacity HTTP 인입 상한 | 서버 CPU | 코어 핀 6 → 8에서 12K → 16K(+33%), 서버 처리시간 24ms 이하, CPU 분해 JVM 44% > DB+OS 28% | 원인 규명(스레드, 큐 락, Poller, 스토리지는 반증) | 디바이스 부하 상한 12K(핀 6), 16K(핀 8) | 단일 부하 생성 머신 |
| ⑩ M-e2e-soak 전 구간 소크 | 부하 생성 머신 | k6 발신 38,616,836건, 스트림 수신 38,617,038건, pending·lag·poison 0 | 전 구간 66분 런 | 10k × 66분 무손실 | 부하 생성 머신(서버는 p95 24ms, 디스크 70%로 여유) |

디스크 `%util`과 `fsync` 지연을 하드웨어 수준에서 확인한 `fio` 측정(disk-baseline)은 병목을 옮긴 단계가 아니어서 표에 넣지 않고 별도 절에 적었습니다.

⑧부터는 병목이 저장 계층 밖(수집 어댑터, 브로커, 서버 CPU, 부하 생성 머신)에 있습니다.
부하 생성 머신이 한계가 되는 구간에서는 서버와 부하 생성 머신 양쪽 지표를 함께 봐야 서버 한계와 구분됩니다.

---

## 측정 방법

단계마다 병목을 가리키는 지표 하나를 먼저 정하고, 그 지표가 움직일 때 최대 처리량이 함께 움직이는지로 원인을 확인했습니다.
예를 들어 M1의 지표는 요청당 `fsync` 횟수(`Innodb_data_fsyncs` 증가량 ÷ 요청 수)입니다. 이 값이 1.2에서 0.059로 줄자 최대 처리량이 44배 올라, `fsync`가 병목이라는 인과를 확인했습니다.

- 대조군: M-MQTT는 같은 날 같은 스토리지에서 HTTP로 9.7K를 디스크 65%에 처리한 결과와 비교해 인입과 스토리지를 구분했습니다. M-http-capacity는 코어 핀만 바꿔(6 → 8) 비교했습니다.
- 변수 통제: 매 런 `TRUNCATE`로 DB 상태를 맞췄고, 한 번에 변수 하나만 바꿨습니다.
- 해석을 정정한 경우(M2의 k6 타임스탬프 문제, M2-par의 DB 성장 미통제, M4b의 warm-up 구간, M-MQTT의 디스크 `%util`, M-e2e-soak의 부하 생성 머신 포화)는 각 측정 문서의 정정 절에 원인과 함께 남겼습니다.

---

## 단계별 기록

### ① M0 수집 baseline

- 상황: 요청 한 건마다 행 하나를 insert하고 트랜잭션을 커밋하는 가장 단순한 구현
- 병목: 커밋마다 `fsync`가 발생하며, 5400rpm 단일 HDD에서 이 동기 쓰기가 최대 처리량을 33 req/s로 제한
- 원인: CPU 유휴 2~8%, HikariCP 커넥션 풀 대기, 디스크 `%util` 97%, `f_await` 25ms. 디스크 40 fsync/s ÷ 요청당 1.2 fsync ≈ 33으로 계산도 일치
- 결과: baseline 33 req/s (이후 모든 비교의 기준)
- 다음 병목: `fsync` 횟수

상세: [measurements/M0.md](measurements/M0.md)

### ② M1 배치 적재

- 병목: 요청 1건마다 커밋 1회, `fsync` 1회(요청당 1.2회)
- 변경: 수집 요청을 인메모리 큐에 넣고 배치 워커가 모아 한 번에 insert·커밋(`JdbcTemplate.batchUpdate`). 요청 N건이 `fsync` 1회를 공유하며 내구성은 유지(`flush=1`)
- 결과: fsync/req 1.2 → 0.059, 최대 처리량 33 → 1,437 req/s (약 44배)
- 다음 병목: 로그 `fsync`가 아닌 data `fsync`. InnoDB가 B-tree 인덱스의 여러 페이지를 랜덤 위치에 갱신하는 쓰기

상세: [measurements/M1.md](measurements/M1.md)

### ③ M2 순차 저장 (TimescaleDB)

- 병목: InnoDB B-tree의 랜덤 위치 쓰기. 회전 디스크에서는 순차 쓰기보다 느림
- 변경: MySQL에서 PostgreSQL/TimescaleDB로 교체하고 텔레메트리를 하이퍼테이블에 시간순으로 append
- 결과: 최대 처리량 1,437 → 5,459 rows/s (약 3.8배). 디스크 평균 쓰기 200KB(순차), 피크 59%로 포화에서 벗어남
- 다음 병목: 배치 워커가 하나뿐이라(HikariCP active=1) 남은 디스크 여유를 쓰지 못함

상세: [measurements/M2.md](measurements/M2.md)

### ④ M2-par 워커 병렬화

- 병목 1: 단일 워커. 배치 워커를 N개로 늘려 공유 큐를 나눠 처리하고 워커당 커넥션을 1개씩 두었습니다. 여러 커밋이 group commit으로 묶여 처리량이 N=1 7,686, N=2 10,754, N=4 12,935, N=8 13,452 rows/s로 늘었습니다(device 갱신 끔).
- 병목 2: 모든 요청이 device 행을 upsert하면서 여러 워커가 같은 행 락을 두고 경합합니다. 처리량 감소는 약 5%(N=4에서 12,935 → 12,282)였고, 도착 순서대로 락을 잡아 `deadlock detected`가 발생했습니다. device_id를 정렬(`TreeMap`)해 모든 워커가 같은 순서로 락을 잡도록 바꿔 데드락을 없앴습니다.
- 드롭 원인: 체크포인트가 drain을 멈출 때 쌓이는 backlog(약 16k)를 큐가 담지 못한 경우였습니다. 큐 10k에서는 드롭 485/s, 큐 200k에서는 드롭 0이었습니다.
- 결과: N=4, device 갱신 켬, 큐 200k에서 도착 10k rows/s를 드롭 0으로 적재(내구성 유지, 단일 5400rpm HDD)
- 다음 병목: 시간에 따른 DB 성장

상세: [measurements/M2-par.md](measurements/M2-par.md)

### ⑤ M2-sustain 지속 적재

- 병목: 제어 없이 오래 적재하면 처리량이 13k에서 10k 아래로 떨어짐. 기본 청크가 7일이라 10k/s에서 현재 청크가 수십억 행으로 커지고, 그 인덱스가 `shared_buffers`(2GB)를 넘으면 insert마다 인덱스 페이지를 디스크에서 읽어야 하기 때문
- 변경: 청크 7일 → 5분(현재 청크 약 300만 행의 인덱스를 `shared_buffers` 안에 유지), retention 12시간(디스크 총량 약 133GiB, 사용률 38%)
- 결과: 63분간 10k가 평평(편차 ±1%, 드롭 0). insert 중심 워크로드의 디스크 읽기가 거의 0으로, 인덱스가 캐시에 있음을 확인
- 압축 시험: 백그라운드 압축은 7,177MB → 177MB(40.56배)였지만 압축 중 디스크 읽기(0 → 11 MB/s)로 단일 HDD가 95% 이상으로 포화해 flush가 105ms → 700ms로 늘었고 27분간 5,858,290행을 드롭했습니다. 단일 HDD에서는 지속 무손실 10k와 백그라운드 압축을 함께 쓸 수 없어 raw 적재와 retention drop으로 정했습니다.

상세: [measurements/M2-sustain.md](measurements/M2-sustain.md)

### ⑥ M4a 읽기 경로

- 병목: 지도의 "디바이스별 최신 1건"(`GET /api/telemetry/latest`)을 상관 서브쿼리로 조회. 서브쿼리가 행마다 재실행되어(`EXPLAIN` loops=1,000,000) 결과는 디바이스 수(1,000)인데 일의 양은 전체 행 수(100만)에 비례. 100만 행에서 단일 조회 8.7s
- 변경: 세 방식을 비교해 `LATERAL`을 선택

  | 쿼리 | 접근 | 100만 행 | 1,000만 행 |
  |---|---|---|---|
  | 상관 서브쿼리 | 행마다 "이 디바이스의 최신인가" 재확인 | 8,748 ms | - |
  | `DISTINCT ON` | 전체를 정렬해 device별 첫 행 | 813 ms | 24분 |
  | `LATERAL` | device 목록에서 시작해 device당 PK 인덱스 1회 | - | 웜 406 ms |

  `DISTINCT ON`은 최신 행만 필요해도 전체를 정렬하므로 `shared_buffers`를 넘으면(1,000만 행 약 3GB) 디스크 정렬(external merge)로 24분까지 늘어납니다. `LATERAL`은 `device.org_id`로 device를 좁힌 뒤 device당 PK 인덱스(`device_id, recorded_at`)로 최신 1행만 조회하므로 일의 양이 디바이스 수에 비례합니다.
- 결과: 엔드포인트 지연이 상관 서브쿼리 대비 약 250배 줄었습니다(k6 VUS=1 p95 8.65s → 35ms, 캐시 없이).
- 다음 병목: 응답 크기. 응답이 약 425KB(디바이스 1,000개의 전체 텔레메트리)이므로 지도에 필요한 필드만 담는 응답이 다음 개선 대상입니다. Redis 캐시(`LatestStateLookup` 포트)는 코드가 있으나 쿼리 개선으로 충분해 기본값을 DB로 두었고, 접속 시 스냅샷 소스로 M4b에서 사용합니다.

상세: [measurements/M4a.md](measurements/M4a.md)

### ⑦ M4b 실시간 fan-out (Redis Streams)

- 병목: 초기 데모에서 적재 경로에 WebSocket push를 직접 붙였더니 커넥션 풀이 고갈됨
- 변경: 인메모리 큐를 Redis Streams로 바꾸고 독립 컨슈머 그룹 둘로 분리. `storage` 그룹은 배치 적재 후 `XACK`(`ON CONFLICT`로 멱등), `monitoring` 그룹은 최신부터 읽어 WebSocket push. 그룹마다 읽은 위치를 따로 가져 push가 적재를 막지 않음
- 결과: 측정 중 병목이 세 번 옮겨갔습니다.
  1. Redis 버퍼: `MAXLEN` 기본 1M이 `maxmemory` 256mb보다 커서(1M × 0.5KB ≈ 512MB) 트리밍이 걸리지 않아 OOM이 발생했습니다. 스트림은 append-only 로그라 `XACK`해도 엔트리가 지워지지 않으므로, `MAXLEN`을 메모리 예산에서 역산해 제한했습니다.
  2. storage 워커: 1 → 2 → 4로 늘리자 유실이 34.5 → 13.7 → 0%로 줄고 디스크 `%util`이 37 → 90 → 95%로 올랐습니다. 병목이 애플리케이션에서 디스크로 이동했습니다.
  3. 디스크: 워커 4로 지속 10k 무손실(디스크 60%). 초과 부하는 유실이 아니라 admission 백프레셔(intake 지연 증가, 생성기 drop)로 나타났습니다.
- 재시작: 부하 중 `kill -9` 후 DB 적재 수가 성공 응답 수(202)와 같고 `pending`이 0으로 돌아와 무손실·무중복(at-least-once와 멱등)을 확인했습니다.
- 버퍼 크기: 버퍼는 worst-case 컨슈머 lag보다 커야 합니다(트림은 오래된 엔트리부터). `MAXLEN 200K`는 warm-up lag 급증에서 0.037% 유실, 400K는 0%였습니다.
- 측정 주의: 90초 런은 10k에서 6k만 처리됐지만 5분 런은 정상 상태에서 10k를 유지했습니다. warm-up 구간을 정상 상태로 읽지 않도록 5분 이상 돌렸습니다.

상세: [measurements/M4b.md](measurements/M4b.md), 원본 [M4b-raw/](measurements/M4b-raw/)

### ⑧ M-MQTT 수집 프로토콜 확장

- 범위: MQTT 수집 경로를 추가했습니다. 어댑터가 브로커를 구독해 역직렬화·검증한 뒤 HTTP와 같은 `TelemetryIngestService`로 합류합니다(core 변경 0). 하류를 변수에서 빼기 위해 `mode=stream`으로 고정했으며, 이 구간은 ⑦에서 10k 무손실을 확인했습니다.
- 병목: 단일 Paho 콜백 스레드. `messageArrived`가 역직렬화, 검증, `XADD`를 한 스레드에서 직렬 처리해 인입이 3.25K msg/s로 제한됐습니다.
- 원인 확인: MQTT 3.25K에서 디스크 `%util`이 90~96%여서 스토리지 한계로 보였지만, 같은 날 같은 스토리지가 HTTP로 9.7K를 디스크 65%로 처리했습니다. 낮은 인입에서는 `XREADGROUP`이 있는 만큼 즉시 반환해 배치가 28행밖에 차지 않고, 그만큼 커밋이 초당 102회로 늘어 HDD의 fsync 한계에 닿았습니다. `maxDelayMs`를 200 → 1000으로 올려도 인입, 배치, 디스크가 그대로여서 배치 크기는 블록 타임아웃이 아니라 인입 속도가 정한다는 점도 확인했습니다.
- 변경: 인입을 두 축으로 병렬화하고 각각 변수 하나만 바꿔 비교했습니다. 처리 병렬화(콜백 → 바운드 익스큐터, 매뉴얼 ack로 at-least-once 유지)로 3.25K → 7.4K, 수신 병렬화(연결 1 → 4, shared subscription `$share/{group}/telemetry/+`)로 7.4K → 약 9K.
- 결과: 3.25K → 약 9K (2.8배), HTTP 경로의 스토리지 처리량에 근접. 인입 증가에 따라 배치 28 → 156 → 388행, 커밋 102 → 48 → 24/s, 디스크 90 → 80%로 변했고, 처리량이 2.8배인데 디스크 사용률이 내려간 점이 저인입에서의 디스크 포화가 원인이 아니라 증상이라는 근거입니다.
- 다음 병목: 브로커. 부하를 20K로 올리면 연결 수와 관계없이(conn4, conn8) 4K대로 떨어지고 브로커 드롭이 초당 16K로 늘었습니다. offer 10K에서는 conn8이 9.8K를 정상 처리하므로 앱이 아니라 mosquitto 단일 스레드의 혼잡 붕괴입니다. 10K 초과는 브로커 확장(EMQX, HiveMQ 등) 영역이며, [ADR 0004](decisions/0004-ports-only-at-improvement-seams.md)에서 구현체 교체 대상으로 둔 지점입니다.

상세: [measurements/M-MQTT.md](measurements/M-MQTT.md), 원본 [M-MQTT-raw/](measurements/M-MQTT-raw/)

### disk-baseline 하드웨어 기준선

앱과 DB를 빼고 `fio`로 디스크만 측정해 "적재 한계가 디스크 대역폭인가"를 확인했습니다. 병목을 옮긴 단계가 아니어서 번호를 붙이지 않았습니다.

- 결과: 한계는 대역폭이 아니라 durable sync 지연입니다. 순차 쓰기는 61.7 MB/s, durable 쓰기(매 쓰기 `fdatasync`)는 0.16 MB/s이고, durable 경로가 쓰는 대역폭은 전체의 0.26%입니다. 한계는 초당 약 20회의 durable sync(건당 50ms)입니다.
- `%util` 해석: ①과 ③이 모두 99% util이지만 대역폭은 380배 차이입니다. `%util`은 장치가 바빴던 시간 비율이라 이 값만으로 디스크 포화를 판단할 수 없습니다.
- 처리량 계산: 처리량 = 초당 durable sync 횟수(약 20, 고정) × sync당 행 수(배치로 늘릴 수 있는 값). 단건은 20 × 1 ≈ 20 rows/s, 배치 500이면 20 × 500 ≈ 10,000 rows/s이며, ②의 44배가 이 곱에 해당합니다.
- ④ 평탄화 원인: N 증가에 따른 처리량 평탄화는 순차 대역폭 한계가 아니라, 체크포인트의 랜덤 쓰기(169 IOPS)가 순차 WAL과 단일 헤드를 경합해 생긴 한계입니다. M2-par에서 bgwriter 설정을 공격적으로 바꾸자 배치 지연이 3.5ms에서 199ms로 늘어난 것이 이 경합의 근거입니다.
- 범위: "SSD가 가장 큰 개선 수단"이라는 결론은 fsync 바운드인 단건 경로에만 해당합니다. 배치된 운영점의 12~16K 한계는 CPU라 SSD로 올라가지 않습니다.

상세: [measurements/disk-baseline.md](measurements/disk-baseline.md)

### ⑨ M-http-capacity HTTP 인입 상한

- 배경: M-MQTT가 HTTP 상한을 "부하 도구 한계 또는 스토리지 약 9.7K"로 귀속했지만 부정확했습니다. 이 단계의 산출은 처리량 개선이 아니라 병목 규명과 귀속 정정입니다.
- 부하 모델: 기존 스크립트는 총 도착률만 제어하고 deviceId를 회전시켜 디바이스별 주기와 연결을 재현하지 못했습니다. `telemetry-fleet.js`로 1 VU = 디바이스 1대(고정 deviceId, 지속 커넥션, 매초 1건)로 바꿨습니다. 서버가 느려지면 실제 단말처럼 1Hz에서 밀리고 그 지연이 지표로 잡힙니다.
- 병목: 서버 CPU. 요청당 앱 처리 비용(JSON 역직렬화, 검증, 봉투 → 도메인 매핑, enqueue)이 대부분입니다.
- 근거: 코어 핀을 6개에서 8개로 늘리자 상한이 12K에서 16K로 같은 비율(+33%)로 올랐습니다. 서버 처리시간은 붕괴 구간에서도 24ms 이하였고, CPU 분해에서 JVM 44%가 DB+OS 28%보다 컸으며, 스토리지는 디스크 68%, HikariCP pending 0으로 여유가 있었습니다.
- 배제한 후보: Tomcat 워커 스레드(300 → 600에서 처리량 변화 없음, 지연 22 → 50ms 악화, 스레드 덤프상 워커는 큐에서 대기), 인입 큐 락(consumer 여력 11.7K rows/s가 달성 인입보다 큼, 드롭 0), Poller 단일 코어(코어별 사용률 78~90%로 균등)
- 결과: 디바이스 부하 상한 12K(핀 6), 16K(핀 8). 요청당 앱 CPU 약 0.25~0.3ms. M-MQTT의 "약 10K"는 단일 고부하 스텝이 부하 생성 머신을 바로 포화시켜 나온 붕괴값이었고 서버의 실제 상한은 더 높습니다.
- 다음 병목: 단일 부하 생성 머신. 16K 위에서는 부하 생성 머신이 먼저 포화합니다(sys 74%, idle 0~4%). 하드웨어 추가 없이 상한을 올리려면 앱 핫패스의 CPU 절감이 남은 방법입니다.
- 비교 시 유의: 핀 해제(0-7)는 다른 마일스톤(모두 0-5 핀)과 조건이 다르므로 CPU 바운드를 확인하는 별도 실험으로만 유효합니다.

상세: [measurements/M-http-capacity.md](measurements/M-http-capacity.md)

### ⑩ M-e2e-soak 전 구간 통합 소크

- 배경: 저장 계층(63분), 스트림 fan-out, MQTT 수집은 각각 따로 측정했고, HTTP → Redis Streams → TimescaleDB 전 구간을 한 번에 60분 넘게 돌린 측정은 없었습니다. 이 런은 전 구간을 66분간(램프 60초 + 유지 65분) 실행했습니다.
- 결과: 무손실. 양끝에서 정산했습니다. k6 발신 38,616,836건, Redis 스트림 수신 38,617,038건(차이 202건, 0.0005%)이고, storage 컨슈머의 pending 0, lag 0, poison 0, flush 에러 0입니다. 컨슈머는 적재 성공 후에만 `XACK`하므로 pending 0은 읽은 전량이 DB에 들어갔다는 뜻이고, lag 0은 읽지 않은 엔트리가 없다는 뜻입니다. 유지 구간 19:35-20:36(약 61분) 기준 서버 p95 24ms, 디스크 70%, HikariCP pending 0입니다.
- 지속 처리량 한계: 지속 처리량이 10k에 조금 못 미친 이유(평균 약 9.8k)를 네 단계로 확인했습니다.
  1. 진단 런에서 워커 스레드가 300에 붙었습니다. Little의 법칙으로 예상한 동시 처리 수와 같은 값(9,983 × 0.030s ≈ 300)이어서, 풀 크기가 수요와 맞은 것이지 대기가 쌓인 것은 아닙니다.
  2. 별도 clean 런은 같은 디스크 사용률에서 10,000/s로 평평했습니다. 9.7k가 한계라는 해석과 맞지 않습니다.
  3. 처리량이 9,979 → 9,481로 떨어지는 동안 서버는 p95 22ms, GC 0, 디스크 70%로 정상이었습니다. 닫힌 루프에서 서버가 빠른데 처리량이 떨어지면 요청이 도착하지 않은 것입니다.
  4. 부하 생성 머신을 확인하니 load average 11.47(논리 코어 10 초과), sys 35%, 여유 램 76MB로 포화 상태였습니다. 모니터링 스택도 같은 머신에서 실행 중이었습니다.
- 가상 스레드 시험: "스레드풀 300이 상한이니 없애면 처리량이 오른다"는 가설을 측정으로 기각했습니다. 처리량이 8,036/s로 떨어지고 서버 p95가 726ms로 약 25배 늘었습니다. XADD on-wire 3~8ms, 앱 CPU 0.3, 디스크 35%, HikariCP 0으로 자원은 비어 있는데 요청 대기 시간만 늘었으므로 처리 능력이 고정된 공유 직렬화 지점에 큐가 쌓인 것으로 봅니다. 바운드 풀이 그 큐를 얕게 유지하는 admission control 역할을 하고 있었습니다. 직렬화 지점이 Lettuce 단일 연결인지 핫패스의 락인지는 프로파일링이 필요해 단정하지 않았습니다.
- 한계: 지속 한계가 부하 생성 머신 쪽이어서 파이프라인의 실제 한계는 측정하지 못했습니다(서버 여유: p95 24ms, 디스크 70%). 닫힌 루프 1Hz 페이싱은 도착을 고르게 만들기 때문에 재접속·재시도로 인한 디바이스 동시 요청 증가는 포함하지 않습니다.

상세: [measurements/M-e2e-soak.md](measurements/M-e2e-soak.md)

---

## 상세 문서

| 단계 | 문서 |
|---|---|
| ① 수집 baseline | [measurements/M0.md](measurements/M0.md) |
| ② 배치 적재 | [measurements/M1.md](measurements/M1.md) |
| ③ 순차 저장 | [measurements/M2.md](measurements/M2.md) |
| ④ 워커 병렬화 | [measurements/M2-par.md](measurements/M2-par.md) |
| ⑤ 지속 적재 | [measurements/M2-sustain.md](measurements/M2-sustain.md) |
| ⑥ 읽기 경로 쿼리 | [measurements/M4a.md](measurements/M4a.md) |
| ⑦ 실시간 fan-out | [measurements/M4b.md](measurements/M4b.md), 원본 [M4b-raw/](measurements/M4b-raw/) |
| ⑧ MQTT 수집 경로 | [measurements/M-MQTT.md](measurements/M-MQTT.md), 원본 [M-MQTT-raw/](measurements/M-MQTT-raw/) |
| ⑨ HTTP 인입 상한 | [measurements/M-http-capacity.md](measurements/M-http-capacity.md) |
| ⑩ 전 구간 통합 소크 | [measurements/M-e2e-soak.md](measurements/M-e2e-soak.md) |
| 디스크 특성화 | [measurements/disk-baseline.md](measurements/disk-baseline.md) |
