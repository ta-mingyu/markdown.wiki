# CDC DR 아키텍처 검토 보고서

> **대상 시스템**: IDC Db2 → Kafka Connect(Debezium ASNCDC) → PostgreSQL CDC 파이프라인
> **검토 배경**: 리더십이 "IDC와 동일한 세트를 AWS에 구성하여 DR을 구축"하려는 계획에 대한 현실성 및 베스트 프랙티스 검토
> **작성일**: 2026-07-02

---

## 1. 현재 IDC 구성 현황

### 1.1 네트워크/서버 구성

| 구분 | 항목 | 값 |
|------|------|-----|
| DMZ망 | Kafka Cluster + Kafka Connect 노드 | `10.52.2.39-42` (t-test-kube-workernode01-04) |
| DB망 | Db2 TestDB Server (Source) | `10.61.105.85` (port `50000`) |
| DB망 | PostgreSQL TestDB Server01-03 (Sink) | `10.61.105.63-65` (port `5432`) |
| 방화벽 | DMZ ↔ DB망 허용 포트 | Db2 `50000` / PgSQL `5432` |

### 1.2 CDC 구성

- **CDC 커넥터**: Debezium Db2 Connector
- **캡처 방식**: ASNCDC UDF 방식 (SQL Replication 기반)
  - Db2 내장 SQL Replication 기능의 capture/apply 메커니즘을 활용
  - ASNCLP 스크립트로 스키마 등록, capture/apply 컨트롤 테이블 구성
  - **IIDR(InfoSphere Data Replication) 라이선스 불필요** (Db2 엔진 자체 기능 사용)
- **데이터 흐름**: Db2(`50000`) → Kafka Connect(ASNCDC 캡처) → Kafka 토픽 → JDBC Sink → PostgreSQL(`5432`)

### 1.3 현재 IDC CDC 파이프라인

```mermaid
flowchart LR
    subgraph DMZ["IDC DMZ망 (10.52.2.x)"]
        KC["Kafka Cluster<br/>3~5 broker"]
        KConn["Kafka Connect<br/>Debezium Db2 Connector<br/>ASNCDC (SQL Replication)"]
    end

    subgraph DBNet["IDC DB망 (10.61.105.x)"]
        DB2["Db2 (Source)<br/>10.61.105.85<br/>:50000"]
        PG1["PostgreSQL 01<br/>10.61.105.63<br/>:5432"]
        PG2["PostgreSQL 02<br/>10.61.105.64<br/>:5432"]
        PG3["PostgreSQL 03<br/>10.61.105.65<br/>:5432"]
    end

    DB2 -- "CDC 캡처 (LSN/로그)" --> KConn
    KConn <--> KC
    KC -- "적재 :5432" --> PG1
    KC -- "적재 :5432" --> PG2
    KC -- "적재 :5432" --> PG3

    FW["🔥 방화벽 허용<br/>Db2 50000 / PgSQL 5432"]
    FW -.- DBNet
```

### 1.4 CDC 체인의 DR 설계 핵심 제약

CDC 파이프라인 DR은 **맨 앞의 소스(Db2)가 먼저 복제**되어야 의미가 있다. AWS에 CDC 스택만 세우고 캡처할 Db2가 없으면 그 스택은 빈 껍데기이며, 이는 DR이 아니다.

---

## 2. DR 방안 3가지 비교

### 방안 A: 스택 미러링 (리더십 제안) — ⚠ 비권장

**개념**: IDC와 동일한 구성(Db2, Kafka, Kafka Connect, PostgreSQL)을 AWS에 그대로 구축

#### 아키텍처

```mermaid
flowchart LR
    subgraph IDC["IDC (Primary)"]
        ID1["Db2 (Source)<br/>10.61.105.85"]
        ID2["Kafka Cluster<br/>+ Kafka Connect"]
        ID3["PostgreSQL<br/>10.61.105.63-65"]
        ID1 -- "CDC" --> ID2
        ID2 -- "적재" --> ID3
    end

    subgraph AWS["AWS (DR)"]
        AD1["Db2 ?<br/>⚠ 소스 복제 미정"]
        AD2["Kafka Cluster<br/>+ Kafka Connect"]
        AD3["PostgreSQL<br/>AWS RDS/EC2"]
        AD1 -- "CDC" --> AD2
        AD2 -- "적재" --> AD3
    end

    ID1 -. "복제전략 ?" .-> AD1
```

#### 문제점

