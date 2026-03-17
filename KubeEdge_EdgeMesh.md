# KubeEdge & EdgeMesh 기반 에지 컴퓨팅 구축

## 클라우드-에지 연동 테스트 환경 구축 및 프로덕션 확장 계획

---

**문서 버전**: v1.0  
**작성일**: 2026년 3월 17일  
**분류**: 기술 검증 보고서  
**프로젝트 상태**: 테스트 단계 완료 → 프로덕션 확장 준비

---

## 한눈에 보는 요약

| 항목 | 내용 |
|------|------|
| **현재 상태** | K8s 클러스터 + KubeEdge + EdgeMesh 테스트 환경 구축 완료 |
| **검증 완료** | 클라우드-에지 연결, EdgeMesh 양방향 서비스 통신 |
| **다음 단계** | 주차장 시나리오 적용, 프로덕션 환경 구축 |
| **기술 스택** | Kubernetes + KubeEdge + EdgeMesh |

---

## 1. 프로젝트 개요

### 1.1 목적

```mermaid
flowchart LR
    subgraph Current["현재 (테스트)"]
        C1[클라우드-에지 연동<br/>기술 검증]
        C2[EdgeMesh 통신<br/>테스트]
    end
    
    subgraph Goal["목표 (프로덕션)"]
        G1[주차장 시스템<br/>구축]
        G2[다중 사이트<br/>연동]
    end
    
    Current -->|"검증 완료"| Goal
```

### 1.2 기술 검증 범위

| 검증 항목 | 상태 | 비고 |
|-----------|------|------|
| Kubernetes 클러스터 구축 | ✅ 완료 | 5노드 (3 Master + 2 Worker) |
| KubeEdge CloudCore 배포 | ✅ 완료 | Master01에 설치 |
| KubeEdge EdgeCore 연동 | ✅ 완료 | ADSL 환경 Edge Node Join |
| EdgeMesh 서비스 통신 | ✅ 완료 | 양방향 통신 확인 |
| NAT 환경 연결 | ✅ 완료 | 공인 IP 통한 연결 |

---

## 2. As-Is: 현재 테스트 환경

### 2.1 전체 구성도

```mermaid
flowchart TB
    subgraph Internet["인터넷"]
        NAT[공인 NAT IP<br/>220.118.52.235]
    end
    
    subgraph DataCenter["데이터센터 (사내)"]
        subgraph K8sCluster["Kubernetes 클러스터"]
            direction TB
            
            subgraph Masters["Master 노드 (Control Plane)"]
                M1[Master01<br/>10.52.1.170<br/>CloudCore]
                M2[Master02<br/>10.52.1.171]
                M3[Master03<br/>10.52.1.172]
            end
            
            subgraph Workers["Worker 노드"]
                W1[Worker01<br/>10.52.1.173]
                W2[Worker02<br/>10.52.1.174]
                W3[Worker03<br/>10.52.1.175]
            end
        end
    end
    
    subgraph ADSL["ADSL망 (회사 서버실)"]
        Edge[Edge Node<br/>Ubuntu Desktop<br/>175.114.4.118<br/>EdgeCore + EdgeMesh Agent]
    end
    
    NAT -->|"포트 포워딩"| M1
    M1 <-->|"HA"| M2
    M2 <-->|"HA"| M3
    
    M1 --> W1
    M1 --> W2
    M1 --> W3
    
    Edge -->|"Reverse Connection<br/>wss://220.118.52.235:10000"| NAT
    
    W1 <-.->|"EdgeMesh 터널"| Edge
    W2 <-.->|"EdgeMesh 터널"| Edge
    W3 <-.->|"EdgeMesh 터널"| Edge
```

### 2.2 노드 상세 정보

```mermaid
flowchart LR
    subgraph CloudSide["클라우드 측 (5노드)"]
        direction TB
        
        subgraph MasterNodes["Master 노드"]
            M1["Master01 (10.52.1.170)<br/>• Kubernetes Control Plane<br/>• CloudCore<br/>• EdgeMesh Gateway"]
            M2["Master02 (10.52.1.171)<br/>• Kubernetes Control Plane"]
            M3["Master03 (10.52.1.172)<br/>• Kubernetes Control Plane"]
        end
        
        subgraph WorkerNodes["Worker 노드"]
            W1["Worker01 (10.52.1.173)<br/>• 워크로드 실행"]
            W2["Worker02 (10.52.1.174)<br/>• 워크로드 실행"]
            W3["Worker03 (10.52.1.175)<br/>• 워크로드 실행"]
        end
    end
    
    subgraph EdgeSide["에지 측 (1노드)"]
        E["Edge Node (175.114.4.118)<br/>• Ubuntu Desktop<br/>• EdgeCore<br/>• EdgeMesh Agent"]
    end
    
    CloudSide <-->|"KubeEdge 연결"| EdgeSide
```

