# KubeEdge Cloud Side 기술 설계 보고서

## 중앙 클라우드 상세 설계 및 구현 가이드

---

## 목차

1. [서론](#1-서론)
2. [CloudCore 아키텍처](#2-cloudcore-아키텍처)
3. [CloudStream & Tunnel](#3-cloudstream--tunnel)
4. [EdgeMesh Gateway](#4-edgemesh-gateway)
5. [네트워크 구성](#5-네트워크-구성)
6. [보안](#6-보안)
7. [모니터링 및 관리](#7-모니터링-및-관리)
8. [데이터 집계 및 분석](#8-데이터-집계-및-분석)
9. [구현 가이드](#9-구현-가이드)
10. [부록: 설정 파일 예시](#부록-설정-파일-예시)

---

## 1. 서론

### 1.1 클라우드 측 역할

KubeEdge 아키텍처에서 클라우드 측은 전체 에지 컴퓨팅 인프라의 **제어 평면(Control Plane)** 역할을 담당합니다. 에지 노드들의 메타데이터 관리, 워크로드 스케줄링, 보안 인증, 그리고 중앙 집중식 모니터링을 수행합니다.

```mermaid
flowchart TB
    subgraph CloudSide["클라우드 측 (Control Plane)"]
        direction TB
        K8s[Kubernetes Cluster]
        CC[CloudCore]
        EG[EdgeMesh Gateway]
        MON[모니터링 스택]
    end
    
    subgraph EdgeNodes["에지 노드들 (Data Plane)"]
        E1[에지 노드 A<br/>주차장 1]
        E2[에지 노드 B<br/>주차장 2]
        E3[에지 노드 C<br/>주차장 3]
    end
    
    subgraph Responsibilities["클라우드 측 책임"]
        R1[메타데이터 관리]
        R2[워크로드 스케줄링]
        R3[보안 인증/인가]
        R4[중앙 모니터링]
        R5[데이터 집계/분석]
    end
    
    K8s --> CC
    CC --> EG
    CC --> MON
    
    E1 <-->|WebSocket/QUIC| CC
    E2 <-->|WebSocket/QUIC| CC
    E3 <-->|WebSocket/QUIC| CC
    
    E1 <-->|P2P/릴레이| EG
    E2 <-->|P2P/릴레이| EG
    E3 <-->|P2P/릴레이| EG
    
    CloudSide --> Responsibilities
```

**클라우드 측 핵심 역할**:

| 역할 | 설명 | 컴포넌트 |
|------|------|----------|
| **메타데이터 동기화** | Pod, ConfigMap, Secret 등을 에지로 전파 | CloudHub, EdgeController |
| **에지 노드 관리** | 노드 등록, 상태 추적, 라벨 관리 | EdgeController |
| **디바이스 관리** | IoT 디바이스 정의 및 상태 동기화 | DeviceController |
| **보안 인증** | mTLS, 인증서 발급/관리 | CloudHub |
| **원격 디버깅** | kubectl logs/exec 터널링 | CloudStream |
| **서비스 메시** | 크로스 서브넷 통신 릴레이 | EdgeMesh Gateway |

### 1.2 아키텍처 개요

```mermaid
flowchart TB
    subgraph Kubernetes["Kubernetes 클러스터"]
        subgraph ControlPlane["컨트롤 플레인"]
            API[API Server]
            ETCD[etcd]
            SCHED[Scheduler]
            CTRL[Controller Manager]
        end
        
        subgraph KubeEdge["KubeEdge 컴포넌트"]
            CH[CloudHub<br/>포트: 10000, 10001, 10002]
            EC[EdgeController]
            DC[DeviceController]
            CS[CloudStream<br/>포트: 10003, 10004]
        end
        
        subgraph EdgeMesh["EdgeMesh"]
            GW[Gateway<br/>릴레이 서버]
        end
        
        subgraph Monitoring["모니터링"]
            PROM[Prometheus]
            GRAF[Grafana]
            ALERT[AlertManager]
        end
    end
    
    subgraph External["외부 접근"]
        LB[로드밸런서<br/>공인 IP]
        KUBECTL[kubectl 클라이언트]
    end
    
    subgraph EdgeNodes["에지 노드들"]
        EN1[EdgeCore<br/>주차장 A]
        EN2[EdgeCore<br/>주차장 B]
        EN3[EdgeCore<br/>주차장 C]
    end
    
    LB --> API
    KUBECTL --> API
    API --> ETCD
    API --> CH
    API --> EC
    API --> DC
    
    CH -->|WebSocket/QUIC| EN1
    CH -->|WebSocket/QUIC| EN2
    CH -->|WebSocket/QUIC| EN3
    
    CS -->|Logs/Exec 터널| EN1
    CS -->|Logs/Exec 터널| EN2
    CS -->|Logs/Exec 터널| EN3
    
    GW -->|P2P 릴레이| EN1
    GW -->|P2P 릴레이| EN2
    GW -->|P2P 릴레이| EN3
    
    PROM --> API
    PROM --> CH
    GRAF --> PROM
    ALERT --> PROM
```

---

## 2. CloudCore 아키텍처

### 2.1 CloudCore 개요

CloudCore는 KubeEdge의 클라우드 측 핵심 컴포넌트로, Kubernetes API Server와 에지 노드들 사이의 브리지 역할을 수행합니다.

```mermaid
flowchart LR
    subgraph CloudCore["CloudCore"]
        direction TB
        
        subgraph Modules["모듈 구성"]
            CloudHub[CloudHub<br/>통신 게이트웨이]
            EdgeCtrl[EdgeController<br/>에지 노드 관리]
            DeviceCtrl[DeviceController<br/>디바이스 관리]
            SyncCtrl[SyncController<br/>메타데이터 동기화]
        end
        
        subgraph Storage["데이터 저장"]
            ETCD2[(etcd)]
            META[메타데이터 캐시]
        end
    end
    
    subgraph Upstream["업스트림"]
        K8sAPI[Kubernetes API Server]
    end
    
    subgraph Downstream["다운스트림"]
        Edge1[에지 노드 1]
        Edge2[에지 노드 2]
        Edge3[에지 노드 N]
    end
    
    K8sAPI <-->|Watch/List| EdgeCtrl
    K8sAPI <-->|Watch/List| DeviceCtrl
    K8sAPI <-->|Watch/List| SyncCtrl
    
    EdgeCtrl --> META
    DeviceCtrl --> META
    SyncCtrl --> META
    
    CloudHub --> META
    CloudHub <-->|WebSocket/QUIC| Edge1
    CloudHub <-->|WebSocket/QUIC| Edge2
    CloudHub <-->|WebSocket/QUIC| Edge3
```

### 2.2 CloudHub 상세

CloudHub는 에지 노드와의 통신을 담당하는 핵심 모듈입니다.

```mermaid
flowchart TB
    subgraph CloudHub["CloudHub 내부 구조"]
        direction TB
        
        subgraph Protocols["지원 프로토콜"]
            WS[WebSocket 서버<br/>포트: 10000]
            QUIC[QUIC 서버<br/>포트: 10001]
            HTTPS[HTTPS 서버<br/>포트: 10002]
        end
        
        subgraph Handlers["메시지 핸들러"]
            MSGH[Message Handler]
            AUTHH[Auth Handler]
            KEEP[Keepalive Handler]
        end
        
        subgraph Queue["메시지 큐"]
            MSGQ[Message Queue]
            NODEQ[Node Message Queue]
        end
        
        subgraph TLS["TLS/보안"]
            CERT[인증서 관리]
            MTLS[mTLS 검증]
        end
    end
    
    subgraph EdgeSide["에지 노드"]
        EH[EdgeHub]
    end
    
    EH -->|TLS 핸드셰이크| WS
    EH -->|TLS 핸드셰이크| QUIC
    EH -->|인증서 요청| HTTPS
    
    WS --> MSGH
    QUIC --> MSGH
    HTTPS --> CERT
    
    MSGH --> AUTHH
    AUTHH --> MTLS
    MTLS --> KEEP
    KEEP --> MSGQ
    MSGQ --> NODEQ
```

**CloudHub 포트 상세**:

| 포트 | 프로토콜 | 용도 | 방화벽 정책 |
|------|----------|------|-------------|
| **10000** | WebSocket (WSS) | 메타데이터 동기화, 제어 채널 | 인바운드 개방 |
| **10001** | QUIC (UDP) | UDP 기반 고속 통신 (선택) | 인바운드 개방 |
| **10002** | HTTPS | CA 인증서 발급 | 인바운드 개방 |

### 2.3 EdgeController 상세

EdgeController는 Kubernetes의 노드, 파드, 설정 맵 등의 리소스를 감시하고 에지 노드로 전파합니다.

```mermaid
sequenceDiagram
    participant K8s as Kubernetes API
    participant EC as EdgeController
    participant CH as CloudHub
    participant EH as EdgeHub
    
    Note over K8s,EH: 파드 배포 시나리오
    
    K8s->>EC: Pod 생성 이벤트 (Watch)
    EC->>EC: 파드가 에지 노드에 할당됨 확인
    EC->>EC: 파드 메시지 생성
    EC->>CH: 메시지 전송 (노드 큐)
    CH->>EH: WebSocket으로 메시지 전송
    EH->>EH: Edged에 파드 생성 요청
    EH->>CH: 파드 상태 업데이트
    CH->>EC: 상태 메시지 수신
    EC->>K8s: 파드 상태 업데이트
    
    Note over K8s,EH: ConfigMap 업데이트 시나리오
    
    K8s->>EC: ConfigMap 변경 이벤트
    EC->>EC: 해당 ConfigMap을 사용하는 파드 찾기
    EC->>CH: ConfigMap 업데이트 메시지
    CH->>EH: 메시지 전송
    EH->>EH: 로컬 캐시 업데이트
```

**EdgeController 관리 리소스**:

| 리소스 | 감시(Watch) | 동작 |
|--------|-------------|------|
| **Node** | 에지 노드 생성/삭제 | 노드 상태 동기화 |
| **Pod** | 에지 노드 할당 파드 | 파드 배포 명령 전송 |
| **ConfigMap** | 에지 노드 관련 설정 | 설정 업데이트 전파 |
| **Secret** | 에지 노드 관련 시크릿 | 시크릿 업데이트 전파 |
| **Service** | 에지 서비스 | 서비스 엔드포인트 관리 |
| **Endpoint** | 서비스 엔드포인트 | 엔드포인트 동기화 |

### 2.4 DeviceController 상세

DeviceController는 IoT 디바이스의 정의(Device Model)와 인스턴스(Device Instance)를 관리합니다.

```mermaid
flowchart TB
    subgraph DeviceController["DeviceController"]
        direction TB
        
        subgraph Watchers["리소스 감시"]
            DMW[DeviceModel Watcher]
            DIW[DeviceInstance Watcher]
        end
        
        subgraph Processors["메시지 처리"]
            DMP[DeviceModel Processor]
            DIP[DeviceInstance Processor]
        end
        
        subgraph Cache["캐시"]
            DMC[(DeviceModel Cache)]
            DIC[(DeviceInstance Cache)]
        end
    end
    
    subgraph K8s["Kubernetes CRD"]
        CRD1[DeviceModel CRD]
        CRD2[DeviceInstance CRD]
    end
    
    subgraph Edge["에지 노드"]
        DT[DeviceTwin]
    end
    
    CRD1 -->|Watch| DMW
    CRD2 -->|Watch| DIW
    
    DMW --> DMP
    DIW --> DIP
    
    DMP --> DMC
    DIP --> DIC
    
    DMP -->|동기화 메시지| DT
    DIP -->|상태 메시지| DT
    
    DT -->|상태 보고| DIP
    DIP -->|상태 업데이트| CRD2
```

---

## 3. CloudStream & Tunnel

### 3.1 CloudStream 개요

CloudStream은 `kubectl logs`, `kubectl exec` 등의 명령을 에지 노드로 터널링하는 기능을 제공합니다.

```mermaid
flowchart TB
    subgraph Cloud["클라우드"]
        KUBECTL[kubectl 클라이언트]
        API[API Server]
        CS[CloudStream<br/>포트: 10003]
        TN[Tunnel Server<br/>포트: 10004]
    end
    
    subgraph Edge["에지 노드"]
        TC[Tunnel Client]
        ED[Edged]
        CONT[컨테이너]
    end
    
    KUBECTL -->|logs/exec 요청| API
    API -->|스트림 요청| CS
    CS -->|터널 연결| TN
    TN <-->|양방향 스트림| TC
    TC -->|로그/실행| ED
    ED -->|컨테이너 I/O| CONT
    
    CONT -->|출력| ED
    ED -->|응답| TC
    TC -->|스트림 데이터| TN
    TN -->|응답| CS
    CS -->|응답| API
    API -->|출력| KUBECTL
```

### 3.2 포트 상세

```mermaid
flowchart LR
    subgraph Ports["CloudStream 포트"]
        direction TB
        
        subgraph StreamPort["Stream 포트 (10003)"]
            S1[kubectl logs]
            S2[kubectl exec]
            S3[kubectl port-forward]
            S4[메트릭 스크래핑]
        end
        
        subgraph TunnelPort["Tunnel 포트 (10004)"]
            T1[Cloud → Edge 스트림]
            T2[Edge → Cloud 스트림]
            T3[양방향 데이터]
        end
    end
    
    subgraph EdgeSide["에지 측"]
        TC2[TunnelClient]
    end
    
    StreamPort -->|HTTPS| TC2
    TunnelPort -->|HTTPS| TC2
```

**포트별 기능**:

| 포트 | 이름 | 용도 | 프로토콜 |
|------|------|------|----------|
| **10003** | StreamPort | kubectl logs/exec/port-forward | HTTPS |
| **10004** | TunnelPort | Cloud ↔ Edge 양방향 터널 | HTTPS |

### 3.3 kubectl logs/exec 흐름

```mermaid
sequenceDiagram
    participant User as 사용자
    participant Kubectl as kubectl
    participant API as API Server
    participant CS as CloudStream
    participant TN as Tunnel Server
    participant TC as Tunnel Client
    participant Edged as Edged
    participant Container as 컨테이너
    
    Note over User,Container: kubectl logs 흐름
    
    User->>Kubectl: kubectl logs pod-name -n namespace
    Kubectl->>API: GET /api/v1/namespaces/ns/pods/pod/log
    API->>CS: 스트림 요청 전달
    CS->>TN: 터널 연결 요청
    TN->>TC: 에지 노드로 요청 전달
    TC->>Edged: 로그 요청
    Edged->>Container: 로그 조회
    Container-->>Edged: 로그 스트림
    Edged-->>TC: 로그 데이터
    TC-->>TN: 터널을 통해 전송
    TN-->>CS: 스트림 데이터
    CS-->>API: 로그 응답
    API-->>Kubectl: 로그 출력
    Kubectl-->>User: 터미널에 표시
    
    Note over User,Container: kubectl exec 흐름
    
    User->>Kubectl: kubectl exec -it pod-name -- /bin/sh
    Kubectl->>API: POST /api/v1/namespaces/ns/pods/pod/exec
    API->>CS: exec 요청 전달
    CS->>TN: 터널 연결
    TN->>TC: exec 요청
    TC->>Edged: exec 요청
    Edged->>Container: 프로세스 실행
    Container-->>Edged: STDIN/STDOUT/STDERR
    loop 상호작용
        User->>Container: 입력
        Container-->>User: 출력
    end
```

---

## 4. EdgeMesh Gateway

### 4.1 EdgeMesh Gateway 개요

EdgeMesh Gateway는 크로스 서브넷 환경에서 에지 노드 간 통신과 클라우드-에지 간 서비스 접근을 가능하게 하는 릴레이 서버입니다.

```mermaid
flowchart TB
    subgraph Cloud["클라우드"]
        subgraph EdgeMeshGW["EdgeMesh Gateway"]
            direction TB
            RELAY[릴레이 서버<br/>LibP2P]
            PROXY[프록시 모듈]
            DNS[DNS 리졸버]
        end
        
        subgraph Services["클라우드 서비스"]
            SVC1[주차 관리 API]
            SVC2[분석 서비스]
        end
    end
    
    subgraph EdgeA["에지 A (192.168.1.x)"]
        EA1[EdgeMesh Agent]
        EP1[주차 파드 A]
    end
    
    subgraph EdgeB["에지 B (192.168.2.x)"]
        EB1[EdgeMesh Agent]
        EP2[주차 파드 B]
    end
    
    subgraph EdgeC["에지 C (192.168.3.x)"]
        EC1[EdgeMesh Agent]
        EP3[주차 파드 C]
    end
    
    RELAY <-->|P2P/릴레이| EA1
    RELAY <-->|P2P/릴레이| EB1
    RELAY <-->|P2P/릴레이| EC1
    
    EA1 <-->|홀 펀칭/릴레이| EB1
    EB1 <-->|홀 펀칭/릴레이| EC1
    EA1 <-->|홀 펀칭/릴레이| EC1
    
    Services -->|서비스 접근| PROXY
    PROXY --> RELAY
```

### 4.2 릴레이 모드 vs 직접 P2P

```mermaid
flowchart TB
    subgraph Scenario1["시나리오 1: 홀 펀칭 성공"]
        direction LR
        E1A[에지 A] <-->|직접 P2P| E1B[에지 B]
    end
    
    subgraph Scenario2["시나리오 2: 홀 펀칭 실패 (릴레이)"]
        direction LR
        E2A[에지 A] -->|연결 요청| RELAY2[릴레이 서버]
        RELAY2 -->|중계| E2B[에지 B]
        E2B -->|응답| RELAY2
        RELAY2 -->|중계| E2A
    end
    
    subgraph Scenario3["시나리오 3: 클라우드 → 에지"]
        direction LR
        C3[클라우드 파드] -->|서비스 요청| GW3[Gateway]
        GW3 -->|터널| E3[에지 파드]
        E3 -->|응답| GW3
        GW3 -->|응답| C3
    end
    
    Scenario1 -->|"NAT 유형 호환"| Scenario2
    Scenario2 -->|"Cloud-Edge 통신"| Scenario3
```

**통신 모드 비교**:

| 모드 | 조건 | 지연 시간 | 대역폭 | 사용 시나리오 |
|------|------|-----------|--------|---------------|
| **직접 P2P** | 홀 펀칭 성공 | 낮음 (<10ms) | 높음 | 동일 NAT, 호환 NAT |
| **릴레이** | 홀 펀칭 실패 | 중간 (50-100ms) | 중간 | 대칭형 NAT, 제한적 NAT |
| **mDNS** | 동일 LAN | 매우 낮음 (<1ms) | 높음 | 동일 서브넷 내 |

### 4.3 Gateway 포트 (20006)

```mermaid
flowchart TB
    subgraph Gateway["EdgeMesh Gateway"]
        LISTEN[리스닝 포트<br/>20006]
        
        subgraph Functions["기능"]
            F1[LibP2P 핸드셰이크]
            F2[릴레이 트래픽 중계]
            F3[홀 펀칭 조정]
            F4[DHT 노드 디스커버리]
        end
    end
    
    subgraph EdgeAgents["에지 EdgeMesh Agent들"]
        AGENT1[Agent 1]
        AGENT2[Agent 2]
        AGENT3[Agent 3]
    end
    
    AGENT1 -->|TCP 20006| LISTEN
    AGENT2 -->|TCP 20006| LISTEN
    AGENT3 -->|TCP 20006| LISTEN
    
    LISTEN --> F1
    LISTEN --> F2
    LISTEN --> F3
    LISTEN --> F4
```

---

## 5. 네트워크 구성

### 5.1 포트 매트릭스

```mermaid
flowchart TB
    subgraph CloudCore["CloudCore 포트"]
        direction TB
        P10000["10000<br/>WebSocket<br/>메타데이터 동기화"]
        P10001["10001<br/>QUIC<br/>UDP 통신 (선택)"]
        P10002["10002<br/>HTTPS<br/>인증서 발급"]
    end
    
    subgraph CloudStream["CloudStream 포트"]
        direction TB
        P10003["10003<br/>HTTPS<br/>kubectl logs/exec"]
        P10004["10004<br/>HTTPS<br/>터널 통신"]
    end
    
    subgraph EdgeMesh["EdgeMesh 포트"]
        direction TB
        P20006["20006<br/>TCP<br/>P2P/릴레이"]
    end
    
    subgraph Firewall["방화벽 정책"]
        INB["인바운드: 모든 포트 개방"]
        OUT["아웃바운드: 기본 허용"]
    end
    
    CloudCore --> Firewall
    CloudStream --> Firewall
    EdgeMesh --> Firewall
```

**전체 포트 매핑 테이블**:

| 포트 | NodePort | 프로토콜 | 컴포넌트 | 용도 | 인바운드 |
|------|----------|----------|----------|------|----------|
| **10000** | 30000 | WSS | CloudHub | 메타데이터 동기화 | ✅ 개방 |
| **10001** | 30001 | QUIC | CloudHub | UDP 기반 통신 | ✅ 개방 |
| **10002** | 30002 | HTTPS | CloudHub | 인증서 발급 | ✅ 개방 |
| **10003** | 30003 | HTTPS | CloudStream | kubectl logs/exec | ✅ 개방 |
| **10004** | 30004 | HTTPS | Tunnel | 양방향 스트림 | ✅ 개방 |
| **20006** | - | TCP | EdgeMesh | P2P/릴레이 | ✅ 개방 |

### 5.2 방화벽 구성

```mermaid
flowchart TB
    subgraph Internet["인터넷"]
        direction TB
        PUBLIC[공인망]
    end
    
    subgraph CloudDC["클라우드 데이터센터"]
        direction TB
        
        subgraph FW["방화벽"]
            direction LR
            INB[인바운드 규칙]
            OUT[아웃바운드 규칙]
        end
        
        subgraph LB["로드밸런서"]
            direction TB
            EIP[공인 IP<br/>x.x.x.x]
        end
        
        subgraph Cluster["Kubernetes 클러스터"]
            CC[CloudCore]
            CS[CloudStream]
            GW[EdgeMesh Gateway]
        end
    end
    
    subgraph EdgeNetwork["에지 네트워크"]
        direction TB
        EN[에지 노드들]
    end
    
    PUBLIC -->|HTTPS| FW
    FW --> LB
    LB --> Cluster
    
    EN -->|아웃바운드 연결| FW
    FW -->|응답| EN
```

**인바운드 규칙**:

| 출발지 | 목적지 | 포트 | 프로토콜 | 동작 | 설명 |
|--------|--------|------|----------|------|------|
| 모든 IP | CloudCore | 10000-10004 | TCP | 허용 | 에지 노드 연결 |
| 모든 IP | EdgeMesh | 20006 | TCP | 허용 | P2P/릴레이 |
| 관리망 | API Server | 6443 | TCP | 허용 | kubectl 접근 |
| 모든 IP | 모든 포트 | 전체 | - | 차단 | 기본 정책 |

### 5.3 로드밸런서 구성

```mermaid
flowchart LR
    subgraph LB["로드밸런서 (L4)"]
        direction TB
        VIP[공인 VIP<br/>x.x.x.x]
        
        subgraph Rules["포워딩 규칙"]
            R1["10000 → CloudCore:10000"]
            R2["10001 → CloudCore:10001"]
            R3["10002 → CloudCore:10002"]
            R4["10003 → CloudStream:10003"]
            R5["10004 → CloudStream:10004"]
        end
    end
    
    subgraph Nodes["Kubernetes 노드"]
        N1[노드 1]
        N2[노드 2]
        N3[노드 3]
    end
    
    VIP --> R1
    VIP --> R2
    VIP --> R3
    VIP --> R4
    VIP --> R5
    
    R1 --> N1
    R1 --> N2
    R1 --> N3
```

**로드밸런서 구성 예시 (HAProxy)**:

```haproxy
# /etc/haproxy/haproxy.cfg
frontend cloudhub_ws
    bind *:10000
    mode tcp
    default_backend cloudhub_ws_backend

backend cloudhub_ws_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server node1 10.0.0.1:10000 check
    server node2 10.0.0.2:10000 check
    server node3 10.0.0.3:10000 check

frontend cloudhub_quic
    bind *:10001
    mode tcp
    default_backend cloudhub_quic_backend

backend cloudhub_quic_backend
    mode tcp
    balance roundrobin
    server node1 10.0.0.1:10001 check
    server node2 10.0.0.2:10001 check
    server node3 10.0.0.3:10001 check

# ... (10002, 10003, 10004 동일 패턴)
```

---

## 6. 보안

### 6.1 mTLS 인증 체계

```mermaid
flowchart TB
    subgraph PKI["PKI 구조"]
        direction TB
        
        subgraph Root["루트 CA"]
            ROOTCA[루트 CA<br/>오프라인 보관]
        end
        
        subgraph Intermediate["중간 CA"]
            CLOUDCA[클라우드 CA]
            EDGECA[에지 CA (선택)]
        end
        
        subgraph Certs["인증서"]
            CCERT[CloudCore 인증서<br/>서버 인증]
            ECERT1[에지 노드 1 인증서<br/>클라이언트 인증]
            ECERT2[에지 노드 2 인증서<br/>클라이언트 인증]
            ECERTN[에지 노드 N 인증서<br/>클라이언트 인증]
        end
    end
    
    ROOTCA -->|서명| CLOUDCA
    ROOTCA -->|서명| EDGECA
    CLOUDCA -->|서명| CCERT
    CLOUDCA -->|서명| ECERT1
    CLOUDCA -->|서명| ECERT2
    CLOUDCA -->|서명| ECERTN
```

### 6.2 인증서 발급 프로세스

```mermaid
sequenceDiagram
    participant Edge as EdgeCore
    participant CloudHub as CloudHub
    participant CA as CA 서버
    
    Note over Edge,CA: 최초 부팅 시 인증서 발급
    
    Edge->>CloudHub: 1. 부트스트랩 토큰으로 연결
    CloudHub->>Edge: 2. CSR (Certificate Signing Request) 요청
    Edge->>Edge: 3. 개인키 생성
    Edge->>CloudHub: 4. CSR 전송 (CN=edge-node-name)
    CloudHub->>CA: 5. CSR 서명 요청
    CA->>CA: 6. 노드 검증
    CA->>CloudHub: 7. 서명된 인증서 반환
    CloudHub->>Edge: 8. 인증서 + CA 인증서 전송
    Edge->>Edge: 9. 인증서 저장
    
    Note over Edge,CA: mTLS 연결 수립
    
    Edge->>CloudHub: 10. mTLS 연결 요청
    CloudHub->>Edge: 11. 서버 인증서 제시
    Edge->>CloudHub: 12. 클라이언트 인증서 제시
    CloudHub->>CloudHub: 13. 클라이언트 인증서 검증
    CloudHub->>Edge: 14. 연결 수립 완료
```

### 6.3 인증서 로테이션

```mermaid
flowchart TB
    subgraph Rotation["인증서 로테이션 프로세스"]
        direction TB
        
        subgraph Detection["만료 감지"]
            D1[인증서 만료일 확인]
            D2[70-90% 시점 도달]
            D3[Jitter 적용]
        end
        
        subgraph Request["갱신 요청"]
            R1[새 CSR 생성]
            R2[CloudHub로 전송]
            R3[새 인증서 수신]
        end
        
        subgraph Apply["적용"]
            A1[기존 연결 유지]
            A2[새 인증서로 재연결]
            A3[무중단 전환]
        end
    end
    
    Detection --> Request --> Apply
```

**인증서 수명 주기**:

| 인증서 유형 | 수명 | 로테이션 시점 | 자동화 |
|-------------|------|---------------|--------|
| **루트 CA** | 10년 | 수동 | ❌ |
| **중간 CA** | 5년 | 수동 | ❌ |
| **CloudCore 인증서** | 1년 | 70-90% | ✅ |
| **에지 노드 인증서** | 1년 | 70-90% | ✅ |

### 6.4 보안 설정

```yaml
# CloudCore 보안 설정
modules:
  cloudHub:
    # TLS 구성
    tlsCAFile: /etc/kubeedge/ca/rootCA.crt
    tlsCertFile: /etc/kubeedge/certs/cloudcore.crt
    tlsPrivateKeyFile: /etc/kubeedge/certs/cloudcore.key
    
    # 클라이언트 인증서 검증 (mTLS)
    authenticateClient: true
    
    # 인증서 자동 서명
    edgeCertSigning: true
    
    # 광고 주소 (에지 노드 연결용)
    advertiseAddress:
      - "x.x.x.x"  # 공인 IP 또는 LB IP
    
    # DNS 이름 (인증서 SAN)
    dnsNames:
      - "cloudcore.kubeedge.svc.cluster.local"
      - "cloudcore.kubeedge"
      - "x.x.x.x"
```

---

## 7. 모니터링 및 관리

### 7.1 모니터링 아키텍처

```mermaid
flowchart TB
    subgraph Monitoring["모니터링 스택"]
        direction TB
        
        subgraph Collection["데이터 수집"]
            PROM[Prometheus]
            PROMETHEUS[Prometheus<br/>메트릭 수집]
            LOKI[Loki<br/>로그 수집]
        end
        
        subgraph Visualization["시각화"]
            GRAF[Grafana]
            GRAFANA[Grafana 대시보드]
        end
        
        subgraph Alerting["알림"]
            ALERT[AlertManager]
            ALERTM[AlertManager]
            SLACK[Slack/Email]
        end
    end
    
    subgraph Targets["수집 대상"]
        CC[CloudCore<br/>:9400/metrics]
        CS[CloudStream<br/>:9401/metrics]
        K8S[Kubernetes<br/>:6443/metrics]
        EDGE[에지 노드<br/>:9402/metrics]
    end
    
    subgraph Logs["로그 소스"]
        CCLOG[CloudCore 로그]
        CSLOG[CloudStream 로그]
        K8SLOG[Kubernetes 로그]
    end
    
    Targets --> PROM
    Logs --> LOKI
    
    PROM --> GRAF
    LOKI --> GRAF
    PROM --> ALERT
    ALERT --> SLACK
```

### 7.2 주요 메트릭

```mermaid
mindmap
  root((CloudCore<br/>메트릭))
    연결 상태
      활성 연결 수
      연결 실패율
      재연결 횟수
    메시지 처리
      메시지 처리율
      메시지 지연 시간
      큐 대기 시간
    리소스 사용
      CPU 사용률
      메모리 사용률
      고루틴 수
    인증서
      만료까지 남은 시간
      로테이션 횟수
      인증 실패 수
```

**핵심 메트릭 테이블**:

| 메트릭 | 설명 | 임계값 | 알림 레벨 |
|--------|------|--------|-----------|
| `kubeedge_cloudhub_connected_nodes` | 연결된 에지 노드 수 | < 예상의 80% | Warning |
| `kubeedge_cloudhub_message_latency_seconds` | 메시지 처리 지연 | > 1s | Warning |
| `kubeedge_cloudhub_auth_failures_total` | 인증 실패 수 | > 10/min | Critical |
| `kubeedge_cloudhub_queue_size` | 메시지 큐 크기 | > 1000 | Warning |
| `kubeedge_cloudcore_cpu_usage` | CPU 사용률 | > 80% | Warning |
| `kubeedge_cloudcore_memory_usage` | 메모리 사용률 | > 80% | Warning |

### 7.3 Grafana 대시보드 구성

```yaml
# Grafana Dashboard ConfigMap 예시
apiVersion: v1
kind: ConfigMap
metadata:
  name: kubeedge-cloudcore-dashboard
  namespace: monitoring
data:
  dashboard.json: |
    {
      "dashboard": {
        "title": "KubeEdge CloudCore",
        "panels": [
          {
            "title": "연결된 에지 노드",
            "type": "stat",
            "targets": [
              {
                "expr": "count(kubeedge_edgehub_heartbeat_timestamp_seconds)",
                "legendFormat": "활성 노드"
              }
            ]
          },
          {
            "title": "메시지 처리율",
            "type": "graph",
            "targets": [
              {
                "expr": "rate(kubeedge_cloudhub_messages_total[5m])",
                "legendFormat": "메시지/초"
              }
            ]
          },
          {
            "title": "노드별 연결 상태",
            "type": "table",
            "targets": [
              {
                "expr": "kubeedge_edgehub_heartbeat_timestamp_seconds",
                "format": "table"
              }
            ]
          }
        ]
      }
    }
```

### 7.4 알림 규칙

```yaml
# PrometheusRule 예시
apiVersion: monitoring.coreos.com/v1
kind: PrometheusRule
metadata:
  name: kubeedge-cloudcore-alerts
  namespace: monitoring
spec:
  groups:
  - name: kubeedge-cloudcore
    rules:
    - alert: EdgeNodeDisconnected
      expr: |
        (time() - kubeedge_edgehub_heartbeat_timestamp_seconds) > 300
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "에지 노드 연결 단절"
        description: "노드 {{ $labels.node_name }}이 5분 이상 연결되지 않음"
    
    - alert: HighMessageLatency
      expr: |
        histogram_quantile(0.95, rate(kubeedge_cloudhub_message_latency_seconds_bucket[5m])) > 1
      for: 5m
      labels:
        severity: warning
      annotations:
        summary: "높은 메시지 지연"
        description: "P95 지연 시간이 1초 초과"
    
    - alert: CertificateExpiringSoon
      expr: |
        (kubeedge_cloudhub_certificate_expiry_timestamp - time()) / 86400 < 7
      for: 1h
      labels:
        severity: critical
      annotations:
        summary: "인증서 만료 임박"
        description: "인증서가 7일 이내 만료 예정"
    
    - alert: CloudCoreDown
      expr: |
        up{job="cloudcore"} == 0
      for: 1m
      labels:
        severity: critical
      annotations:
        summary: "CloudCore 다운"
        description: "CloudCore 인스턴스가 응답하지 않음"
```

---

## 8. 데이터 집계 및 분석

### 8.1 데이터 흐름 아키텍처

```mermaid
flowchart TB
    subgraph EdgeNodes["에지 노드들"]
        direction TB
        E1[에지 A<br/>주차장 1]
        E2[에지 B<br/>주차장 2]
        E3[에지 C<br/>주차장 3]
    end
    
    subgraph CloudCore["CloudCore"]
        CH[CloudHub]
    end
    
    subgraph DataPipeline["데이터 파이프라인"]
        direction TB
        
        subgraph Ingestion["수집"]
            KAFKA[Kafka<br/>이벤트 스트림]
        end
        
        subgraph Processing["처리"]
            FLINK[Flink<br/>실시간 처리]
            SPARK[Spark<br/>배치 처리]
        end
        
        subgraph Storage["저장"]
            TSDB[(TimescaleDB<br/>시계열)]
            MYSQL[(MySQL<br/>관계형)]
            S3[(S3/MinIO<br/>객체)]
        end
    end
    
    subgraph Analytics["분석/서비스"]
        API[주차 관리 API]
        REPORT[보고서 생성]
        ML[ML 모델 학습]
    end
    
    E1 -->|이벤트| CH
    E2 -->|이벤트| CH
    E3 -->|이벤트| CH
    
    CH --> KAFKA
    
    KAFKA --> FLINK
    KAFKA --> SPARK
    
    FLINK --> TSDB
    SPARK --> MYSQL
    FLINK --> S3
    
    TSDB --> API
    MYSQL --> REPORT
    S3 --> ML
```

### 8.2 데이터 유형별 처리

```mermaid
flowchart LR
    subgraph DataTypes["데이터 유형"]
        direction TB
        
        subgraph RealTime["실시간 데이터"]
            RT1[번호판 인식 이벤트]
            RT2[주차 공간 상태]
            RT3[알림 이벤트]
        end
        
        subgraph Batch["배치 데이터"]
            BT1[주차 현황 집계]
            BT2[메트릭/로그]
            BT3[스냅샷 이미지]
        end
        
        subgraph Archive["아카이브"]
            AR1[주차 이력]
            AR2[감사 로그]
        end
    end
    
    subgraph Processing["처리 경로"]
        P1[실시간 스트림]
        P2[배치 처리]
        P3[장기 저장]
    end
    
    RealTime --> P1
    Batch --> P2
    Archive --> P3
```

**데이터 유형별 저장소**:

| 데이터 유형 | 처리 방식 | 저장소 | 보존 기간 |
|-------------|-----------|--------|-----------|
| 번호판 인식 이벤트 | 실시간 | TimescaleDB | 90일 |
| 주차 현황 | 실시간 | TimescaleDB | 30일 |
| 알림 이벤트 | 실시간 | MySQL + Kafka | 1년 |
| 주차 이력 | 배치 | MySQL | 3년 |
| 메트릭/로그 | 배치 | Prometheus + Loki | 30일 |
| 스냅샷 이미지 | 배치 | S3/MinIO | 90일 |

### 8.3 집계 쿼리 예시

```sql
-- TimescaleDB: 실시간 주차 현황
SELECT 
    node_name AS parking_lot,
    COUNT(*) FILTER (WHERE status = 'occupied') AS occupied_spaces,
    COUNT(*) FILTER (WHERE status = 'available') AS available_spaces,
    COUNT(*) AS total_spaces,
    ROUND(100.0 * COUNT(*) FILTER (WHERE status = 'occupied') / COUNT(*), 2) AS occupancy_rate
FROM parking_spaces
WHERE time > NOW() - INTERVAL '5 minutes'
GROUP BY node_name;

-- MySQL: 일일 주차 통계
SELECT 
    DATE(parking_start) AS parking_date,
    parking_lot_id,
    COUNT(*) AS total_entries,
    AVG(EXTRACT(EPOCH FROM (parking_end - parking_start)) / 3600) AS avg_duration_hours,
    SUM(parking_fee) AS total_revenue
FROM parking_records
WHERE parking_start >= DATE_SUB(CURDATE(), INTERVAL 30 DAY)
GROUP BY DATE(parking_start), parking_lot_id
ORDER BY parking_date DESC, parking_lot_id;

-- Prometheus: 노드별 메트릭
avg by (node_name) (
    rate(kubeedge_edgehub_messages_total[5m])
)
```

---

## 9. 구현 가이드

### 9.1 사전 요구사항

#### 9.1.1 하드웨어 요구사항

```mermaid
flowchart TB
    subgraph Requirements["하드웨어 요구사항"]
        direction TB
        
        subgraph Minimum["최소 사양"]
            M1[CPU: 4 Core]
            M2[RAM: 8GB]
            M3[Storage: 100GB SSD]
            M4[Network: 1Gbps]
        end
        
        subgraph Recommended["권장 사양"]
            R1[CPU: 8+ Core]
            R2[RAM: 16GB+]
            R3[Storage: 500GB SSD]
            R4[Network: 10Gbps]
        end
        
        subgraph Production["프로덕션 사양"]
            P1[CPU: 16+ Core]
            P2[RAM: 32GB+]
            P3[Storage: 1TB+ NVMe]
            P4[Network: 10Gbps 이중화]
        end
    end
    
    Minimum --> Recommended --> Production
```

**사양 비교표**:

| 사양 | 에지 노드 수 | 파드 수 | 비고 |
|------|-------------|---------|------|
| **최소** | ~50 | ~500 | 개발/테스트 |
| **권장** | ~200 | ~2000 | 소규모 프로덕션 |
| **프로덕션** | ~1000+ | ~10000+ | 대규모 프로덕션 |

#### 9.1.2 소프트웨어 요구사항

| 소프트웨어 | 버전 | 비고 |
|------------|------|------|
| **Kubernetes** | 1.24+ | kubeadm, k3s, EKS, GKE 등 |
| **Docker/containerd** | 20.10+ / 1.6+ | 컨테이너 런타임 |
| **Helm** | 3.0+ | 패키지 매니저 (선택) |
| **keadm** | 1.15+ | KubeEdge 설치 도구 |

### 9.2 CloudCore 설치 가이드

#### 9.2.1 keadm을 이용한 설치

```bash
# 1. keadm 다운로드
wget https://github.com/kubeedge/kubeedge/releases/download/v1.15.0/keadm-v1.15.0-linux-amd64.tar.gz
tar -xzf keadm-v1.15.0-linux-amd64.tar.gz
sudo mv keadm-v1.15.0-linux-amd64/keadm/keadm /usr/local/bin/

# 2. CloudCore 초기화 (Kubernetes 클러스터에서 실행)
keadm init --advertise-address=x.x.x.x \
           --kubeedge-version=1.15.0 \
           --kube-config=/root/.kube/config

# 3. 설치 확인
kubectl get pods -n kubeedge
kubectl get services -n kubeedge

# 4. 토큰 생성 (에지 노드 등록용)
keadm gettoken --kube-config=/root/.kube/config
```

#### 9.2.2 Helm을 이용한 설치

```bash
# 1. KubeEdge Helm 리포지토리 추가
helm repo add kubeedge https://kubeedge.github.io/kubeedge/
helm repo update

# 2. values.yaml 생성
cat > cloudcore-values.yaml << EOF
cloudCore:
  cloudHub:
    advertiseAddress:
      - "x.x.x.x"  # 공인 IP
    nodeLimit: 100
  cloudStream:
    enable: true
    streamPort: 10003
    tunnelPort: 10004

image:
  repository: kubeedge/cloudcore
  tag: v1.15.0
EOF

# 3. CloudCore 설치
helm install cloudcore kubeedge/cloudcore \
  --namespace kubeedge \
  --create-namespace \
  -f cloudcore-values.yaml

# 4. 설치 확인
helm status cloudcore -n kubeedge
kubectl get all -n kubeedge
```

#### 9.2.3 Manifest를 이용한 설치

```bash
# 1. CRD 설치
kubectl apply -f https://raw.githubusercontent.com/kubeedge/kubeedge/master/build/crds/devices/devices_v1alpha2_device.yaml
kubectl apply -f https://raw.githubusercontent.com/kubeedge/kubeedge/master/build/crds/devices/devices_v1alpha2_devicemodel.yaml
kubectl apply -f https://raw.githubusercontent.com/kubeedge/kubeedge/master/build/crds/reliablesyncs/cluster_objectsync_v1alpha1.yaml
kubectl apply -f https://raw.githubusercontent.com/kubeedge/kubeedge/master/build/crds/reliablesyncs/objectsync_v1alpha1.yaml

# 2. Namespace 생성
kubectl create namespace kubeedge

# 3. CloudCore Secret 생성 (인증서)
kubectl create secret generic cloudcore-secret \
  --from-file=ca.crt=/path/to/ca.crt \
  --from-file=cloudcore.crt=/path/to/cloudcore.crt \
  --from-file=cloudcore.key=/path/to/cloudcore.key \
  -n kubeedge

# 4. CloudCore 배포
kubectl apply -f cloudcore-deployment.yaml

# 5. Service 생성
kubectl apply -f cloudcore-service.yaml
```

### 9.3 EdgeMesh Gateway 배포 가이드

```bash
# 1. EdgeMesh CRD 설치
kubectl apply -f https://raw.githubusercontent.com/kubeedge/edgemesh/main/build/crds/edgemesh/edgemesh.yaml

# 2. EdgeMesh Gateway 설정 파일 생성
cat > edgemesh-gateway.yaml << EOF
apiVersion: agent.edgemesh.config.kubeedge.io/v1alpha1
kind: EdgeMeshAgent
kubeAPIConfig:
  master: ""
  contentType: application/vnd.kubernetes.protobuf
  qps: 100
  burst: 200
modules:
  edgeTunnel:
    enable: true
    mode: "relay"  # 릴레이 모드
    listenPort: 20006
    transport: tcp
    rendezvous: EDGEMESH_PLAYGROUND
    relayNodes:
    - nodeName: cloudcore-node
      advertiseAddress:
      - "x.x.x.x"  # 클라우드 공인 IP
EOF

# 3. EdgeMesh Gateway 배포
kubectl apply -f edgemesh-gateway.yaml -n kubeedge

# 4. 확인
kubectl get pods -n kubeedge -l app=edgemesh-gateway
kubectl logs -n kubeedge -l app=edgemesh-gateway
```

### 9.4 인증서 CA 구성

```bash
# 1. 루트 CA 생성 (최초 1회)
openssl genrsa -out rootCA.key 4096
openssl req -x509 -new -nodes -key rootCA.key \
  -sha256 -days 3650 \
  -subj "/C=KR/ST=Seoul/L=Seoul/O=ParkingSystem/CN=ParkingSystem Root CA" \
  -out rootCA.crt

# 2. CloudCore 인증서 생성
# 2-1. 개인키 생성
openssl genrsa -out cloudcore.key 2048

# 2-2. CSR 생성
openssl req -new -key cloudcore.key \
  -subj "/C=KR/ST=Seoul/L=Seoul/O=ParkingSystem/CN=cloudcore" \
  -addext "subjectAltName = DNS:cloudcore.kubeedge.svc.cluster.local,DNS:cloudcore,IP:x.x.x.x" \
  -out cloudcore.csr

# 2-3. 인증서 서명
openssl x509 -req -in cloudcore.csr \
  -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
  -out cloudcore.crt -days 365 -sha256

# 3. Kubernetes Secret 생성
kubectl create secret generic cloudcore-certs \
  --from-file=ca.crt=rootCA.crt \
  --from-file=cloudcore.crt=cloudcore.crt \
  --from-file=cloudcore.key=cloudcore.key \
  -n kubeedge

# 4. CloudCore 재시작
kubectl rollout restart deployment cloudcore -n kubeedge
```

### 9.5 방화벽/로드밸런서 구성

#### 9.5.1 iptables 규칙 (단일 노드)

```bash
# CloudCore 포트 개방
iptables -A INPUT -p tcp --dport 10000 -j ACCEPT  # WebSocket
iptables -A INPUT -p udp --dport 10001 -j ACCEPT  # QUIC
iptables -A INPUT -p tcp --dport 10002 -j ACCEPT  # HTTPS (인증서)
iptables -A INPUT -p tcp --dport 10003 -j ACCEPT  # CloudStream
iptables -A INPUT -p tcp --dport 10004 -j ACCEPT  # Tunnel
iptables -A INPUT -p tcp --dport 20006 -j ACCEPT  # EdgeMesh

# 규칙 저장
iptables-save > /etc/iptables/rules.v4
```

#### 9.5.2 firewalld 규칙

```bash
# 포트 개방
firewall-cmd --permanent --add-port=10000/tcp  # WebSocket
firewall-cmd --permanent --add-port=10001/udp  # QUIC
firewall-cmd --permanent --add-port=10002/tcp  # HTTPS
firewall-cmd --permanent --add-port=10003/tcp  # CloudStream
firewall-cmd --permanent --add-port=10004/tcp  # Tunnel
firewall-cmd --permanent --add-port=20006/tcp  # EdgeMesh

# 적용
firewall-cmd --reload

# 확인
firewall-cmd --list-ports
```

#### 9.5.3 클라우드 보안 그룹 (AWS/Azure/GCP)

```yaml
# AWS Security Group 예시 (Terraform)
resource "aws_security_group" "cloudcore" {
  name        = "cloudcore-sg"
  description = "KubeEdge CloudCore ports"
  
  ingress {
    description = "CloudHub WebSocket"
    from_port   = 10000
    to_port     = 10000
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "CloudHub QUIC"
    from_port   = 10001
    to_port     = 10001
    protocol    = "udp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "CloudHub HTTPS"
    from_port   = 10002
    to_port     = 10002
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "CloudStream"
    from_port   = 10003
    to_port     = 10004
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  ingress {
    description = "EdgeMesh"
    from_port   = 20006
    to_port     = 20006
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
  
  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### 9.6 노드 등록 프로세스

```mermaid
sequenceDiagram
    participant Admin as 관리자
    participant CloudCore as CloudCore
    participant EdgeNode as 에지 노드
    participant K8s as Kubernetes API
    
    Note over Admin,K8s: 1. 토큰 생성
    
    Admin->>CloudCore: keadm gettoken
    CloudCore->>CloudCore: 토큰 생성
    CloudCore-->>Admin: 토큰 반환
    
    Note over Admin,K8s: 2. 에지 노드 설치
    
    Admin->>EdgeNode: keadm join --token=<token>
    EdgeNode->>CloudCore: 부트스트랩 요청
    CloudCore->>CloudCore: 토큰 검증
    CloudCore->>EdgeNode: CSR 요청
    EdgeNode->>EdgeNode: 키 쌍 생성
    EdgeNode->>CloudCore: CSR 전송
    CloudCore->>CloudCore: 인증서 서명
    CloudCore->>EdgeNode: 인증서 반환
    EdgeNode->>CloudCore: mTLS 연결 수립
    
    Note over Admin,K8s: 3. 노드 등록 확인
    
    CloudCore->>K8s: Node 리소스 생성
    K8s->>K8s: 노드 상태 업데이트
    Admin->>K8s: kubectl get nodes
    K8s-->>Admin: 노드 목록 반환
```

**노드 등록 명령**:

```bash
# 클라우드 측: 토큰 생성
keadm gettoken --kube-config=/root/.kube/config
# 출력: 27a37ef16159f7d3be8fae95d588b79b3adaaf92727b72659e875ee12d7892f7.eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1OTA0MTk3NzgsImlzcyI6ImtlYWRtIiwic3ViIjoiMjc0MzU1ZjQtMjM3MC00YTUzLWIyYi04MjU3M2I4YzgyMjkifQ.XWA3e5Vk7H1l_MkL-k0fJL5BjFnN4qHnKNIsTRx-xBw

# 에지 측: 노드 등록
keadm join --cloudcore-ipport=x.x.x.x:10000 \
           --token=<위에서 생성한 토큰> \
           --edgenode-name=edge-node-1 \
           --kubeedge-version=1.15.0
```

### 9.7 검증 방법

#### 9.7.1 CloudCore 상태 확인

```bash
# Pod 상태 확인
kubectl get pods -n kubeedge
# NAME                            READY   STATUS    RESTARTS   AGE
# cloudcore-xxxxxx-xxxxx          1/1     Running   0          10m

# 로그 확인
kubectl logs -n kubeedge -l app=cloudcore -f

# 메트릭 확인
curl http://cloudcore:9400/metrics
```

#### 9.7.2 에지 노드 연결 확인

```bash
# 노드 상태 확인
kubectl get nodes
# NAME           STATUS   ROLES        AGE   VERSION
# edge-node-1    Ready    agent,edge   5m    v1.15.0
# edge-node-2    Ready    agent,edge   5m    v1.15.0

# 노드 상세 정보
kubectl describe node edge-node-1

# 연결된 노드 수 확인
kubectl get nodes -l node-role.kubernetes.io/edge= -o name | wc -l
```

#### 9.7.3 kubectl logs/exec 테스트

```bash
# 에지 파드 로그 확인
kubectl logs -n parking-lot <pod-name>

# 에지 파드 exec 실행
kubectl exec -it -n parking-lot <pod-name> -- /bin/sh

# 포트 포워드 테스트
kubectl port-forward -n parking-lot <pod-name> 8080:80
```

### 9.8 트러블슈팅

#### 9.8.1 일반적인 문제

```mermaid
flowchart TB
    subgraph Issues["일반적인 문제"]
        direction TB
        
        subgraph Connection["연결 문제"]
            C1[에지 노드 연결 안 됨]
            C2[연결 자주 끊김]
            C3[인증 오류]
        end
        
        subgraph Performance["성능 문제"]
            P1[높은 지연 시간]
            P2[메시지 유실]
            P3[리소스 부족]
        end
        
        subgraph Config["설정 문제"]
            CF1[포트 미개방]
            CF2[인증서 오류]
            CF3[잘못된 광고 주소]
        end
    end
```

#### 9.8.2 문제 해결 가이드

| 문제 | 원인 | 해결 방법 |
|------|------|-----------|
| **에지 노드 연결 안 됨** | 방화벽, 잘못된 IP | 포트 개방 확인, advertiseAddress 확인 |
| **인증 오류** | 인증서 만료/불일치 | 인증서 재발급, CA 인증서 확인 |
| **높은 지연 시간** | 네트워크 병목, 리소스 부족 | 대역폭 확인, CloudCore 리소스 증설 |
| **메시지 유실** | 큐 오버플로우 | messageQPS/messageBurst 조정 |
| **QUIC 연결 실패** | UDP 차단 | QUIC 비활성화 또는 UDP 개방 |

#### 9.8.3 로그 분석

```bash
# CloudCore 로그 레벨 조정
kubectl set env deployment/cloudcore -n kubeedge LOG_LEVEL=debug

# 특정 에러 검색
kubectl logs -n kubeedge -l app=cloudcore | grep -i error

# 연결 관련 로그
kubectl logs -n kubeedge -l app=cloudcore | grep -i "connection\|connect\|disconnect"

# 인증 관련 로그
kubectl logs -n kubeedge -l app=cloudcore | grep -i "auth\|cert\|tls"
```

#### 9.8.4 진단 명령어

```bash
# CloudCore 엔드포인트 연결 테스트
curl -k https://x.x.x.x:10002/ca

# 포트 개방 확인
nc -zv x.x.x.x 10000
nc -zv x.x.x.x 10001 -u
nc -zv x.x.x.x 10002
nc -zv x.x.x.x 10003
nc -zv x.x.x.x 10004

# 인증서 확인
openssl s_client -connect x.x.x.x:10000 -showcerts

# Kubernetes 이벤트 확인
kubectl get events -n kubeedge --sort-by='.lastTimestamp'
```

---

## 부록: 설정 파일 예시

### A.1 CloudCore 전체 설정

```yaml
# /etc/kubeedge/config/cloudcore.yaml
apiVersion: cloudcore.config.kubeedge.io/v1alpha2
kind: CloudCore
kubeAPIConfig:
  master: ""
  contentType: application/vnd.kubernetes.protobuf
  qps: 100
  burst: 200
modules:
  cloudHub:
    enable: true
    keepaliveInterval: 30
    nodeLimit: 100
    tlsCAFile: /etc/kubeedge/ca/rootCA.crt
    tlsCertFile: /etc/kubeedge/certs/cloudcore.crt
    tlsPrivateKeyFile: /etc/kubeedge/certs/cloudcore.key
    writeTimeout: 30
    advertiseAddress:
      - "x.x.x.x"  # 공인 IP 또는 로드밸런서 IP
    dnsNames:
      - "cloudcore.kubeedge.svc.cluster.local"
      - "cloudcore.kubeedge"
    edgeCertSigning: true
    quic:
      enable: false
      address: 0.0.0.0
      port: 10001
      maxIncomingStreams: 10000
    https:
      enable: true
      address: 0.0.0.0
      port: 10002
    websocket:
      enable: true
      address: 0.0.0.0
      port: 10000
  cloudStream:
    enable: true
    streamPort: 10003
    tunnelPort: 10004
  edgeController:
    enable: true
    nodeUpdateFrequency: 10
  deviceController:
    enable: true
```

### A.2 EdgeMesh Gateway 설정

```yaml
# edgemesh-gateway.yaml
apiVersion: agent.edgemesh.config.kubeedge.io/v1alpha1
kind: EdgeMeshAgent
kubeAPIConfig:
  master: ""
  contentType: application/vnd.kubernetes.protobuf
  qps: 100
  burst: 200
modules:
  edgeTunnel:
    enable: true
    mode: "relay"
    listenPort: 20006
    transport: tcp
    rendezvous: EDGEMESH_PLAYGROUND
    relayNodes:
    - nodeName: cloudcore-node
      advertiseAddress:
      - "x.x.x.x"
    maxCandidates: 5
    heartbeatPeriod: 120
  edgeDNS:
    enable: true
    listenPort: 53
```

### A.3 Prometheus ServiceMonitor

```yaml
# cloudcore-servicemonitor.yaml
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: cloudcore
  namespace: monitoring
spec:
  selector:
    matchLabels:
      app: cloudcore
  endpoints:
  - port: metrics
    path: /metrics
    interval: 30s
---
apiVersion: v1
kind: Service
metadata:
  name: cloudcore-metrics
  namespace: kubeedge
  labels:
    app: cloudcore
spec:
  selector:
    app: cloudcore
  ports:
  - name: metrics
    port: 9400
    targetPort: 9400
```

### A.4 HAProxy 로드밸런서 설정

```haproxy
# /etc/haproxy/haproxy.cfg
global
    log /dev/log local0
    log /dev/log local1 notice
    maxconn 4096

defaults
    log     global
    mode    tcp
    option  tcplog
    option  dontlognull
    timeout connect 5000
    timeout client  50000
    timeout server  50000

# CloudHub WebSocket
frontend cloudhub_ws
    bind *:10000
    mode tcp
    default_backend cloudhub_ws_backend

backend cloudhub_ws_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server k8s-node1 10.0.0.1:10000 check
    server k8s-node2 10.0.0.2:10000 check
    server k8s-node3 10.0.0.3:10000 check

# CloudHub QUIC
frontend cloudhub_quic
    bind *:10001
    mode tcp
    default_backend cloudhub_quic_backend

backend cloudhub_quic_backend
    mode tcp
    balance roundrobin
    server k8s-node1 10.0.0.1:10001 check
    server k8s-node2 10.0.0.2:10001 check
    server k8s-node3 10.0.0.3:10001 check

# CloudHub HTTPS (인증서)
frontend cloudhub_https
    bind *:10002
    mode tcp
    default_backend cloudhub_https_backend

backend cloudhub_https_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server k8s-node1 10.0.0.1:10002 check
    server k8s-node2 10.0.0.2:10002 check
    server k8s-node3 10.0.0.3:10002 check

# CloudStream
frontend cloudstream
    bind *:10003
    mode tcp
    default_backend cloudstream_backend

backend cloudstream_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server k8s-node1 10.0.0.1:10003 check
    server k8s-node2 10.0.0.2:10003 check
    server k8s-node3 10.0.0.3:10003 check

# Tunnel
frontend tunnel
    bind *:10004
    mode tcp
    default_backend tunnel_backend

backend tunnel_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server k8s-node1 10.0.0.1:10004 check
    server k8s-node2 10.0.0.2:10004 check
    server k8s-node3 10.0.0.3:10004 check

# EdgeMesh
frontend edgemesh
    bind *:20006
    mode tcp
    default_backend edgemesh_backend

backend edgemesh_backend
    mode tcp
    balance roundrobin
    option tcp-check
    server k8s-node1 10.0.0.1:20006 check
    server k8s-node2 10.0.0.2:20006 check
    server k8s-node3 10.0.0.3:20006 check
```


---

**참고 문헌**:
1. KubeEdge Official Documentation: https://kubeedge.io/docs/
2. EdgeMesh Documentation: https://edgemesh.netlify.app/
3. KubeEdge GitHub Repository: https://github.com/kubeedge/kubeedge
4. CNCF KubeEdge Security Audit: https://github.com/kubeedge/community/blob/master/sig-security/sig-security-audit/
