# PostgreSQL HA 아키텍처 표준 재검토

| 항목 | 내용 |
| :--- | :--- |
| **문서 목적** | 차년도 대용량 신규 서비스(연간 20TB 기준) 대비 PostgreSQL HA 표준 재검토 및 유관 부서 협의 |
| **작성 / 작성일** | 김민규 (IT기획실) / 2026-12-16 |
| **상태 / 검토 기한** | 검토 요청 (방향성 확정 전) / [2026-12-31] |
| **검토 기준** | 물리 DB 2대(24 Core / 128GB RAM, Active/Standby), 연간 순증 약 20TB, 존 간 네트워크 1Gbps |
| **검토 결론** | **Patroni + etcd 기반 HA 구조로 전환 제안** (데이터 트래픽 DB 직결, 제어/데이터 경로 분리, 공용 etcd 기반 확장) |

---

## 1. 검토 배경 및 경과

### 1.1 기존 전사 표준(PgPool-II) 선정 배경

기존 PostgreSQL 전사 표준은 기존 운영 팀의 규격을 참고해 **PgPool-II + Streaming Replication** 기반으로 수립했습니다.

- **선정 사유:** 애플리케이션 수정 없이 단일 VIP HA, Read/Write 자동 분산, 커넥션 풀링, 자동 페일오버를 한 번에 처리할 수 있음
- **재검토 사유:** 초기 검토는 기능 편의성 위주로 진행되어, **대용량 데이터 적재 시 발생하는 네트워크 대역폭과 피크 시간대 트래픽 집중도를 정량적으로 검토하지 못함**

### 1.2 배치 구조 검토 경과

| 단계 | 검토 안 | 구성 방식 | 검토 결과 및 한계 |
| :---: | :--- | :--- | :--- |
| **1안** | **HCI VM 배치** (조건부) | 물리 DB를 HCI와 동일 대역에 수용 가능하다는 전제 하에 PgPool-II를 HCI VM에 배치 | 전제 미충족(물리 DB는 DB 존 배치가 기본 구조). 타 대역 배치 시 **존 간 1G 회선 병목, 쿼리당 지연 가산, 헬스체크가 포화 회선을 경유**하는 문제 확인 |
| **차안** | **컴바인(Combine) + Witness** | 물리 DB 2대에 PostgreSQL + PgPool-II 병설(cgroup 격리) + Witness 서버 1대로 3노드 워치독 쿼럼 | 3노드 쿼럼과 별도 프록시 서버 문제는 해결되나, **DB 서버 내 SQL 파싱 CPU/네트워크 I/O 경합** 잔존. 존 간 1G 병목과 복구 시간(RTO) 문제는 배치 형태와 무관하게 그대로 |
| **병행 논의** | **역할 분리 재검토** | DB 계층은 자동 페일오버 전담, R/W 분리 등 나머지는 앱 단 구현 | 전 서비스에 L7 프록시를 일괄 적용하는 대신, 리소스 효율과 PostgreSQL 생태계 표준 관점에서 **Patroni + etcd 전환** 논의 도출 (본 문서 4장 대안의 출발점) |

> **핵심 제약:** 어떤 배치 형태를 택하더라도 앱-DB 간 트래픽 자체는 존 간 1G 회선을 1회 통과하므로, 배치 구조 조정만으로는 대역폭 문제가 해결되지 않습니다. 이것이 표준 자체를 재검토하게 된 핵심 이유입니다.

---

## 2. 트래픽 및 운영 리스크 검토 (연간 20TB 기준)

### 2.1 적재량 기준 네트워크 대역폭 역산

**산정 가정 (실측 전 임시값):** 피크 1시간에 일 물량의 20% 집중, Read:Write 비율 5~10배(전송 바이트 기준, 일반 OLTP 성향), 순간 버스트 계수 3.5배. 가정값은 운영 DB 실측으로 대체 가능하며 방법은 부록 A.3 참조.