**노드 구성 테이블**:

| 노드명 | IP 주소 | 역할 | 설치 컴포넌트 |
|--------|---------|------|---------------|
| master01 | 10.52.1.170 | Master, CloudCore | K8s, CloudCore, EdgeMesh Gateway |
| master02 | 10.52.1.171 | Master | K8s Control Plane |
| master03 | 10.52.1.172 | Master | K8s Control Plane |
| worker01 | 10.52.1.173 | Worker | K8s kubelet |
| worker02 | 10.52.1.174 | Worker | K8s kubelet |
| worker03 | 10.52.1.175 | Worker | K8s kubelet |
| edge-node | 175.114.4.118 | Edge | EdgeCore, EdgeMesh Agent |

### 2.3 네트워크 구성

```mermaid
flowchart TB
    subgraph Networks["네트워크 구성"]
        direction TB
        
        subgraph CorpNet["사내망 (10.52.1.x)"]
            K8s[K8s 클러스터<br/>10.52.1.170 ~ 175]
        end
        
        subgraph NAT2["NAT/방화벽"]
            FW[공인 IP 매핑<br/>220.118.52.235 → 10.52.1.170]
        end
        
        subgraph ADSLNet["ADSL망"]
            EN[Edge Node<br/>175.114.4.118]
        end
    end
    
    EN -->|"아웃바운드 연결<br/>wss://220.118.52.235:10000"| FW
    FW --> K8s
    
    K8s -->|"응답"| FW
    FW -->|"터널"| EN
```

**네트워크 특성**:

| 구간 | 특성 | 해결 방안 |
|------|------|-----------|
| Edge → Cloud | NAT 뒤, 유동 IP 가능 | Reverse Connection (Edge가 먼저 연결) |
| Cloud → Edge | 직접 접근 불가 | EdgeMesh 터널링 사용 |
| Cloud 내부 | 사설망 (10.52.1.x) | 정상 통신 |

### 2.4 KubeEdge 연결 구조

```mermaid
sequenceDiagram
    participant Edge as Edge Node<br/>(175.114.4.118)
    participant NAT as NAT/FW<br/>(220.118.52.235)
    participant Cloud as Master01/CloudCore<br/>(10.52.1.170)
    
    Note over Edge,Cloud: 연결 수립 과정
    
    Edge->>NAT: 1. DNS 해결 (cloudcore.example.com)
    NAT->>Cloud: 2. 포트 포워딩 (10000)
    Edge->>Cloud: 3. WebSocket 연결 요청<br/>wss://220.118.52.235:10000
    Cloud->>Edge: 4. TLS 핸드셰이크
    Edge->>Cloud: 5. 인증서 기반 인증
    Cloud->>Edge: 6. 연결 승인
    
    Note over Edge,Cloud: 연결 완료 - 양방향 통신 채널 확립
    
    loop Keep-Alive
        Edge->>Cloud: 하트비트
        Cloud->>Edge: 하트비트 응답
    end
```

### 2.5 EdgeMesh 통신 검증

```mermaid
flowchart LR
    subgraph Cloud["클라우드"]
        SVC1[클라우드 서비스<br/>service.namespace.svc.cluster.local]
    end
    
    subgraph Edge["에지 노드"]
        SVC2[에지 서비스<br/>edge-service.default.svc.cluster.local]
    end
    
    SVC1 -->|"✅ EdgeMesh 터널"| SVC2
    SVC2 -->|"✅ EdgeMesh 터널"| SVC1
    
    Note1["검증 완료:<br/>양방향 서비스 통신"]
```

**검증 시나리오**:

| 방향 | 테스트 내용 | 결과 |
|------|-------------|------|
| Cloud → Edge | 클라우드 파드에서 에지 서비스 호출 | ✅ 성공 |
| Edge → Cloud | 에지 파드에서 클라우드 서비스 호출 | ✅ 성공 |
| DNS 해결 | service.namespace.svc.cluster.local | ✅ 성공 |

### 2.6 검증된 기능

```mermaid
mindmap
  root((검증 완료<br/>기능))
    연결성
      Reverse Connection
      NAT 트래버설
      mTLS 인증
      자동 재연결
    통신
      Cloud ↔ Edge
      EdgeMesh 터널링
      서비스 디스커버리
      DNS 해결
    관리
      kubectl logs/exec
      파드 배포
      노드 상태 확인
```

---