1. **소스 복제 전략 미정 = DR 무의미**
   - AWS Db2가 IDC Db2의 HADR standby가 아니라면, 두 DB의 데이터가 서로 다름
   - AWS CDC가 캡처하는 데이터가 IDC와 다르면 → DR이 아닌 "또 하나의 독립 CDC 환경"

2. **ASNCDC 정합성 문제**
   - ASNCDC는 Db2 내부의 SQL Replication capture/apply 큐(컨트롤 테이블)를 기반으로 동작
   - HADR standby 전환 시 이 capture/apply 상태가 primary와 정합하지 않으면 CDC가 깨지거나 중복/누락 발생
   - 단순 HADR 로그 셰핑만으로 ASNCDC 상태 이관이 자동 보장되지 않음

3. **Kafka Connect offset 이관**
   - CDC 커넥터는 LSN/로그 위치로 "어디까지 읽었나"를 추적
   - IDC → AWS 장애전환 시 AWS 커넥터가 offset을 알아야 하는데, 이 이관 절차가 정의되어 있지 않으면 중복/누락 발생

4. **Split-brain 위험**
   - 두 파이프라인이 동시에 운영되면 중복 적재, 데이터 루프, 순서 꼬임 발생

5. **비용 vs 효과**
   - AWS에 idle 스택을 상시 띄워두면 비용만 발생
   - 실제 전환 프로시저(offset 이관, HADR 인수, PgSQL 전환)가 검증되지 않으면 장애 시 손도 못 댐
   - "DR 세팅했다"는 보고는 올라가나 실제 RTO/RPO는 미측정 상태가 되기 쉬움

#### 평가

| 항목 | 평가 |
|------|------|
| RTO | 빠른 것처럼 보이나 실제 미검증 |
| RPO | 미정 (소스 복제 전략 없으면 의미 없음) |
| 비용 | AWS idle 스택 상시 운영 = 고비용 |
| 복잡도 | split-brain 방지, offset 이관, ASNCDC 정합성 = 고복잡도 |
| 권장 | **비권장** |

---

### 방안 B: Kafka MirrorMaker 2 — ✓ 강력 권장 (업계 정석)

**개념**: IDC에서만 CDC 캡처, Kafka 토픽 자체를 AWS로 복제. AWS에는 Db2 및 ASNCDC 불필요.

#### 아키텍처

```mermaid
flowchart LR
    subgraph IDC["IDC (CDC 단일 캡처 지점)"]
        direction TB
        I1["Db2 (Source)<br/>10.61.105.85"]
        I2["Kafka Connect<br/>ASNCDC"]
        I3["Kafka Cluster<br/>(CDC 토픽)"]
        I4["PostgreSQL<br/>10.61.105.63-65"]
        I1 -- "CDC" --> I2
        I2 -- "produce" --> I3
        I3 -- "적재" --> I4
    end

    MM2["Kafka MirrorMaker 2<br/>(토픽 복제)"]

    subgraph AWS["AWS (DR · CDC 캡처 없음)"]
        direction TB
        A1["Kafka Cluster<br/>(복제본 토픽)"]
        A2["Kafka Connect<br/>Sink 전용 (JDBC)"]
        A3["PostgreSQL<br/>RDS / EC2"]
        A1 -- "consume" --> A2
        A2 -- "적재" --> A3
    end

    I3 -- "토픽 복제" --> MM2
    MM2 -- "복제" --> A1
```

#### 작동 방식

1. IDC에서만 Db2 → Kafka Connect(ASNCDC) → Kafka Cluster로 CDC 캡처
2. Kafka MirrorMaker 2(MM2)가 IDC Kafka 토픽을 AWS Kafka로 복제
   - 토픽, 파티션, 오프셋, ACL을 자동 변환
3. AWS Kafka Connect는 복제된 토픽에서 consume하여 AWS PostgreSQL에 적재
4. AWS에는 **Db2, ASNCDC, IIDR 모두 불필요**

#### 장점

1. **CDC 캡처 단일 지점**: IDC 1곳만 캡처 → split-brain 원천 차단
2. **offset 이관 문제 회피**: CDC LSN이 아닌 Kafka offset 기반. IDC 장애 시 AWS Kafka의 offset부터 즉시 소비 재개
3. **AWS 복잡도 감소**: Db2, ASNCDC, IIDR 라이선스/설정 불필요
4. **자동 변환**: MM2가 토픽명 변환, 오프셋 매핑, ACL 복제를 자동 처리
5. **RPO 우수**: RPO ≈ MM2 복제 지연 (수초 수준)

#### 단점/고려사항