| 산출 단계 | 계산 기준 | 산출 수치 | 비고 |
| :--- | :--- | :---: | :--- |
| **1. 일평균 쓰기 적재량** | 20,480GB ÷ 365일 | **약 56.1 GB/일** | 인덱스, WAL 제외 순증 기준 |
| **2. 피크 시간대 쓰기 유입** | 56.1GB x 20% (1시간 집중) | **약 11.2 GB/시** (약 3.1 MB/s) | 초당 약 25 Mbps. WAL 복제 트래픽은 DB 존 내부라 존 간 회선 미가산 |
| **3. 피크 시간대 읽기 조회** | 3.1 MB/s x (5~10배) | **15.5~31.0 MB/s** | 초당 124~248 Mbps (가정값) |
| **4. 순간 버스트(Burst)** | (124~248 Mbps) x 3.5 | **434~868 Mbps** | 정산/배치/대량 조회 시. **존 간 회선에 발생하는 근본 물량** |
| **5. 프록시 왕복 부하 (x2)** | 별도 프록시 서버 NIC 기준 RX + TX | **868~1,736 Mbps** | 1Gbps 실효 한계(800~850 Mbps) 명확 초과 |

> **2배수가 발생하는 지점:** PgPool-II가 **별도 서버에 배치된 경우** 프록시 서버 NIC는 DB로부터 수신(RX)과 앱으로 송신(TX)을 동시에 처리합니다. 컴바인 모드(DB 서버 병설)에서는 DB-PgPool 구간이 서버 내부에서 처리되어 이중 전송은 완화되나, 읽기 분산으로 standby 조회를 primary 서버가 경유할 때 해당 NIC 부하가 다시 증가하고, 4단계의 존 간 회선 물량은 어느 배치에서나 동일합니다.

### 2.2 회선 포화 시 장애 시나리오

기존 표준에 헬스체크(30초 주기 / 10초 타임아웃 / 3회 재시도)가 지정되어 있더라도, 1Gbps 회선 자체가 포화되면 헬스체크 패킷까지 지연되거나 유실되어 불필요한 페일오버와 장시간 복구로 이어질 수 있습니다.

```mermaid
flowchart LR
    A["연간 20TB 적재<br/>(일 평균 56GB)"] --> B["피크 시간대 순간 Burst<br/>434~868 Mbps"]
    B --> C["PgPool-II L7 중계<br/>RX+TX 2배 증폭<br/>(최대 ~1.7 Gbps)"]
    C --> D["1Gbps 회선 포화<br/>패킷 지연 및 드롭"]
    D --> E["헬스체크 타임아웃<br/>정상 Primary 오판<br/>(False Failover)"]
    E --> F["토폴로지 역전 후<br/>WAL 순환으로<br/>구 primary 재편입 불가"]
    F --> G["스탠바이 전체 재구축<br/>(pg_basebackup)<br/>1G 기준 RTO 약 2일+"]

    style C fill:#fff3cd,stroke:#d39e00,color:#000
    style D fill:#f8d7da,stroke:#dc3545,color:#000
    style E fill:#f8d7da,stroke:#dc3545,color:#000
    style G fill:#dc3545,stroke:#a71d2a,color:#fff
```

> **복구 시간(RTO) 산출 근거:** 장애 후 구 Primary를 `pg_rewind`로 바로 재편입하지 못하고, 대량 쓰기 중 WAL이 순환되어 전체 재구축(`pg_basebackup`)이 필요한 상황이면 1Gbps 실효 속도(약 100 MB/s) 기준으로 20TB 전송에만 **약 57시간(2일 이상)**이 소요됩니다.

### 2.3 판정 임계치

담당자가 자기 서비스를 즉시 판정할 수 있는 기준입니다.

| 조건 | 판정 |
| :--- | :--- |
| 피크 시간대 Read/Write 합산이 존 간 회선에서 400 Mbps 초과 | 1G 환경 부적합 (별도 프록시 서버 경유 시 프록시 NIC 왕복 800 Mbps 돌파) |
| 10MB 이상 결과셋 조회가 초당 수 건 동시 실행 | 순간 회선 점유로 헬스체크 지연, 오탐 페일오버 유발 가능 |
| 스탠바이 전체 재구축 시 2일 이상 복구 불가 허용 여부 | RTO 요구 수준에 따라 구성 재검토 |