## 3. To-Be: 프로덕션 목표 아키텍처

### 3.1 목표 구성도

```mermaid
flowchart TB
    subgraph Internet["인터넷"]
        LB[로드밸런서<br/>공인 IP]
    end
    
    subgraph DataCenter2["데이터센터 (프로덕션)"]
        subgraph K8sProd["Kubernetes 클러스터"]
            direction TB
            M[Master 노드들<br/>HA 구성]
            W[Worker 노드들]
        end
        
        subgraph KubeEdge2["KubeEdge"]
            CC[CloudCore<br/>다중 인스턴스]
            GW[EdgeMesh Gateway]
        end
        
        subgraph Apps2["중앙 애플리케이션"]
            DASH[관리 대시보드]
            DB[(데이터베이스)]
            MON[모니터링]
        end
    end
    
    subgraph ParkingLots["주차장들 (프로덕션)"]
        direction TB
        
        subgraph PL1["주차장 A"]
            E1[EdgeCore<br/>+ EdgeMesh]
            C1[카메라]
            S1[센서]
        end
        
        subgraph PL2["주차장 B"]
            E2[EdgeCore<br/>+ EdgeMesh]
            C2[카메라]
            S2[센서]
        end
        
        subgraph PL3["주차장 C"]
            E3[EdgeCore<br/>+ EdgeMesh]
            C3[카메라]
            S3[센서]
        end
    end
    
    LB --> K8sProd
    K8sProd --> KubeEdge2
    KubeEdge2 --> Apps2
    
    KubeEdge2 <-->|"연결"| E1
    KubeEdge2 <-->|"연결"| E2
    KubeEdge2 <-->|"연결"| E3
    
    GW <-->|"P2P/릴레이"| E1
    GW <-->|"P2P/릴레이"| E2
    GW <-->|"P2P/릴레이"| E3
    
    C1 --> E1
    S1 --> E1
    C2 --> E2
    S2 --> E2
    C3 --> E3
    S3 --> E3
```

### 3.2 As-Is vs To-Be 비교

```mermaid
flowchart LR
    subgraph AsIs["As-Is (현재)"]
        direction TB
        A1[📦 클러스터: 6노드<br/>3 Master + 3 Worker]
        A2[📦 에지: 1노드<br/>ADSL 테스트 환경]
        A3[📦 통신: 기본 검증만<br/>서비스 통신 확인]
        A4[📦 워크로드: 테스트용<br/>샘플 앱]
    end
    
    subgraph ToBe["To-Be (목표)"]
        direction TB
        T1[📦 클러스터: 확장 가능<br/>+ Worker 노드 추가]
        T2[📦 에지: 다중 주차장<br/>실제 운영 환경]
        T3[📦 통신: 프로덕션급<br/>보안, 모니터링 강화]
        T4[📦 워크로드: 실제 서비스<br/>번호판 인식, 주차 관리]
    end
    
    AsIs -->|"확장"| ToBe
```

**상세 비교표**:

| 항목 | As-Is (현재) | To-Be (목표) |
|------|--------------|--------------|
| **클러스터 규모** | 6노드 (3M + 3W) | 확장 가능 구조 |
| **에지 노드** | 1개 (테스트용) | N개 (주차장 수) |
| **네트워크** | ADSL 테스트망 | 실제 주차장 네트워크 |
| **서비스** | 통신 검증용 샘플 | 주차 관리 실서비스 |
| **모니터링** | 미설치 | Prometheus + Grafana |
| **보안** | 기본 mTLS | 강화된 보안 정책 |
| **HA** | Master만 HA | 전체 컴포넌트 HA |

### 3.3 프로덕션 확장 로드맵

```mermaid
timeline
    title 프로젝트 확장 로드맵
    section Phase 1 (완료)
        테스트 환경 구축 : K8s 클러스터 (5노드)
                        : KubeEdge 연동
                        : EdgeMesh 통신 검증
    section Phase 2 (계획)
        주차장 파일럿 : 1개 주차장 연동
                      : 번호판 인식 앱 배포
                      : 모니터링 구축
    section Phase 3 (계획)
        다중 주차장 : 3개 주차장 연동
                    : 중앙 대시보드
                    : 데이터 분석
    section Phase 4 (계획)
        프로덕션 : 전체 주차장 확장
                 : 고가용성 강화
                 : 운영 자동화
```

### 3.4 Phase 2 상세 계획 (1개 주차장 파일럿)