1. **IDC Kafka Cluster 장애 시**: AWS Kafka에 복제된 데이터까지만 보존 (IDC에서 아직 Kafka에 produce하지 못한 Db2 변경분은 유실 가능)
   - 완화: IDC Kafka의 토픽 보존 기간(retention)을 넉넉히 설정
2. **Db2 자체의 DR**: 방안 B는 CDC 파이프라인 DR이지, Db2 자체 DR은 아님
   - Db2 자체 DR이 필요하면 별도로 HADR 구성 필요 (하지만 CDC DR 목적이라면 불필요)
3. **MM2 운영**: MM2 자체도 관리 포인트. 단일 장애점(SPOF)이 되지 않도록 분산 배포

#### 평가

| 항목 | 평가 |
|------|------|
| RTO | AWS Sink만 기동 → 빠름 |
| RPO | 수초 (MM2 복제 지연 수준) |
| 비용 | AWS에 Db2 불필요 → 절감 |
| 복잡도 | 낮음 (소스 단일화, offset 회피) |
| 권장 | **강력 권장** |

---

### 방안 C: 파일럿 라이트 (Db2 HADR + 대기 스택) — 조건부 권장

**개념**: AWS Db2를 HADR standby로 상시 동기화하고, Kafka/PgSQL 스택은 대기(idle) 상태로 유지. 장애 시 순차 기동.

#### 아키텍처

```mermaid
flowchart LR
    subgraph IDC["IDC (Primary · 활성)"]
        direction TB
        C1["Db2 Primary<br/>HADR active"]
        C2["Kafka + Connect<br/>ASNCDC 활성"]
        C3["PostgreSQL<br/>활성 싱크"]
        C1 -- "CDC" --> C2
        C2 -- "적재" --> C3
    end

    subgraph AWS["AWS (Standby · 대기)"]
        direction TB
        D1["Db2 Standby<br/>HADR sync ⚡"]
        D2["Kafka + Connect<br/>⏸ 대기 (중지)"]
        D3["PostgreSQL<br/>⏸ 대기 (중지)"]
        D1 -. "장애 시 CDC 재기동" .-> D2
        D2 -. "장애 시 기동" .-> D3
    end

    C1 == "Db2 HADR (로그 셰핑)" ==> D1
```

#### 장애 전환(Failover) 절차

```mermaid
flowchart TB
    F1["1. IDC 장애 감지"] --> F2["2. AWS Db2 Primary 승격<br/>(HADR 인수)"]
    F2 --> F3["3. AWS Kafka/Connect 기동<br/>+ ASNCDC 재구성"]
    F3 --> F4["4. CDC offset (LSN) 이관 후 이어서 캡처"]
    F4 --> F5["5. AWS PostgreSQL 기동<br/>(또는 IDC PgSQL 스트리밍 복제본 승격)"]
    F5 --> F6["6. 서비스 라우팅 AWS로 전환"]
```

#### 장점

1. **비용 절감**: Kafka/PgSQL 스택이 idle이므로 AWS 비용 일부 절감 (Db2 standby는 상시)
2. **RPO ≈ 0**: HADR sync 모드 사용 시 소스 DB 수준에서 RPO 0 달성 가능
3. **소스 DR 포함**: Db2 자체 DR도 함께 구축됨

#### 단점/위험

1. **ASNCDC 정합성 복잡**
   - ASNCDC는 SQL Replication capture/apply 큐를 자체 보유
   - HADR standby 전환 후 capture/apply 상태가 정합하지 않으면 CDC 깨짐
   - 단순 HADR 로그 셰핑만으로 ASNCDC 상태 자동 이관이 보장되지 않음 → 별도 검증 필요
2. **offset 이관 + 웜업 시간 = RTO 증가**
   - 장애 시 CDC 재기동, offset 정합성 확인, warm-up 시간이 RTO에 가산
3. **복잡한 전환 프로시저**
   - 자동화하지 않으면 장애 시 사람이 수동 개입해야 → RTO 보장 어려움

#### 평가

| 항목 | 평가 |
|------|------|
| RTO | HADR 인수 + CDC 웜업 시간 (중간~길음) |
| RPO | ≈ 0 (HADR sync 모드 시) |
| 비용 | 중간 (Db2 standby 상시) |
| 복잡도 | 높음 (ASNCDC 큐 정합성, offset 이관) |
| 권장 | **조건부 권장** (Db2 자체 DR이 반드시 필요한 경우) |

---

## 3. 베스트 프랙티스 (권장안)

### 3.1 권장 아키텍처: 방안 B(MM2) 기반 + 방안 C 일부 혼합

