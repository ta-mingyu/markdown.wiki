# KubeEdge Edge Side 기술 설계 보고서

## 주차장 에지 노드 상세 설계 및 구현 가이드

---

## 목차

1. [서론](#1-서론)
2. [EdgeCore 아키텍처](#2-edgecore-아키텍처)
3. [EdgeMesh Agent](#3-edgemesh-agent)
4. [네트워크 구성](#4-네트워크-구성)
5. [오프라인 자율성](#5-오프라인-자율성)
6. [유동 IP 대응](#6-유동-ip-대응)
7. [리소스 최적화](#7-리소스-최적화)
8. [데이터 처리 전략](#8-데이터-처리-전략)
9. [구현 가이드](#9-구현-가이드)
10. [부록: 설정 파일 예시](#부록-설정-파일-예시)

---

## 1. 서론

### 1.1 에지 컴퓨팅 개요

에지 컴퓨팅은 데이터를 생성하는 소스와 가까운 위치에서 처리하는 분산 컴퓨팅 패러다임입니다. 클라우드로 모든 데이터를 전송하는 대신, 에지 노드에서 실시간 처리를 수행하여 지연 시간을 줄이고 대역폭을 절약합니다.

```mermaid
flowchart TB
    subgraph Traditional["기존 방식 (Cloud-Only)"]
        S1[센서/카메라] -->|원시 데이터| C1[클라우드]
        C1 -->|결과| S1
    end
    
    subgraph Edge["에지 컴퓨팅 방식"]
        S2[센서/카메라] -->|원시 데이터| E2[에지 노드]
        E2 -->|로컬 처리| E2
        E2 -->|필터링된 데이터| C2[클라우드]
        C2 -->|제어 명령| E2
    end
    
    Traditional -.->|"지연: 100-500ms<br/>대역폭: 높음"| Edge
```

**에지 컴퓨팅의 핵심 이점**:

| 항목 | 설명 |
|------|------|
| **저지연** | 데이터를 로컬에서 처리하여 응답 시간 단축 |
| **대역폭 절약** | 원시 데이터 대신 처리된 결과만 전송 |
| **오프라인 동작** | 네트워크 단절 시에도 서비스 지속 |
| **데이터 프라이버시** | 민감 데이터를 로컬에 보관 |
| **실시간 처리** | 지연 민감 작업을 즉시 처리 |

### 1.2 주차장 시나리오

주차장 에지 노드는 다음과 같은 환경에서 동작합니다.

```mermaid
flowchart LR
    subgraph EdgeNode["에지 노드 (주차장)"]
        direction TB
        C[카메라] --> P[번호판 인식]
        S[센서] --> D[주차 감지]
        P --> A[로컬 분석]
        D --> A
        A --> E[이벤트 생성]
    end
    
    subgraph Network["네트워크 환경"]
        N1[NAT 뒤]
        N2[유동 IP]
        N3[제한된 대역폭]
        N4[불안정한 연결]
    end
    
    subgraph Cloud["클라우드"]
        CM[중앙 관리]
        DB[데이터 저장]
        AN[분석/보고]
    end
    
    EdgeNode --> Network
    Network --> Cloud
```

**주차장 에지 노드의 특성**:

| 특성 | 설명 | 기술적 함의 |
|------|------|-------------|
| **NAT 환경** | 대부분의 주차장은 사설망 사용 | 클라우드에서 직접 접근 불가 |
| **유동 IP** | DHCP 또는 LTE/5G 할당 | 고정 IP 없이 연결 유지 필요 |
| **제한된 하드웨어** | Raspberry Pi, Intel NUC 수준 | 리소스 최적화 필수 |
| **불안정한 네트워크** | 연결 단절 발생 가능 | 오프라인 자율성 필요 |
| **실시간 요구** | 번호판 인식, 주차 감지 | 저지연 처리 필요 |

### 1.3 KubeEdge 개요

KubeEdge는 Kubernetes를 확장하여 에지 컴퓨팅을 지원하는 CNCF Graduated 프로젝트입니다.

```mermaid
flowchart TB
    subgraph CloudCore["CloudCore (클라우드)"]
        CH[CloudHub<br/>WebSocket/QUIC]
        EC[EdgeController<br/>메타데이터 동기화]
        DC[DeviceController<br/>디바이스 관리]
    end
    
    subgraph EdgeCore["EdgeCore (에지)"]
        EH[EdgeHub<br/>연결 관리]
        ED[Edged<br/>컨테이너 실행]
        MM[MetaManager<br/>로컬 저장]
        DT[DeviceTwin<br/>디바이스 상태]
    end
    
    CH <-->|mTLS 터널| EH
    EC <-->|메타데이터| MM
    DC <-->|디바이스 상태| DT
```

---

## 2. EdgeCore 아키텍처

### 2.1 EdgeCore 개요

EdgeCore는 에지 노드에서 실행되는 KubeEdge의 핵심 구성 요소입니다. 경량화된 Kubelet 역할을 수행하며, 클라우드와의 통신, 로컬 메타데이터 관리, 컨테이너 실행을 담당합니다.

```mermaid
flowchart TB
    subgraph EdgeCore["EdgeCore 아키텍처"]
        direction TB
        
        subgraph Modules["핵심 모듈"]
            EH[EdgeHub]
            ED[Edged]
            MM[MetaManager]
            DT[DeviceTwin]
            SB[ServiceBus]
        end
        
        subgraph Storage["로컬 저장소"]
            SQLite[(SQLite DB)]
        end
        
        subgraph Runtime["컨테이너 런타임"]
            CRI[CRI 호환<br/>containerd/iSulad]
        end
    end
    
    EH <--> MM
    ED <--> MM
    DT <--> MM
    SB <--> MM
    MM <--> SQLite
    ED <--> CRI
```

### 2.2 EdgeHub

EdgeHub는 클라우드-에지 간 통신을 담당하는 모듈입니다.

#### 2.2.1 주요 기능

```mermaid
sequenceDiagram
    participant E as EdgeHub
    participant C as CloudHub
    participant M as MetaManager
    
    Note over E,C: 연결 수립
    E->>C: WebSocket/QUIC 연결 요청
    C->>E: TLS 핸드셰이크
    E->>C: 인증서 기반 인증
    C->>E: 연결 승인
    
    Note over E,C: 메시지 동기화
    loop 지속적 통신
        C->>E: Pod/ConfigMap 업데이트
        E->>M: 로컬 저장
        M->>E: 확인 응답
        E->>C: 상태 보고
    end
    
    Note over E,C: 하트비트
    E->>C: Heartbeat (15초 간격)
    C->>E: Heartbeat ACK
```

#### 2.2.2 EdgeHub 설정

| 설정 항목 | 기본값 | 설명 |
|-----------|--------|------|
| `heartbeat` | 15 | 하트비트 간격 (초) |
| `messageQPS` | 30 | 메시지 전송 QPS 제한 |
| `messageBurst` | 60 | 메시지 버스트 한도 |
| `reconnectInterval` | 5 | 재연결 시도 간격 (초) |
| `rotateCertificates` | true | 인증서 자동 회전 |

### 2.3 Edged

Edged는 경량화된 Kubelet으로, 에지 노드에서 컨테이너를 실행하고 관리합니다.

#### 2.3.1 Edged 아키텍처

```mermaid
flowchart TB
    subgraph Edged["Edged 모듈"]
        direction TB
        
        subgraph Input["입력"]
            PP[Pod 스펙<br/>CloudCore]
            LP[로컬 Pod<br/>MetaManager]
        end
        
        subgraph Processing["처리"]
            PS[Pod 스케줄링]
            CL[컨테이너 생명주기]
            RH[리소스 관리]
        end
        
        subgraph Output["출력"]
            CS[컨테이너 실행]
            SR[상태 보고]
        end
    end
    
    PP --> PS
    LP --> PS
    PS --> CL
    CL --> RH
    RH --> CS
    CS --> SR
```

#### 2.3.2 Edged 주요 기능

| 기능 | 설명 |
|------|------|
| **Pod 관리** | 컨테이너 생성, 시작, 중지, 삭제 |
| **리소스 모니터링** | CPU, 메모리, 디스크 사용량 추적 |
| **이미지 관리** | 컨테이너 이미지 풀, 캐싱 |
| **볼륨 마운트** | ConfigMap, Secret, HostPath 지원 |
| **노드 등록** | 클러스터에 에지 노드 등록 |
| **상태 보고** | Pod/노드 상태를 CloudCore에 보고 |

### 2.4 MetaManager

MetaManager는 에지 노드의 로컬 메타데이터를 관리합니다.

#### 2.4.1 MetaManager 구조

```mermaid
flowchart LR
    subgraph Sources["데이터 소스"]
        CC[CloudCore]
        LA[로컬 앱]
    end
    
    subgraph MetaManager["MetaManager"]
        direction TB
        MQ[메시지 큐]
        CH[캐시 계층]
        DB[(SQLite)]
    end
    
    subgraph Consumers["데이터 소비자"]
        ED[Edged]
        DT[DeviceTwin]
        SB[ServiceBus]
    end
    
    CC <--> MQ
    LA <--> MQ
    MQ <--> CH
    CH <--> DB
    DB <--> ED
    DB <--> DT
    DB <--> SB
```

#### 2.4.2 저장되는 메타데이터

| 메타데이터 유형 | 설명 | 저장 위치 |
|-----------------|------|-----------|
| **Pod 스펙** | 컨테이너 실행 정의 | SQLite |
| **ConfigMap** | 설정 데이터 | SQLite |
| **Secret** | 민감 정보 | SQLite (암호화) |
| **노드 상태** | 에지 노드 메타데이터 | SQLite |
| **디바이스 트윈** | IoT 디바이스 상태 | SQLite |

### 2.5 DeviceTwin

DeviceTwin은 IoT 디바이스의 상태를 관리하고 동기화하는 모듈입니다.

#### 2.5.1 DeviceTwin 데이터 모델

```mermaid
erDiagram
    DEVICE {
        string device_id PK
        string name
        string device_model
        string state
    }
    
    DEVICE_TWIN {
        string twin_id PK
        string device_id FK
        string property_name
        string expected_value
        string actual_value
        timestamp expected_time
        timestamp actual_time
    }
    
    DEVICE_MODEL {
        string model_id PK
        string name
        string protocol
        json properties
    }
    
    DEVICE ||--o{ DEVICE_TWIN : has
    DEVICE_MODEL ||--o{ DEVICE : defines
```

#### 2.5.2 디바이스 상태 동기화

```mermaid
sequenceDiagram
    participant S as 센서
    participant DT as DeviceTwin
    participant MM as MetaManager
    participant C as CloudCore
    
    Note over S,C: 상태 업데이트
    S->>DT: 센서 값 변경 (actual)
    DT->>MM: 로컬 저장
    DT->>C: 상태 보고
    
    Note over S,C: 원격 제어
    C->>DT: 목표 값 설정 (expected)
    DT->>S: 디바이스 제어
    S->>DT: 상태 변경 (actual)
    DT->>C: 상태 보고
```

---

## 3. EdgeMesh Agent

### 3.1 EdgeMesh 개요

EdgeMesh는 L3 네트워크 분리 환경에서 에지 노드 간 서비스 디스커버리와 통신을 가능하게 하는 서비스 메시입니다.

```mermaid
flowchart TB
    subgraph EdgeMeshAgent["EdgeMesh Agent"]
        direction TB
        
        subgraph Modules["핵심 모듈"]
            DNS[EdgeDNS<br/>로컬 DNS]
            PX[EdgeProxy<br/>트래픽 프록시]
            TN[EdgeTunnel<br/>P2P 터널]
            CT[Controller<br/>메타데이터]
        end
    end
    
    subgraph External["외부"]
        K8S[Kubernetes API]
        EN[다른 에지 노드]
        RN[릴레이 노드]
    end
    
    CT -->|메타데이터| K8S
    TN <-->|P2P/릴레이| EN
    TN <-->|릴레이| RN
    DNS -->|서비스 해석| PX
```

### 3.2 EdgeDNS

EdgeDNS는 에지 노드에서 로컬 DNS 리졸루션을 제공합니다.

#### 3.2.1 EdgeDNS 동작 원리

```mermaid
flowchart LR
    subgraph Application["애플리케이션"]
        A[Pod]
    end
    
    subgraph EdgeDNS["EdgeDNS"]
        direction TB
        LC[로컬 캐시]
        DB[서비스 DB]
    end
    
    subgraph Resolution["DNS 해석"]
        LS[로컬 서비스]
        RS[원격 서비스]
    end
    
    A -->|DNS 쿼리| EdgeDNS
    EdgeDNS -->|로컬 서비스| LS
    EdgeDNS -->|원격 서비스| RS
    LC <--> DB
```

#### 3.2.2 EdgeDNS 설정

```yaml
modules:
  edgeDNS:
    enable: true
    listenPort: 53           # DNS 리스닝 포트
    cacheDNS:
      enable: true
      autoDetect: true       # 업스트림 DNS 자동 감지
```

### 3.3 EdgeProxy

EdgeProxy는 서비스 트래픽을 프록시하고 로드 밸런싱을 수행합니다.

#### 3.3.1 EdgeProxy 동작

```mermaid
flowchart TB
    subgraph Source["트래픽 소스"]
        P[로컬 Pod]
    end
    
    subgraph EdgeProxy["EdgeProxy"]
        direction TB
        IPT[iptables 규칙]
        LB[로드 밸런서]
    end
    
    subgraph Destinations["목적지"]
        LS[로컬 서비스]
        RS[원격 서비스<br/>터널 경유]
    end
    
    P -->|서비스 IP| IPT
    IPT -->|로컬| LS
    IPT -->|원격| LB
    LB -->|EdgeTunnel| RS
```

#### 3.3.2 Hybrid Proxy 메커니즘

EdgeMesh는 kube-proxy와 공존하기 위해 iptables 체인 순서를 조정합니다.

```mermaid
flowchart TB
    subgraph Iptables["iptables NAT 테이블"]
        direction TB
        PR[PREROUTING 체인]
        EP[KUBE-PORTALS-CONTAINER<br/>EdgeMesh - 높은 우선순위]
        KP[KUBE-SERVICES<br/>kube-proxy - 낮은 우선순위]
    end
    
    subgraph Traffic["트래픽 분류"]
        CS[크로스 서브넷<br/>EdgeMesh 처리]
        LS[로컬 클러스터<br/>kube-proxy 처리]
    end
    
    PR --> EP
    EP -->|크로스 서브넷| CS
    EP -->|로컬| KP
    KP --> LS
```

### 3.4 EdgeTunnel

EdgeTunnel은 LibP2P 기반 P2P 터널링을 제공합니다.

#### 3.4.1 EdgeTunnel 통신 모드

```mermaid
flowchart TB
    subgraph EdgeA["에지 노드 A"]
        EA[EdgeMesh Agent]
    end
    
    subgraph EdgeB["에지 노드 B"]
        EB[EdgeMesh Agent]
    end
    
    subgraph Relay["릴레이 노드"]
        RN[릴레이 서버]
    end
    
    subgraph Modes["통신 모드"]
        direction LR
        M1[홀 펀칭<br/>직접 P2P]
        M2[릴레이<br/>중계]
        M3[mDNS<br/>동일 LAN]
    end
    
    EA <-->|"홀 펀칭 성공"| EB
    EA <-->|"홀 펀칭 실패"| RN
    RN <-->|"릴레이"| EB
```

#### 3.4.2 EdgeTunnel 핵심 기능

| 기능 | 설명 |
|------|------|
| **mDNS** | 동일 LAN 내 노드 자동 발견 |
| **DHT** | LAN 외부 노드 연결 요청 응답 |
| **Hole Punching** | NAT 환경에서 직접 터널 수립 |
| **Auto Relay** | 홀 펀칭 실패 시 릴레이 노드 통해 트래픽 중계 |

#### 3.4.3 EdgeTunnel 설정

```yaml
modules:
  edgeTunnel:
    enable: true
    listenPort: 20006        # P2P 터널 리스닝 포트
    transport: tcp           # 전송 프로토콜
    rendezvous: EDGEMESH_PLAYGROUND  # LibP2P Rendezvous
    relayNodes:
    - nodeName: relay-node-1
      advertiseAddress:
      - "x.x.x.x"           # 릴레이 노드 공인 IP
    maxCandidates: 5
    heartbeatPeriod: 120    # 하트비트 주기 (초)
```

---

## 4. 네트워크 구성

### 4.1 방화벽 정책

주차장 에지 노드의 방화벽은 보안을 위해 최소 권한 원칙을 따릅니다.

```mermaid
flowchart TB
    subgraph EdgeNode["에지 노드"]
        direction TB
        FW[방화벽]
        EC[EdgeCore]
        EM[EdgeMesh Agent]
    end
    
    subgraph Outbound["아웃바운드 (허용)"]
        direction TB
        O1[CloudCore:10000<br/>WebSocket]
        O2[CloudCore:10001<br/>QUIC]
        O3[CloudCore:10002<br/>인증서]
        O4[CloudCore:10003<br/>CloudStream]
        O5[CloudCore:10004<br/>Tunnel]
    end
    
    subgraph Inbound["인바운드 (제한)"]
        direction TB
        I1[EdgeMesh:20006<br/>에지 간 통신]
        I2[기타: 차단]
    end
    
    EC -->|아웃바운드| FW
    EM -->|아웃바운드| FW
    FW --> O1
    FW --> O2
    FW --> O3
    FW --> O4
    FW --> O5
    
    FW -->|인바운드| I1
    FW -->|인바운드| I2
```

### 4.2 포트 구성

#### 4.2.1 CloudCore 연결 포트

| 포트 | 프로토콜 | 용도 | 방향 |
|------|----------|------|------|
| 10000 | HTTPS/WSS | CloudHub WebSocket | Outbound |
| 10001 | QUIC | CloudHub QUIC (선택) | Outbound |
| 10002 | HTTPS | 인증서 발급 | Outbound |
| 10003 | HTTPS | CloudStream | Outbound |
| 10004 | HTTPS | Tunnel | Outbound |

#### 4.2.2 EdgeMesh 포트

| 포트 | 프로토콜 | 용도 | 방향 |
|------|----------|------|------|
| 20006 | TCP | EdgeTunnel P2P | Inbound/Outbound |
| 53 | UDP/TCP | EdgeDNS | localhost |
| 10800 | TCP | SOCKS5 Proxy (선택) | localhost |

### 4.3 아웃바운드 정책 상세

에지 노드에서 클라우드로의 아웃바운드 정책은 기본적으로 모두 허용하되, 대상을 CloudCore의 공인 IP로 제한합니다.

```mermaid
flowchart LR
    subgraph EdgeNetwork["에지 네트워크"]
        direction TB
        EN[에지 노드<br/>192.168.x.x]
    end
    
    subgraph Firewall["방화벽 규칙"]
        direction TB
        R1[규칙 1: CloudCore IP<br/>포트 10000-10004<br/>허용]
        R2[규칙 2: 그 외<br/>모든 포트<br/>차단]
    end
    
    subgraph CloudNetwork["클라우드 네트워크"]
        direction TB
        CC[CloudCore<br/>공인 IP]
    end
    
    EN --> R1 --> CC
    EN -.->|차단| R2
```

### 4.4 방화벽 설정 예시

#### iptables 규칙

```bash
# CloudCore 아웃바운드 허용
iptables -A OUTPUT -d <CLOUD_CORE_IP> -p tcp --dport 10000 -j ACCEPT
iptables -A OUTPUT -d <CLOUD_CORE_IP> -p udp --dport 10001 -j ACCEPT
iptables -A OUTPUT -d <CLOUD_CORE_IP> -p tcp --dport 10002 -j ACCEPT
iptables -A OUTPUT -d <CLOUD_CORE_IP> -p tcp --dport 10003 -j ACCEPT
iptables -A OUTPUT -d <CLOUD_CORE_IP> -p tcp --dport 10004 -j ACCEPT

# EdgeMesh 에지 간 통신 허용
iptables -A INPUT -p tcp --dport 20006 -j ACCEPT
iptables -A OUTPUT -p tcp --dport 20006 -j ACCEPT

# 기타 아웃바운드 차단 (선택적)
# iptables -A OUTPUT -j DROP
```

#### firewalld 규칙

```bash
# CloudCore 아웃바운드 허용
firewall-cmd --permanent --direct --add-rule ipv4 filter OUTPUT 0 \
  -d <CLOUD_CORE_IP> -p tcp --dport 10000:10004 -j ACCEPT

# EdgeMesh 포트 허용
firewall-cmd --permanent --add-port=20006/tcp

# 적용
firewall-cmd --reload
```

---

## 5. 오프라인 자율성

### 5.1 오프라인 자율성 개요

KubeEdge의 핵심 기능 중 하나는 클라우드 연결 단절 시에도 에지 애플리케이션이 정상 동작하는 것입니다.

```mermaid
flowchart TB
    subgraph Online["온라인 상태"]
        direction TB
        EC1[EdgeCore] <-->|연결| CC1[CloudCore]
        EC1 --> APP1[애플리케이션<br/>정상 동작]
    end
    
    subgraph Offline["오프라인 상태"]
        direction TB
        EC2[EdgeCore] -.-x|단절| CC2[CloudCore]
        EC2 --> MM2[MetaManager<br/>로컬 SQLite]
        MM2 --> APP2[애플리케이션<br/>정상 동작]
    end
    
    Online -->|연결 단절| Offline
    Offline -->|재연결| Online
```

### 5.2 오프라인 동작 메커니즘

#### 5.2.1 MetaManager와 SQLite

```mermaid
flowchart TB
    subgraph EdgeCore["EdgeCore 오프라인 동작"]
        direction TB
        
        subgraph Detection["연결 단절 감지"]
            HB[하트비트 타임아웃]
            WS[WebSocket 연결 끊김]
        end
        
        subgraph LocalMode["로컬 모드 전환"]
            MM[MetaManager]
            DB[(SQLite)]
            ED[Edged]
        end
        
        subgraph Operations["로컬 동작"]
            OP1[Pod 실행 유지]
            OP2[메타데이터 조회]
            OP3[디바이스 상태 저장]
        end
    end
    
    Detection --> LocalMode
    MM <--> DB
    MM --> ED
    ED --> Operations
```

#### 5.2.2 오프라인 시 동작

| 컴포넌트 | 오프라인 시 동작 |
|----------|------------------|
| **MetaManager** | 로컬 SQLite에서 메타데이터 조회/저장 |
| **Edged** | 로컬에 저장된 Pod 스펙으로 컨테이너 실행 유지 |
| **DeviceTwin** | 디바이스 상태를 로컬에 저장, 재연결 시 동기화 |
| **EdgeHub** | 재연결 시도 (Exponential Backoff) |

### 5.3 재연결 프로세스

```mermaid
sequenceDiagram
    participant EH as EdgeHub
    participant MM as MetaManager
    participant CH as CloudHub
    
    Note over EH,CH: 연결 단절
    EH->>EH: 하트비트 타임아웃 감지
    EH->>MM: 로컬 모드 전환
    
    loop 지수 백오프 재시도
        EH->>CH: 재연결 시도 (1s → 2s → 4s → ...)
        CH-->>EH: 연결 실패
    end
    
    Note over EH,CH: 재연결 성공
    EH->>CH: 연결 요청
    CH->>EH: 연결 승인
    EH->>CH: 로컬 상태 보고
    CH->>EH: 최신 메타데이터 전송
    EH->>MM: 메타데이터 동기화
```

#### 5.3.1 지수 백오프 알고리즘

```
재연결 시도 간격:
1s → 2s → 4s → 8s → 16s → 32s → 60s (최대)
```

### 5.4 SQLite 데이터베이스

#### 5.4.1 데이터베이스 구조

| 테이블 | 저장 내용 |
|--------|-----------|
| **meta** | Pod, ConfigMap, Secret 등 메타데이터 |
| **device** | 디바이스 정의 및 상태 |
| **device_twin** | 디바이스 트윈 속성 |
| **node** | 노드 상태 정보 |

#### 5.4.2 SQLite 위치

```
/var/lib/kubeedge/edgecore.db
```

#### 5.4.3 SQLite 최적화

```yaml
# edgecore.yaml
modules:
  metaManager:
    contextSendGroup: 5      # 메시지 배치 크기
    contextSendModule: "edgehub"
    remoteQueryTimeout: 60   # 원격 쿼리 타임아웃 (초)
```

---

## 6. 유동 IP 대응

### 6.1 Reverse Connection 패턴

에지 노드가 유동 IP 환경에서도 안정적으로 클라우드에 연결할 수 있도록 Reverse Connection 패턴을 사용합니다.

```mermaid
flowchart TB
    subgraph Cloud["클라우드 (고정 IP)"]
        direction TB
        LB[로드 밸런서<br/>EIP: x.x.x.x]
        CC[CloudCore<br/>광고 주소: x.x.x.x]
    end
    
    subgraph EdgeNodes["에지 노드 (유동 IP)"]
        direction LR
        E1[에지 노드 A<br/>IP: 유동]
        E2[에지 노드 B<br/>IP: 유동]
        E3[에지 노드 C<br/>IP: 유동]
    end
    
    E1 -->|연결 시작| LB
    E2 -->|연결 시작| LB
    E3 -->|연결 시작| LB
    LB --> CC
    
    style Cloud fill:#e1f5fe
    style EdgeNodes fill:#fff3e0
```

### 6.2 Reverse Connection 장점

| 장점 | 설명 |
|------|------|
| **NAT 친화적** | 에지가 NAT 뒤에 있어도 연결 가능 |
| **DHCP 호환** | 유동 IP 환경에서도 안정적 연결 |
| **보안 강화** | 클라우드가 에지를 직접 스캔할 필요 없음 |
| **단순한 방화벽** | 아웃바운드만 허용하면 됨 |

### 6.3 IP 변경 복구 흐름

```mermaid
sequenceDiagram
    participant E as EdgeCore
    participant N as 네트워크
    participant C as CloudCore
    
    Note over E,C: 정상 동작
    E->>C: 연결 유지 (IP: 192.168.1.100)
    
    Note over E,C: IP 변경 발생
    N->>E: DHCP 갱신 (IP: 192.168.1.200)
    E->>E: 연결 단결 감지
    
    Note over E,C: 재연결 시도
    E->>C: 재연결 요청 (새 IP)
    Note right of E: 인증서 기반 인증<br/>IP 무관
    C->>E: 연결 승인
    C->>C: 노드 엔드포인트 업데이트
    
    Note over E,C: 정상 복구
    E->>C: 상태 동기화
```

### 6.4 인증서 기반 신원 확인

에지 노드의 신원은 인증서에 의해 확인되며, IP 주소와 무관합니다.

```mermaid
flowchart TB
    subgraph Certificates["인증서 구성"]
        direction TB
        CA[CA 인증서<br/>CloudCore CA 서명]
        NC[노드 인증서<br/>CN=edge-node-name]
        PK[노드 개인키]
    end
    
    subgraph Identity["신원 확인"]
        direction TB
        V1[인증서 검증]
        V2[CN 확인]
        V3[폐기 여부 확인]
    end
    
    Certificates --> Identity
    
    style Certificates fill:#e8f5e9
    style Identity fill:#fce4ec
```

#### 6.4.1 인증서 구성

| 인증서 | 목적 | 위치 |
|--------|------|------|
| **CA Certificate** | CloudCore CA 서명 루트 인증서 | /etc/kubeedge/ca/rootCA.crt |
| **Node Certificate** | 노드별 고유 인증서 | /etc/kubeedge/certs/server.crt |
| **Node Private Key** | 노드별 개인키 | /etc/kubeedge/certs/server.key |

#### 6.4.2 인증서 자동 회전

KubeEdge는 인증서 만료 70-90% 시점에 자동 회전을 수행합니다.

```mermaid
flowchart LR
    subgraph Timeline["인증서 수명 주기"]
        direction LR
        ISS[발급] -->|70%| ROT[회전 시작]
        ROT -->|90%| ROT2[회전 완료]
        ROT2 -->|100%| EXP[만료]
    end
    
    style ROT fill:#fff9c4
    style ROT2 fill:#c8e6c9
    style EXP fill:#ffcdd2
```

---

## 7. 리소스 최적화

### 7.1 에지 디바이스 사양 권장

| 디바이스 등급 | CPU | RAM | Storage | 적합한 워크로드 |
|---------------|-----|-----|---------|----------------|
| **Entry** | 2 Core | 2GB | 32GB SD | 센서 데이터 수집, MQTT 게이트웨이 |
| **Standard** | 4 Core | 4GB | 64GB SSD | 카메라 스트림, 로컬 추론 |
| **High** | 8 Core | 8GB+ | 128GB SSD | AI 추론, 비디오 분석 |

### 7.2 EdgeCore 리소스 제한

```yaml
# EdgeCore 리소스 제한 (systemd 또는 컨테이너)
resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 100m
    memory: 128Mi
```

### 7.3 Namespace Resource Quota

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: edge-resource-quota
  namespace: parking-lot-a
spec:
  hard:
    requests.cpu: "2"          # 최대 2 vCPU 요청
    requests.memory: 4Gi       # 최대 4GB 메모리 요청
    limits.cpu: "4"            # 최대 4 vCPU 제한
    limits.memory: 8Gi         # 최대 8GB 메모리 제한
    pods: "10"                 # 최대 10개 Pod
```

### 7.4 Pod 리소스 권장 설정

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: camera-processor
  namespace: parking-lot-a
spec:
  containers:
  - name: processor
    image: parking/camera-processor:v1.0
    resources:
      requests:
        cpu: 100m      # 최소 보장
        memory: 128Mi
      limits:
        cpu: 500m      # 최대 사용
        memory: 512Mi
    env:
    - name: GOMEMLIMIT
      value: "400MiB"  # Go GC 메모리 한도
```

### 7.5 최소 하드웨어 요구사항

KubeEdge 공식 문서 기준: **256MB RAM** 장치에서도 실행 가능하도록 설계됨

---

## 8. 데이터 처리 전략

### 8.1 Edge-First 처리 원칙

```mermaid
flowchart TB
    subgraph Edge["에지 노드 (주차장)"]
        direction TB
        
        subgraph Input["데이터 소스"]
            C[카메라]
            S[센서]
            L[LPR 엔진]
        end
        
        subgraph LocalProcessing["로컬 처리"]
            P1[번호판 인식<br/>실시간]
            P2[주차 공간 감지<br/>실시간]
            P3[비디오 움직임 감지<br/>이벤트 트리거]
            P4[센서 데이터 집계<br/>배치]
        end
        
        subgraph Filter["필터링"]
            F1[이벤트 필터링]
            F2[데이터 압축]
        end
    end
    
    subgraph Cloud["클라우드"]
        direction TB
        ST[데이터 저장]
        AN[분석/보고]
        ML[ML 모델 학습]
    end
    
    Input --> LocalProcessing
    LocalProcessing --> Filter
    Filter -->|필터링된 데이터| Cloud
```

### 8.2 데이터 분류 및 처리 위치

| 데이터 유형 | 처리 위치 | 전송 주기/조건 | 대역폭 영향 |
|-------------|-----------|----------------|-------------|
| **원시 비디오** | Edge Only | 전송 안 함 | 없음 |
| **번호판 인식 결과** | Edge → Cloud | 이벤트 발생 시 | 낮음 (<1KB) |
| **주차 현황** | Edge → Cloud | 1분 간격 | 낮음 (<10KB) |
| **알림 이벤트** | Edge → Cloud | 즉시 | 낮음 (<5KB) |
| **스냅샷 이미지** | Edge → Cloud | 이벤트 시 (압축) | 중간 (100-500KB) |
| **메트릭/로그** | Edge → Cloud | 5분 배치 | 낮음 (<50KB) |

### 8.3 Edge-First 원칙 요약

1. **실시간 처리는 에지에서**: 지연 시간 민감한 작업 (번호판 인식, 주차 감지)
2. **집계 후 전송**: 원시 데이터는 로컬에서 집계하여 요약 정보만 전송
3. **이벤트 기반 전송**: 상태 변화가 있을 때만 클라우드로 전송
4. **배치 업로드**: 대용량 데이터는 네트워크 여유 시간에 배치 전송

---

## 9. 구현 가이드

### 9.1 사전 요구사항

#### 9.1.1 하드웨어 요구사항

| 항목 | 최소 | 권장 |
|------|------|------|
| CPU | 2 Core | 4 Core |
| RAM | 2GB | 4GB |
| Storage | 32GB | 64GB SSD |
| Network | 10Mbps | 100Mbps |

#### 9.1.2 OS 요구사항

| OS | 버전 | 아키텍처 |
|----|------|----------|
| Ubuntu | 20.04 LTS+ | amd64, arm64 |
| CentOS | 7/8 | amd64, arm64 |
| Raspbian | Buster+ | arm |
| openEuler | 20.03+ | amd64, arm64 |

#### 9.1.3 네트워크 요구사항

- CloudCore 공인 IP로 아웃바운드 연결 가능
- DNS 리졸루션 가능
- (선택) EdgeMesh를 위한 20006 포트 개방

### 9.2 EdgeCore 설치

#### 9.2.1 설치 단계

```mermaid
flowchart TB
    A[사전 준비] --> B[keadm 다운로드]
    B --> C[토큰 획득]
    C --> D[keadm join 실행]
    D --> E[설정 수정]
    E --> F[서비스 시작]
    F --> G[연결 확인]
```

#### 9.2.2 keadm 다운로드

```bash
# 버전 설정
VERSION=1.17.0

# amd64
wget https://github.com/kubeedge/kubeedge/releases/download/v${VERSION}/keadm-v${VERSION}-linux-amd64.tar.gz
tar -xzf keadm-v${VERSION}-linux-amd64.tar.gz
sudo mv keadm-v${VERSION}-linux-amd64/keadm/keadm /usr/local/bin/

# arm64
wget https://github.com/kubeedge/kubeedge/releases/download/v${VERSION}/keadm-v${VERSION}-linux-arm64.tar.gz
tar -xzf keadm-v${VERSION}-linux-arm64.tar.gz
sudo mv keadm-v${VERSION}-linux-arm64/keadm/keadm /usr/local/bin/
```

#### 9.2.3 컨테이너 런타임 설치 (containerd)

```bash
# containerd 설치
sudo apt-get update
sudo apt-get install -y containerd

# containerd 설정
sudo mkdir -p /etc/containerd
sudo containerd config default | sudo tee /etc/containerd/config.toml

# 서비스 시작
sudo systemctl enable containerd
sudo systemctl start containerd
```

#### 9.2.4 토큰 획득 (클라우드에서 실행)

```bash
# 클라우드에서 토큰 생성
keadm token create --duration=24h

# 출력 예시
# abcdef1234567890.abcdef1234567890
```

#### 9.2.5 EdgeCore 조인

```bash
# EdgeCore 설치 및 클러스터 조인
sudo keadm join \
  --cloudcore-ipport=<CLOUD_CORE_IP>:10000 \
  --token=<TOKEN> \
  --edgenode-name=edge-node-parking-a \
  --kubeedge-version=1.17.0 \
  --cgroupdriver=systemd
```

#### 9.2.6 설정 수정

```bash
# 설정 파일 편집
sudo vi /etc/kubeedge/config/edgecore.yaml
```

주요 설정 항목:

```yaml
modules:
  edgeHub:
    heartbeat: 15
    websocket:
      server: wss://<CLOUD_CORE_IP>:10000
    rotateCertificates: true
    
  edged:
    registerNode: true
    nodeLabels:
      edge-type: parking-lot
      location: parking-a
```

#### 9.2.7 서비스 시작

```bash
# EdgeCore 서비스 시작
sudo systemctl enable edgecore
sudo systemctl start edgecore

# 상태 확인
sudo systemctl status edgecore
```

### 9.3 EdgeMesh Agent 배포

#### 9.3.1 배포 단계

```mermaid
flowchart TB
    A[ConfigMap 생성] --> B[DaemonSet 배포]
    B --> C[서비스 확인]
    C --> D[터널 테스트]
```

#### 9.3.2 EdgeMesh 설정 ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: edgemesh-agent-config
  namespace: kubeedge
data:
  edgemesh-agent.yaml: |
    modules:
      edgeDNS:
        enable: true
        cacheDNS:
          enable: true
          autoDetect: true
      edgeProxy:
        enable: true
      edgeTunnel:
        enable: true
        listenPort: 20006
        transport: tcp
        relayNodes:
        - nodeName: relay-node-1
          advertiseAddress:
          - "<RELAY_NODE_IP>"
```

#### 9.3.3 EdgeMesh Agent DaemonSet

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: edgemesh-agent
  namespace: kubeedge
  labels:
    k8s-app: kubeedge
    kubeedge: edgemesh-agent
spec:
  selector:
    matchLabels:
      k8s-app: kubeedge
      kubeedge: edgemesh-agent
  template:
    metadata:
      labels:
        k8s-app: kubeedge
        kubeedge: edgemesh-agent
    spec:
      hostNetwork: true
      containers:
      - name: agent
        image: kubeedge/edgemesh-agent:v1.17.0
        ports:
        - containerPort: 20006
          hostPort: 20006
          protocol: TCP
        volumeMounts:
        - name: config
          mountPath: /etc/kubeedge/config
        - name: resolv
          mountPath: /etc/resolv.conf
        securityContext:
          capabilities:
            add: ["NET_ADMIN", "NET_RAW"]
      volumes:
      - name: config
        configMap:
          name: edgemesh-agent-config
      - name: resolv
        hostPath:
          path: /etc/resolv.conf
      nodeSelector:
        node-role.kubernetes.io/edge: ""
```

### 9.4 인증서 설정

#### 9.4.1 인증서 위치

```
/etc/kubeedge/
├── ca/
│   └── rootCA.crt
└── certs/
    ├── server.crt
    └── server.key
```

#### 9.4.2 인증서 자동 설정

keadm join 명령이 자동으로 인증서를 생성하고 설정합니다. 수동 설정이 필요한 경우:

```bash
# 인증서 디렉토리 생성
sudo mkdir -p /etc/kubeedge/ca
sudo mkdir -p /etc/kubeedge/certs

# CloudCore에서 인증서 복사
# (CloudCore 서버에서)
scp /etc/kubeedge/ca/rootCA.crt edge-node:/etc/kubeedge/ca/
```

### 9.5 방화벽 구성

#### 9.5.1 Ubuntu (ufw)

```bash
# CloudCore 아웃바운드 허용
sudo ufw allow out to <CLOUD_CORE_IP> port 10000 proto tcp
sudo ufw allow out to <CLOUD_CORE_IP> port 10001 proto udp
sudo ufw allow out to <CLOUD_CORE_IP> port 10002:10004 proto tcp

# EdgeMesh 포트 허용
sudo ufw allow 20006/tcp

# 방화벽 활성화
sudo ufw enable
```

#### 9.5.2 CentOS (firewalld)

```bash
# CloudCore 아웃바운드 허용
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter OUTPUT 0 \
  -d <CLOUD_CORE_IP> -p tcp --dport 10000 -j ACCEPT
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter OUTPUT 0 \
  -d <CLOUD_CORE_IP> -p tcp --dport 10002:10004 -j ACCEPT
sudo firewall-cmd --permanent --direct --add-rule ipv4 filter OUTPUT 0 \
  -d <CLOUD_CORE_IP> -p udp --dport 10001 -j ACCEPT

# EdgeMesh 포트 허용
sudo firewall-cmd --permanent --add-port=20006/tcp

# 적용
sudo firewall-cmd --reload
```

### 9.6 검증 방법

#### 9.6.1 EdgeCore 상태 확인

```bash
# 서비스 상태
sudo systemctl status edgecore

# 로그 확인
sudo journalctl -u edgecore -f

# 노드 상태 (클라우드에서)
kubectl get nodes
kubectl describe node edge-node-parking-a
```

#### 9.6.2 연결 상태 확인

```bash
# EdgeCore 연결 확인
curl -k https://localhost:10350/healthz

# WebSocket 연결 확인
ss -tn | grep 10000
```

#### 9.6.3 EdgeMesh 상태 확인

```bash
# EdgeMesh Agent 로그
kubectl logs -n kubeedge -l kubeedge=edgemesh-agent

# 터널 상태 확인
# (에지 노드에서)
ss -tn | grep 20006
```

### 9.7 트러블슈팅

#### 9.7.1 일반적인 문제

| 문제 | 원인 | 해결 방법 |
|------|------|-----------|
| 연결 실패 | 방화벽 차단 | CloudCore 포트 개방 확인 |
| 인증서 오류 | 인증서 만료/미일치 | 인증서 재발급 |
| 노드 NotReady | EdgeCore 서비스 중지 | 서비스 재시작 |
| DNS 해석 실패 | EdgeDNS 미작동 | EdgeMesh Agent 확인 |

#### 9.7.2 로그 분석

```bash
# EdgeCore 로그
sudo journalctl -u edgecore --since "1 hour ago"

# 특정 에러 검색
sudo journalctl -u edgecore | grep -i error

# 컨테이너 로그
crictl logs <CONTAINER_ID>
```

#### 9.7.3 재설치

```bash
# EdgeCore 제거
sudo keadm reset

# 재설치
sudo keadm join \
  --cloudcore-ipport=<CLOUD_CORE_IP>:10000 \
  --token=<NEW_TOKEN> \
  --edgenode-name=edge-node-parking-a
```

---

## 부록: 설정 파일 예시

### A. EdgeCore 전체 설정

```yaml
# /etc/kubeedge/config/edgecore.yaml
apiVersion: edgecore.config.kubeedge.io/v1alpha2
kind: EdgeCore
modules:
  edgeHub:
    enable: true
    heartbeat: 15
    messageQPS: 30
    messageBurst: 60
    reconnectInterval: 5
    rotateCertificates: true
    tlsCaFile: /etc/kubeedge/ca/rootCA.crt
    tlsCertFile: /etc/kubeedge/certs/server.crt
    tlsPrivateKeyFile: /etc/kubeedge/certs/server.key
    websocket:
      enable: true
      server: wss://<CLOUD_CORE_IP>:10000
      handshakeTimeout: 30
      readDeadline: 15
      writeDeadline: 15
    quic:
      enable: false
      server: <CLOUD_CORE_IP>:10001
      handshakeTimeout: 30
      readDeadline: 15
      writeDeadline: 15
    
  edged:
    enable: true
    nodeIP: ""
    clusterDNS: ""
    clusterDomain: ""
    registerNode: true
    nodeLabels:
      edge-type: parking-lot
      location: parking-a
    concurrentConsumers: 5
    cgroupDriver: systemd
    
  metaManager:
    contextSendGroup: 5
    contextSendModule: "edgehub"
    remoteQueryTimeout: 60
    
  deviceTwin:
    enable: true
    
  serviceBus:
    enable: false
```

### B. EdgeMesh Agent 전체 설정

```yaml
# edgemesh-agent-config ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: edgemesh-agent-config
  namespace: kubeedge
data:
  edgemesh-agent.yaml: |
    apiVersion: agent.edgemesh.config.kubeedge.io/v1alpha1
    kind: EdgeMeshAgent
    kubeAPIConfig:
      burst: 200
      contentType: application/vnd.kubernetes.protobuf
      master: ""
      qps: 100
      metaServer:
        enable: true
        server: 127.0.0.1:10550
    modules:
      edgeDNS:
        enable: true
        listenPort: 53
        cacheDNS:
          enable: true
          autoDetect: true
          upstreamIP:
          - 8.8.8.8
          - 8.8.4.4
      edgeProxy:
        enable: true
        listenPort: 10800
        subNet: ""
        defaultProxy: false
        filterIPV4Loopback: true
      edgeTunnel:
        enable: true
        listenPort: 20006
        transport: tcp
        rendezvous: EDGEMESH_PLAYGROUND
        relayNodes:
        - nodeName: relay-node-1
          advertiseAddress:
          - "<RELAY_NODE_IP>"
        maxCandidates: 5
        heartbeatPeriod: 120
        healEnable: true
```

### C. 주차장 애플리케이션 배포 예시

```yaml
# parking-lot-deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: parking-processor
  namespace: parking-lot-a
spec:
  replicas: 1
  selector:
    matchLabels:
      app: parking-processor
  template:
    metadata:
      labels:
        app: parking-processor
    spec:
      nodeSelector:
        location: parking-a
      containers:
      - name: lpr-processor
        image: parking/lpr-processor:v1.0
        ports:
        - containerPort: 8080
        resources:
          requests:
            cpu: 200m
            memory: 256Mi
          limits:
            cpu: 1000m
            memory: 1Gi
        env:
        - name: CAMERA_URL
          value: "rtsp://camera.local:554/stream"
        - name: CLOUD_ENDPOINT
          value: "https://cloud-api.example.com/events"
        volumeMounts:
        - name: config
          mountPath: /app/config
      volumes:
      - name: config
        configMap:
          name: parking-config
---
apiVersion: v1
kind: Service
metadata:
  name: parking-processor
  namespace: parking-lot-a
spec:
  selector:
    app: parking-processor
  ports:
  - port: 8080
    targetPort: 8080
```

---

**참고 문헌**:
1. KubeEdge 공식 문서: https://kubeedge.io/docs/
2. EdgeMesh 문서: https://edgemesh.netlify.app/
3. KubeEdge GitHub: https://github.com/kubeedge/kubeedge
4. CNCF KubeEdge 보안 감사: https://github.com/kubeedge/community/blob/master/sig-security/sig-security-audit/