```mermaid
flowchart TB
    subgraph Current["현재 준비됨"]
        C1[✅ K8s 클러스터]
        C2[✅ KubeEdge 연동]
        C3[✅ EdgeMesh 통신]
    end
    
    subgraph Phase2["Phase 2: 파일럿 주차장"]
        direction TB
        
        subgraph Tasks["추가 작업"]
            T1[🔧 모니터링 구축<br/>Prometheus + Grafana]
            T2[🔧 번호판 인식 앱<br/>컨테이너화]
            T3[🔧 주차장 하드웨어<br/>카메라, 센서 연동]
            T4[🔧 관리 대시보드<br/>웹 UI 개발]
        end
    end
    
    Current --> Phase2
```

**Phase 2 체크리스트**:

| 작업 항목 | 상세 내용 | 예상 기간 |
|-----------|-----------|-----------|
| 모니터링 | Prometheus, Grafana, AlertManager | 1주 |
| 앱 컨테이너화 | 번호판 인식, 센서 수집 앱 | 2주 |
| 하드웨어 연동 | 카메라, 센서, 게이트 제어 | 2주 |
| 대시보드 | 주차 현황, 이력 조회 UI | 2주 |
| 통합 테스트 | 전체 시나리오 검증 | 1주 |

---

## 4. 기술 검증 결과

### 4.1 검증 완료 항목

```mermaid
flowchart LR
    subgraph Verified["검증 완료 ✅"]
        V1[K8s 클러스터<br/>정상 동작]
        V2[KubeEdge 연결<br/>Reverse Connection]
        V3[EdgeMesh 통신<br/>양방향 서비스]
        V4[NAT 환경<br/>연결 성공]
    end
```

### 4.2 검증 결과 상세

| 검증 항목 | 테스트 방법 | 결과 | 비고 |
|-----------|-------------|------|------|
| **클러스터 상태** | `kubectl get nodes` | ✅ 5노드 Ready | 정상 |
| **CloudCore 동작** | `kubectl get pods -n kubeedge` | ✅ Running | 정상 |
| **Edge 노드 연결** | `kubectl get nodes` | ✅ edge-node Ready | 정상 |
| **서비스 통신** | curl service.namespace.svc | ✅ 응답 확인 | 정상 |
| **DNS 해결** | nslookup 서비스명 | ✅ 정상 해결 | 정상 |

### 4.3 네트워크 구성 검증

```mermaid
flowchart TB
    subgraph TestResults["네트워크 테스트 결과"]
        direction TB
        
        subgraph Success["성공 ✅"]
            S1[Edge → Cloud 연결]
            S2[Cloud → Edge 터널링]
            S3[서비스 DNS 해결]
            S4[양방향 통신]
        end
        
        subgraph Env["테스트 환경"]
            E1[사내망: 10.52.1.x]
            E2[공인 IP: 220.118.52.235]
            E3[ADSL Edge: 175.114.4.118]
        end
    end
    
    Env --> Success
```

---

## 5. 포트 및 방화벽 구성

### 5.1 현재 포트 구성

```mermaid
flowchart TB
    subgraph CloudSide["클라우드 (Master01)"]
        direction TB
        P10000[10000 - WebSocket]
        P10001[10001 - QUIC (선택)]
        P10002[10002 - 인증서]
        P10003[10003 - CloudStream]
        P10004[10004 - Tunnel]
        P20006[20006 - EdgeMesh]
    end
    
    subgraph NATConfig["NAT/방화벽 설정"]
        NAT[220.118.52.235<br/>→ 10.52.1.170<br/>포트 포워딩]
    end
    
    subgraph EdgeSide["에지 (Edge Node)"]
        E[아웃바운드만 사용]
    end
    
    NATConfig --> CloudSide
    EdgeSide -->|"연결"| NATConfig
```

### 5.2 포트 매핑 테이블

| 공인 IP | 내부 IP | 포트 | 용도 | 상태 |
|---------|---------|------|------|------|
| 220.118.52.235 | 10.52.1.170 | 10000 | WebSocket (CloudHub) | ✅ 개방 |
| 220.118.52.235 | 10.52.1.170 | 10001 | QUIC (선택) | 🔶 선택 |
| 220.118.52.235 | 10.52.1.170 | 10002 | 인증서 발급 | ✅ 개방 |
| 220.118.52.235 | 10.52.1.170 | 10003 | CloudStream | ✅ 개방 |
| 220.118.52.235 | 10.52.1.170 | 10004 | Tunnel | ✅ 개방 |
| 220.118.52.235 | 10.52.1.170 | 20006 | EdgeMesh | ✅ 개방 |

---

## 6. 다음 단계

### 6.1 즉시 진행 가능 작업