---

## 3. 아키텍처 트래픽 경로 비교

PgPool-II는 쿼리와 결과 데이터(Data Plane)가 모두 프록시를 거치지만, Patroni + etcd는 상태 감시와 리더 선출(Control Plane)만 분리되어 있어 데이터 트래픽이 DB로 직접 전달됩니다.

```mermaid
flowchart TB
    subgraph PGPOOL["기존안: PgPool-II (L7 프록시 경유, 데이터 2배수 중계)"]
        direction LR
        APP1["WAS / App"] <-->|"1. 쿼리/결과셋"| P1["PgPool-II<br/>L7 SQL 파싱 + 버퍼 복사"]
        P1 <-->|"2. DB 중계 (RX+TX)"| DB1["PostgreSQL<br/>Primary / Standby"]
    end

    subgraph PATRONI["제안안: Patroni + etcd (데이터 직결 + 제어 분리)"]
        direction LR
        APP2["WAS / App<br/>필요 시 DataSource R/W 분리"] <-->|"데이터 트래픽 직결<br/>(L4 / HAProxy 경유)"| DB2["PostgreSQL + Patroni<br/>Primary / Standby"]
        DB2 -.->|"소량의 상태 갱신만 통신<br/>(데이터 미경유)"| ETCD["공용 etcd 클러스터<br/>3노드 과반수 쿼럼"]
    end

    style P1 fill:#fff4e6,stroke:#d97706,color:#92400e
    style DB2 fill:#e6f4ea,stroke:#1e8e3e,color:#137333
    style ETCD fill:#e8f0fe,stroke:#1a73e8,color:#174ea6
```

**구조 사실 정리:**

- **존 간 1G 회선은 배치 형태와 아키텍처와 무관하게 결과셋을 1회 통과**합니다. Patroni 전환으로 사라지는 것은 프록시의 이중 전송(x2)과 데이터 경로 내 헬스체크이지, 앱-DB 간 물량 자체가 아닙니다. 따라서 1G 회선의 병목 대책은 5.3절에서 별도로 다룹니다
- **WAL 스트리밍은 DB 존 내부 트래픽**이므로 존 간 회선 산정에서 제외합니다 (DB 서버 NIC 산정에는 포함)
- etcd에는 데이터가 통과하지 않으므로 통신량은 Patroni 상태 갱신 수준에 불과합니다

---

## 4. 개선 대안 비교

| 비교 항목 | 대안 1: PgPool-II 유지 + 10G 증설 | **대안 2: Patroni + etcd 전환 (제안)** | 대안 3: 규모별 트랙 이원화 | 대안 4: 최소 구성 (프록시 단일) |
| :--- | :--- | :--- | :--- | :--- |
| **구성 방식** | 컴바인 모드 + Witness 3노드 쿼럼 + **존 간 10G 증설** | DB 2대에 Patroni 병설 + **소형 공용 etcd 3노드** + L4/HAProxy 연동 | 중소규모(Track A: PgPool-II) / 대용량(Track B: Patroni + etcd) 병행 | DB 2대에 PostgreSQL만 설치, 별도 서버 1대에 PgPool-II 단일 인스턴스 |
| **네트워크 부하** | 증설로 해결 | **프록시 이중 전송 소멸로 부하 절반** | 트랙별 상이 | 전 트래픽이 서버 1대 NIC에 집중 |
| **오탐 Failover 리스크** | 잔존 (튜닝으로 완화만 가능) | **제거 (데이터/감시 경로 분리)** | Track A 잔존 / Track B 제거 | 회선 포화형은 경감 (헬스체크가 존 내부 수행 시) |
| **애플리케이션 영향** | 없음 (단일 VIP R/W 자동 분산) | 읽기 분산 필요 시 **앱 단 DataSource 분리** | 트랙별 가이드 이원화 | 없음 |
| **프록시/제어 계층 HA** | 3노드 쿼럼 유지 | 해당 없음 (프록시 부재, Patroni는 노드별 상주) | 혼재 | **없음 (단일 장애점)** |
| **전사 확장성** | 클러스터마다 프록시 자원 추가 | **공용 etcd 3대 1회 구축**으로 DB만 추가 | 2종 HA 체계 병행 관리 부담 | 클러스터마다 프록시 1대 추가 |
| **적용 대상** | 기존 표준 유지가 최우선이고 증설 가능한 경우 | 대용량/신규 표준 서비스 | 기존 PgPool 서비스 소급 전환 부담이 큰 경우 | **개발/테스트, 단기 전환기 한정 (운영 표준 부적합)** |