```mermaid
flowchart LR
    subgraph IDC["IDC (Primary)"]
        direction TB
        B1["Db2 Primary"]
        B2["Kafka Connect<br/>ASNCDC 캡처"]
        B3["Kafka Cluster<br/>(CDC 토픽)"]
        B4["PostgreSQL<br/>활성 싱크"]
        B1 -- "CDC" --> B2
        B2 -- "produce" --> B3
        B3 -- "적재" --> B4
    end

    MM2["Kafka MirrorMaker 2"]

    subgraph AWS["AWS (DR)"]
        direction TB
        D1["Kafka Cluster<br/>(복제본 토픽)"]
        D2["Kafka Connect<br/>(Sink/JDBC 전용)"]
        D3["PostgreSQL<br/>(RDS/EC2, standby → 승격)"]
        D1 -- "consume" --> D2
        D2 -- "적재" --> D3
    end

    B3 -- "토픽 복제" --> MM2
    MM2 -- "복제" --> D1
    B4 -. "스트리밍 복제<br/>(WAL)" .-> D3
```

### 3.2 핵심 설계 원칙

1. **소스 단일화**: CDC 캡처는 IDC 1곳에서만. AWS에 Db2/ASNCDC 배치하지 않음
2. **토픽 복제로 DR**: MM2가 IDC Kafka → AWS Kafka로 토픽 복제. CDC offset 이관 문제 회피
3. **싱크 DB 복제**: AWS PostgreSQL은 IDC PostgreSQL의 스트리밍 복제 standby로 구성
   - 장애 시 AWS PgSQL을 primary로 승격하여 즉시 사용 가능
4. **장애 전환 단순화**: IDC 장애 시 AWS Kafka에서 이미 복제된 토픽을 AWS Sink가 consume하여 AWS PgSQL에 적재. CDC LSN 이관 불필요

### 3.3 장애 전환 시나리오

| 단계 | 동작 | 소요 시간 (예상) |
|------|------|------------------|
| 1 | IDC 장애 감지 | 수분 |
| 2 | AWS PostgreSQL standby → primary 승격 | 수초~수분 |
| 3 | AWS Kafka Connect(Sink)가 복제 토픽에서 이어서 consume | 수초 (offset 보존) |
| 4 | 서비스 DNS/라우팅을 AWS로 전환 | 수분 |
| **합계 RTO** | | **10~30분 수준** |
| **RPO** | MM2 복제 지연 + IDC Kafka produce 지연 | **수초~수분** |

### 3.4 장애 전환 시퀀스

```mermaid
sequenceDiagram
    autonumber
    participant IDC as IDC (Db2/Kafka)
    participant MM2 as MirrorMaker 2
    participant AWSC as AWS Kafka Cluster
    participant AWSS as AWS Kafka Connect (Sink)
    participant AWSP as AWS PostgreSQL
    participant OPS as 운영자/DNS

    Note over IDC: 정상 운영 중
    IDC->>MM2: CDC 토픽 복제 (지속)
    MM2->>AWSC: 토픽/오프셋 복제 (지속)
    AWSC->>AWSS: consume (지속)
    AWSS->>AWSP: 적재 (지속)

    Note over IDC: ❌ IDC 장애 발생
    OPS->>AWSP: 2. standby → primary 승격
    Note over AWSS: 3. 복제 토픽 offset부터 이어서 consume (자동)
    AWSS->>AWSP: 적재 재개
    OPS->>OPS: 4. DNS/라우팅 AWS로 전환
    Note over AWSP: 서비스 정상 (RTO 10~30분)
```

### 3.5 추가 권장사항

1. **RTO/RPO 수치 목표를 먼저 확정**
   - 목표 없이 DR을 "세팅"하면 장애 때 안 돌아간다
   - 경영진에 RTO/RPO 수치를 먼저 받고 패턴을 선택해야 함

2. **IDC Kafka 토픽 보존(retention)을 넉넉히**
   - MM2 일시 장애 시에도 IDC Kafka가 변경분을 보존하도록 7일 이상 권장

3. **MM2 자체의 고가용성**
   - MM2는 분산 모드(distributed)로 배포하여 SPOF 제거

4. **정기 DR 훈련 (Game Day)**
   - 분기 1회 이상 실제 전환 훈련으로 프로시저 검증
   - "세팅해둔 DR"이 장애 때 실제로 동작하는지 확인

5. **ASNCDC 운영 참고**
   - 방안 B에서는 ASNCDC가 IDC에만 존재하므로 정합성 문제가 단순
   - 단, IDC Db2 장애 시 CDC 재개 지점(LSN) 관리는 IDC 내에서 정합성 유지 필요

---

## 4. 방안별 비교 요약