```mermaid
flowchart LR
    subgraph Ready["준비됨"]
        R1[✅ 기반 인프라]
        R2[✅ 연결 검증]
        R3[✅ 통신 테스트]
    end
    
    subgraph Next["다음 작업"]
        N1[📊 모니터링 구축]
        N2[🚀 앱 배포 테스트]
        N3[📹 하드웨어 연동]
    end
    
    Ready --> Next
```

### 6.2 추천 진행 순서

| 순서 | 작업 | 내용 | 우선순위 |
|------|------|------|----------|
| 1 | **모니터링 구축** | Prometheus + Grafana 설치 | 높음 |
| 2 | **샘플 앱 배포** | 실제 워크로드 테스트 | 높음 |
| 3 | **보안 강화** | 인증서, 네트워크 정책 | 중간 |
| 4 | **HA 구성** | CloudCore 다중 인스턴스 | 중간 |
| 5 | **주차장 연동** | 실제 주차장 환경 구축 | 높음 |

### 6.3 기술 부채 및 개선 사항

```mermaid
flowchart TB
    subgraph Issues["개선 필요 사항"]
        direction TB
        I1[🔧 CloudCore 단일 인스턴스<br/>→ HA 구성 필요]
        I2[🔧 모니터링 미설치<br/>→ Prometheus 구축 필요]
        I3[🔧 백업 정책 없음<br/>→ etcd 백업 구성 필요]
    end
    
    subgraph Solutions["해결 방안"]
        direction TB
        S1[CloudCore Deployment<br/>replicas: 3]
        S2[Helm Chart로<br/>Prometheus 설치]
        S3[Velero 또는<br/>스크립트 백업]
    end
    
    Issues --> Solutions
```

---

## 7. 요약

### 7.1 현재 성과

```mermaid
pie title 구축 진행률
    "완료" : 20
    "진행 중" : 20
    "계획" : 60
```

### 7.2 핵심 요약표

| 구분 | 내용 |
|------|------|
| **완료된 작업** | K8s 클러스터(6노드), KubeEdge 연동, EdgeMesh 통신 검증 |
| **검증된 기능** | Reverse Connection, NAT 트래버설, 양방향 서비스 통신 |
| **현재 환경** | 사내망(10.52.1.170 ~ 175) + ADSL Edge(175.114.4.118) |
| **다음 단계** | 모니터링 구축 → 앱 배포 → 주차장 파일럿 |
| **최종 목표** | 다중 주차장 실시간 관리 시스템 |

### 7.3 기술적 성취

```mermaid
flowchart LR
    subgraph Achievements["기술적 성취"]
        A1[🏆 NAT/방화벽 환경에서<br/>에지 노드 연결 성공]
        A2[🏆 유동 IP 환경에서<br/>안정적 통신 확보]
        A3[🏆 EdgeMesh로<br/>크로스 네트워크 통신]
        A4[🏆 Kubernetes 네이티브<br/>에지 관리]
    end
```

---

## 부록: 환경 정보

### A. 클러스터 정보

```bash
# 노드 상태
kubectl get nodes -o wide

# NAME       STATUS   ROLES           AGE   VERSION   INTERNAL-IP
# master01   Ready    control-plane   30d   v1.33.x   10.52.1.170
# master02   Ready    control-plane   30d   v1.33.x   10.52.1.171
# master03   Ready    control-plane   30d   v1.33.x   10.52.1.172
# worker01   Ready    <none>          30d   v1.33.x   10.52.1.173
# worker02   Ready    <none>          30d   v1.33.x   10.52.1.174
# worker03   Ready    <none>          30d   v1.33.x   10.52.1.175
# edge-node  Ready    agent,edge      7d    v1.31.x   175.114.4.118
```

### B. KubeEdge 상태

```bash
# CloudCore 상태
kubectl get pods -n kubeedge

# NAME                         READY   STATUS    AGE
# cloudcore-xxxxxx-xxxxx       1/1     Running   7d

# 에지 노드 확인
kubectl get nodes -l node-role.kubernetes.io/edge=
# NAME       STATUS   ROLES       AGE
# edge-node  Ready    agent,edge  7d
```

### C. EdgeMesh 상태

```bash
# 서비스 통신 테스트
kubectl exec -it <cloud-pod> -- curl http://<edge-service>.<namespace>.svc.cluster.local:<port>
# 응답 확인 ✅

kubectl exec -it <edge-pod> -- curl http://<cloud-service>.<namespace>.svc.cluster.local:<port>
# 응답 확인 ✅
```

---

**참고 문헌**:
- KubeEdge 공식 문서: https://kubeedge.io/docs/
- EdgeMesh 문서: https://edgemesh.netlify.app/
- KubeEdge GitHub: https://github.com/kubeedge/kubeedge