**대안 4 보완 설명 (단일 프록시 구성의 정확한 트레이드오프):**

```mermaid
flowchart LR
    subgraph DBZ["DB 존"]
        PRX["PgPool-II 단일 인스턴스<br/>별도 서버 1대"]
        PGM["PostgreSQL Primary"]
        PGS["PostgreSQL Standby"]
    end
    APP["애플리케이션"] ==> PRX
    PRX --> PGM
    PRX -->|"SELECT 부하분산"| PGS
    PGM -.->|"WAL 복제"| PGS
```

- **유지되는 것:** 백엔드 자동 페일오버(`failover_command`는 인스턴스 1개로도 수행), 커넥션 풀링, R/W 분산. DB 서버 자원을 PostgreSQL에 전용(컴바인 모드의 경합 해소)
- **잃는 것:** PgPool 인스턴스가 하나뿐이므로 **프록시 계층의 이중화가 없습니다.** 해당 서버 장애 시 PostgreSQL은 정상이어도 서비스가 전면 단절되며, 워치독 쿼럼을 구성할 상대가 없어 Witness로서의 정족수 역할도 소멸합니다(서비스 가용성 = 서버 1대의 가용성). 존 간 1G 병목과 20TB 재구축 RTO는 그대로 남습니다
- **운영 표준 부적합 사유:** 사내 표준 문서는 PgPool 단일 구성(SPOF)을 금지하고 2대 이상 이중화를 원칙으로 하므로, 본 구성은 운영 서비스에 적용하지 않습니다

---

## 5. 최종 제안 (대안 2) 및 설계 기준

차년도 신규 사업 서비스부터 적용할 PostgreSQL HA 표준으로 **대안 2(Patroni + etcd)** 를 제안하며, 기존 PgPool-II 기반 서비스의 전환 여부와 중소 규모 예외 범위(대안 3 활용)는 담당자 협의로 확정합니다.

### 5.1 대안 2를 선택한 이유

1. **운영 체계 단순화:** 두 가지 HA 방식을 병행하면 장애 대응 절차와 모니터링 포인트가 이원화됩니다. PostgreSQL 생태계의 사실상 표준인 Patroni + etcd로 통일하는 것이 장기 관리 효율에 유리합니다
2. **리소스 효율 및 장애 요인 제거:** L7 프록시 제거로 네트워크 부하가 절반이 되고 DB 자원을 PostgreSQL에 전용할 수 있습니다. 특히 감시 경로와 데이터 경로가 분리되어 **회선 포화로 인한 오탐 페일오버를 차단**하며, 오탐으로 인한 불필요한 토폴로지 역전과 그에 따른 20TB 재구축(약 2일 이상) 상황을 예방할 수 있습니다
3. **확장 용이성:** etcd에 데이터 트래픽이 지나가지 않으므로 소형 3노드만 1회 구축하면, 향후 현금(운영/장애), 주차, 키오스크, 전기차 등 물리 DB 클러스터 추가 시 DB 서버만 증설하여 일관되게 확장할 수 있습니다

### 5.2 etcd 배치 기준 (DB 존 과반수 배치 필수)

etcd 3노드를 전부 타 대역(HCI VM)에 두면 존 간 네트워크가 일시 단절될 때 DB 존의 Patroni가 정족수(Quorum)를 상실합니다. Patroni는 Split-Brain 방지를 위해 etcd 연결 유실 시 **정상 Primary도 읽기 전용으로 강등**하므로, 존 간 통신 장애가 곧 DB 쓰기 중단으로 이어집니다.