### 4.1 비교표

| 구분 | 방안 A (스택 미러링) | 방안 B (MM2) ★ | 방안 C (파일럿 라이트) |
|------|---------------------|----------------|----------------------|
| **개념** | IDC 세트를 AWS에 동일 구성 | IDC만 캡처, 토픽을 AWS로 복제 | Db2 HADR + 나머지 대기 |
| **CDC 캡처 지점** | IDC + AWS (2곳) ⚠ | IDC (1곳) ✓ | 장애 시 AWS (1곳) |
| **AWS Db2 필요** | 예 (복제 전략 미정) | **불필요** ✓ | 예 (HADR standby) |
| **ASNCDC 정합성 위험** | 높음 | 없음 ✓ | 높음 |
| **offset 이관** | 필요 ⚠ | **불필요** ✓ | 필요 ⚠ |
| **Split-brain 위험** | 높음 | 없음 ✓ | 중간 |
| **RTO** | 미검증 | 빠름 (10~30분) | 중간~길음 (HADR 인수+CDC 웜업) |
| **RPO** | 미정 | 수초~수분 | ≈ 0 (HADR sync) |
| **비용** | 고비용 (idle 스택 상시) | 절감 (Db2 불필요) | 중간 (Db2 standby 상시) |
| **복잡도** | 고복잡도 | 저복잡도 ✓ | 고복잡도 (ASNCDC 큐) |
| **권장** | ⚠ 비권장 | **강력 권장** | 조건부 (Db2 자체 DR 필요 시) |

### 4.2 의사결정 플로우차트

```mermaid
flowchart TB
    Start["DR 구축 요구"] --> Q1{"RTO/RPO 수치 목표가<br/>확정되었는가?"}
    Q1 -- "아니오" --> R1["⚠ 먼저 RTO/RPO 목표 확정<br/>(경영진 합의)"]
    R1 --> Q1
    Q1 -- "예" --> Q2{"Db2 자체 DR이<br/>필요한가?"}
    Q2 -- "아니오" --> Q3{"RPO ≈ 0 필수?"}
    Q3 -- "아니오" --> ChooseB["✓ 방안 B (MM2) 선택"]
    Q3 -- "예" --> ConsiderC["방안 C 검토<br/>(단, ASNCDC 정합성 위험)"]
    Q2 -- "예" --> Q4{"Db2 HADR 운영 여력이<br/>있는가?"}
    Q4 -- "예" --> ChooseC["방안 B + Db2 HADR 혼합<br/>(베스트 프랙티스)"]
    Q4 -- "아니오" --> Reconsider["방안 B + 별도 백업 전략"]
    ChooseB --> Done["DR 구축 + 정기 훈련"]
    ChooseC --> Done
    ConsiderC --> Done
    Reconsider --> Done
```

---

## 5. 리더십 제안에 대한 소견

리더십의 "IDC와 똑같은 세트를 AWS에 구성 = DR" 접근은 **비표준적이며 함정이 많다**.

- 외관상 완전한 대비처럼 보여 경영진이 안심하지만, 실제로는 소스 복제 전략이 정의되지 않으면 장애 시 캡처할 게 없어 DR이 무의미
- ASNCDC의 SQL Replication capture/apply 상태 정합성, Kafka Connect offset 이관, split-brain 방지 등 해결해야 할 과제가 세트 구성과는 별개로 존재
- "DR 세트를 만들었다"는 보고는 올라가지만, 실제 RTO/RPO는 아무도 측정하지 않은 상태가 되기 쉬움

**권장**: 방안 B(MirrorMaker 2) 기반으로 CDC 파이프라인 DR을 구축하고, Db2 자체 DR이 별도로 필요하다면 그 부분만 HADR로 추가 구성하는 것이 현실적이고 검증된 접근이다.

---

## 6. 다음 단계 제안

회의 전 아래 세 가지를 확답하면 방안 선택이 명확해진다:

1. **AWS Db2가 IDC Db2의 HADR standby인가, 아닌가?**
   - 아니면 → 이건 DR이 아니라 "AWS에 또 하나의 CDC 환경"이며, 용어부터 정정 필요

2. **장애 전환 시 CDC offset을 어떻게 AWS로 넘길 것인가?**
   - 답이 없으면 → 중복/누락 보장. 파일럿 라이트라도 offset 이관 절차가 설계되어야 함

3. **RTO/RPO 목표가 수치로 정해져 있는가?**
   - 정해져 있어야 패턴(A/B/C) 선택이 가능. 안 정해져 있으면 DR이 "해놓았다"의 흉내만 나게 됨