```mermaid
flowchart TB
    subgraph BAD["비권장: etcd 3노드 모두 HCI VM 배치"]
        direction LR
        B_DB["DB 존<br/>Primary + Patroni"] -- "존 간 단절 발생" --- B_ETCD["HCI 존<br/>etcd 1, 2, 3"]
        B_DB --> B_RES["Quorum 상실 (0/3)<br/>Primary 쓰기 전면 차단"]
    end

    subgraph GOOD["적정 구성: etcd 과반수(2대) DB 존 배치"]
        direction LR
        G_DB["DB 존<br/>Primary/Standby + Patroni<br/>etcd 1, 2 (과반수)"] -- "존 간 단절 발생" --- G_HCI["HCI 존<br/>etcd 3"]
        G_DB --> G_RES["DB 존 단독 Quorum 유지 (2/3)<br/>서비스 지속"]
    end

    style B_RES fill:#fde8e8,stroke:#e02424,color:#9b1c1c
    style G_RES fill:#e6f4ea,stroke:#1e8e3e,color:#137333
```

**DB 존 내 배치 옵션:**

- **(표준)** DB 존 내 소형 전용 노드 2대 + HCI VM 1대
- **(서버 제약 시)** 물리 DB 2대에 etcd 병설 + HCI VM 1대. 단, etcd는 디스크 fsync 지연에 민감하므로 데이터 경로(`/var/lib/etcd`)는 **DB I/O와 분리된 별도 물리 SSD/NVMe 마운트가 필수**입니다

### 5.3 리소스 스펙 및 사전 확인 사항

| 구분 | 설계 및 확인 기준 |
| :--- | :--- |
| **etcd 노드 적정 스펙** | 노드당 4 Core / 8GB RAM / 100~200GB 전용 NVMe 또는 Enterprise SSD. 용량보다 디스크 fsync 지연 p99 10ms 미만 확보가 중요 (etcd 공식 하드웨어 가이드 범위 내) |
| **L4 스위치 헬스체크** | 아래 세부 3항목 사전 확인 필요. 미지원 시 경량 HAProxy 병용 |
| **1G 네트워크 병행 대책** | 아키텍처 전환만으로 순수 피크 트래픽(434~868 Mbps)의 1G 한계가 완전히 풀리지는 않으므로 다음을 인프라 로드맵에 별도 반영: (a) 대용량 배치/통계 작업의 피크 외 시간대 스케줄링 분산, (b) 배치 수행 서버의 DB 존 인접 배치 또는 전용 링크 검토, (c) 존 간 백본 10G 증설 |

**L4 헬스체크 사전 확인 세부 항목 (네트워크 담당자 전달용):**

1. 서비스 포트(`5432`)와 헬스체크 포트(`8008`)의 분리 지정 가능 여부
2. HTTP `GET /primary` 응답 코드 기반 상태 판별 가능 여부 (200 = 정상 Primary, 503 = 그 외)
3. 백엔드 다운 판정 시 기존 `5432` TCP 세션의 즉시 종료(RST) 지원 여부. DSR(Direct Server Return) 모드에서는 세션 종료가 불가하므로 운용 모드 확인 포함

> 참고: Patroni 공식 배포 haproxy.cfg는 이 세 가지를 `check port 8008`(포트 분리), HTTP 상태 기반 체크, `on-marked-down shutdown-sessions`(세션 종료)로 구현하는 예시를 제공합니다.

---

## 6. 유관 부서 확인 및 협의 사항

각 팀 담당자와 아래 내용을 확인한 뒤, 표준 가이드 개정과 세부 구축 계획을 정리할 예정입니다.

| 담당 영역 | 확인 및 협의 사항 |
| :--- | :--- |
| **사업 / 개발팀** | 신규 서비스의 R/W 트래픽 비율과 읽기 분산 필요 여부 확인. 읽기 분산 필요 시 애플리케이션(DataSource) 단 R/W 접속 분리 적용 가능 여부 |
| **IT 운영실** | L4의 Patroni 헬스체크 지원 여부 확인 (5.3절 세부 3항목: 체크 포트 분리, HTTP 상태 판별, 다운 시 세션 종료). DB 존 내 etcd 과반수(2노드) 배치 방식 협의 (전용 소형 서버 vs 물리 DB 별도 디스크 병설). 대용량 배치 트래픽의 피크 분산 및 배치 경로 검토, 존 간 백본 10G 증설 일정 협의 |
| **개발실 / IT기획실** | Patroni + etcd 단일 표준 전환 시 운영/모니터링 방식과 장애 대응(Switchover/Failover) 절차 합의 |

**서비스별 확인 표 (회신 요망):**

| 서비스 | 연 예상 데이터 증가량 | 읽기 분산 앱 단 구현 가능 | 읽기 분산 없이 Primary 단일 접속 운영 가능 | 피크 시간대 특이사항 (정산/배치) | RTO/RPO 요구 수준 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [서비스명] | | | | | |
| [서비스명] | | | | | |

---

## 부록 A. 산정 근거 상세

### A.1 단위 환산 기준

- 20TB/년 = 20,480GB / 365일 = 56.1 GB/일
- 1Gbps 이론 125 MB/s, 실효 100~110 MB/s (약 800~880 Mbps)
- 20TB 전송 소요(1G 실효 기준): 약 55~61시간

### A.2 PgPool-II 공식 자원 산식 (공식 문서 기준)

| 리소스 | 산식 | 비고 |
| :--- | :--- | :--- |
| 공유 메모리 | 10 + num_init_children x max_pool x 0.02 (MB) | 기본값 32/4 예시 12.6 MB. 4.1 이후 relcache용 128 MB 추가 고려 |
| 프로세스 메모리 | num_init_children x 0.16 (MB) | 기동 시 최소치. 운영 전 실측 필요 (공식 문서 명시) |
| 백엔드 연결 상한 | num_init_children x max_pool (x2, 쿼리 취소 필요 시) <= PostgreSQL max_connections - superuser_reserved_connections | 공식 문서 산식 |
| 디스크 | 산식 없음 (로그 외 트래픽 미발생) | 고속 디스크 불요 |
| 네트워크 | 공식 산식 없음 | 초당 쿼리 수 x 평균 결과셋 크기 x 2 (RX+TX)로 자체 산출 |

### A.3 가정값의 실측 대체 수단

| 목적 | 방법 |
| :--- | :--- |
| 네트워크 전송량 실측 (RX/TX) | `sar -n DEV`, `ip -s link`, 스위치 포트 카운터 |
| 순수 쓰기·WAL 생성량 측정 | `pg_stat_wal` 뷰 (PostgreSQL 14+), `pg_wal_lsn_diff()` 함수 |
| 대량 반환 쿼리 식별 | `pg_stat_statements`의 `rows` 상위 조회 (행 수 기반. 결과셋 바이트 컬럼은 존재하지 않음) |
| PgPool-II 프로세스 자원 | `ps -o pid,ppid,rss,cmd -C pgpool` |
| Patroni 클러스터 상태 | `curl http://node:8008/cluster` |
| etcd 상태 | `etcdctl endpoint status --cluster -w table` |

## 부록 B. 참고 자료

- PgPool-II 공식 문서 - Resource Requirement (메모리/디스크 산식): https://www.pgpool.net/docs/47/en/html/resource-requirement.html
- PgPool-II 공식 문서 - Connection Settings: https://www.pgpool.net/docs/47/en/html/runtime-config-connection.html
- Patroni 공식 문서: https://patroni.readthedocs.io/en/latest/
- etcd 공식 문서 - Hardware Guide: https://etcd.io/docs/v3.7/op-guide/hardware/
- PostgreSQL 16 공식 문서 - High Availability, Load Balancing, and Replication: https://www.postgresql.org/docs/16/high-availability.html
- 사내 자료: PostgreSQL 표준 문서, 클러스터 구축 런북 (IT기획실 보관)