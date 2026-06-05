# WAS 서버 표준 설정 가이드라인 V3

## 1. 계층별 핵심 파라미터 산정 가이드

| 파라미터 | 산정 공식 및 기준 | 비고 |
| :--- | :--- | :--- |
| **maxThreads** | `min(CPU_cores * 50, 500)` | 4 Core 기준 200 (Tomcat 기본값) |
| **minSpareThreads** | `maxThreads / 8` | 200 스레드 기준 25 설정 |
| **acceptCount** | `100` 고정 | 대기 큐 백로그 표준값 |
| **maxConnections** | `8,192` 고정 | NIO 커넥터 수용 한계 수치 |
| **maxPoolSize (DB)** | `(DB_Cores * 2) + 여유량` | WAS 자원이 아닌 DB 서버 스펙 기준 산정 |

---

## 2. 인프라 자원 스펙별 표준 설정값 (인스턴스당)

> **GC 방식 수정 반영**: 컨설팅사 자문 결과에 따라, Heap 4GB 이하 소형 힙 환경에서 G1GC 적용 시 레이어 쪼개기(Region 1M~2M)로 인한 GC 오버헤드가 발생하므로 **Parallel GC로 전면 수정**하였습니다.

| 호스트 RAM | 인스턴스 수 | 인스턴스당 Heap (Xms=Xmx) | 적용 GC 종류 | 인스턴스당 maxPoolSize |
| :--- | :---: | :--- | :--- | :---: |
| **4 GB** | 1 | **2,048m** | **Parallel GC** (`-XX:+UseParallelGC`) | 20 |
| **8 GB** | 2 | **2,560m** | **Parallel GC** (`-XX:+UseParallelGC`) | 20 ~ 30 |
| **16 GB** | 3 | **3,584m** | **Parallel GC** (`-XX:+UseParallelGC`) | 20 ~ 30 |
| **32 GB** | 4 | **5,120m** | **G1 GC** (`-XX:+UseG1GC`) | 30 |

* **Metaspace 설정 (공통)**: Min `256m` / Max `512m` 고정 (역전 현상 및 입력 오류 방지)
* **Heap 분할 공식**: `floor(호스트_RAM * 0.625) / 인스턴스_수` (단, 4GB 단일 호스트는 OS 가용량 확보를 위해 50%인 2,048m 보수적 할당)

### GC Guide
`호스트 4GB / 8GB / 16GB 환경 (인스턴스당 힙 2GB ~ 2.5GB)`

Parallel GC 권장: 불필요한 메타데이터 낭비를 막고, 거대 객체 이슈를 회피하며, 제한된 CPU/메모리 자원 내에서 최고의 처리량(TPS)을 뽑아내기 위함.

`호스트 32GB 환경 (인스턴스당 힙 5GB 이상 스케일아웃)`

G1 GC 전환: 이 단계부터는 리전 크기가 최소 4MB 이상으로 확보되므로, 거대 객체 리스크가 줄어들고 늘어난 힙 크기 대비 멈춤 시간을 제어하는 G1 본연의 이득을 볼 수 있음.

---

## 3. 타임아웃 캐스케이드 (Timeout Cascade) 표준값

상위 계층이 하위 계층보다 먼저 연결을 끊도록 설정하여 프록시 레이스 컨디션(간헐적 502/503 에러) 및 무효 커넥션 예외를 차단합니다.

### 3.1 Web Server (Apache) -> WAS (Tomcat/Liberty)
* **Apache keepAliveTimeout**: `3s`
* **WAS keepAliveTimeout**: `15s` (Spring Boot / 독립형 Tomcat)
  * *주의*: Apache 리버스 프록시 환경에서는 `ProxyPass ttl`이 KeepAliveTimeout보다 유휴 커넥션을 먼저 관리하므로, Apache ProxyPass ttl값을 10초로 설정하는것을 권장(default 60).
  WAS의 keepAliveTimeout은 내부 표준 프로퍼티 규격(`15s`)에 맞춰 벤더 최적화 값을 유지합니다.

### 3.2 WAS (HikariCP) -> DB (PostgreSQL)
* **HikariCP maxLifetime**: `1,740,000ms (29분)` (PG idle_session_timeout보다 반드시 1분 이상 짧게 설정)
* **HikariCP connectionTimeout**: `30,000ms (30초)` (풀 획득 대기 시간)
* **HikariCP minimumIdle**: `= maxPoolSize` (Fixed-size pool 유지, 풀 축소/확장 오버헤드 제거)
* **HikariCP keepaliveTime**: `60,000ms (1분)`
  * 주의: WAS와 DB 사이에 방화벽(Firewall)이 존재하는 경우, 방화벽의 세션 유휴 타임아웃(Idle Timeout)에 의해 커넥션이 무단 차단되는 것을 방지하기 위해 keepaliveTime을 방화벽 타임아웃보다 짧은 주기(표준 4분이지만, 장애복구 고려하여 1분으로 설)로 반드시 명시해야 합니다. (JDBC 4이상을 지원하므로 별도의 connectionTestQuery 지정을 지양하고 드라이버 자체 isValid() 메커니즘 활용 권장)
* **PG idle_session_timeout**: `1,800,000ms (30분)` (DB 서버 설정값)

---

## 4. WAS 벤더별 실무 설정 스크립트 & 프로퍼티

### 4.1 Apache Tomcat 9.x (독립형)
#### `server.xml`
```xml
<Connector port="8080" protocol="org.apache.coyote.http11.Http11NioProtocol"
           maxThreads="200"
           minSpareThreads="25"
           acceptCount="100"
           maxConnections="8192"
           connectionTimeout="20000"
           keepAliveTimeout="15000"
           maxKeepAliveRequests="100"
           enableLookups="false"
           compression="on"
           compressionMinSize="2048" />
```

`setenv.sh (8GB 호스트 / 인스턴스당 Heap 2.5GB 기준)`
```bash
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseParallelGC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -XX:HeapDumpPath=/var/log/tomcat/heapdump.hprof \
           -Xlog:gc*:file=/var/log/tomcat/gc.log:time,uptime,level,tags:filecount=10,filesize=50M"
```
### 4.2 Spring Boot 내장 Tomcat (Spring Boot 3.x 규격)
`application.yml`

```yaml
server:
  tomcat:
    threads:
      max: 200
      min-spare: 25
    max-connections: 8192
    accept-count: 100
    connection-timeout: 20s
    keep-alive-timeout: 15s
    max-keep-alive-requests: 100
```
`JVM 실행 옵션 (8GB 호스트 / 인스턴스당 Heap 2.5GB 기준)`
```bash
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseParallelGC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=10,filesize=50M"
```

### 4.3 IBM WebSphere Liberty 23.x
`server.xml`
```xml
<httpEndpoint id="defaultHttpEndpoint" host="*" httpPort="9080" httpsPort="9443">
  <httpOptions keepAliveTimeout="15s" />
</httpEndpoint>

<executor id="defaultExecutor" coreThreads="8" maxThreads="200" />

<connectionManager id="defaultConnectionManager"
                   maxPoolSize="15"
                   minPoolSize="15"
                   connectionTimeout="30s"
                   maxIdleTime="900s"
                   agedTimeout="1740s"
                   reapTime="60s"
                   purgePolicy="FailingConnectionOnly" />
```

> **사내 방화벽 임계치(TCP 30분/1800초) 검증 결과 반영**
>
> 기존 `maxIdleTime="1800s"`는 방화벽 TCP 유휴 타임아웃(1800초)과 정확히 일치하여, 방화벽이 커넥션을 드롭한 시점과 Liberty가 커넥션을 정리하려는 시점이 경합(race condition)하는 구간이 존재했습니다. 고정 풀(Fixed-size pool, `minPoolSize=15`=`maxPoolSize=15`) 환경에서는 방화벽에 의해 무단 차단된 커넥션이 풀에 잔류하여 장애를 유발할 수 있습니다.
>
> | 파라미터 | 변경 전 | 변경 후 | 설계 근거 |
> | :--- | :--- | :--- | :--- |
> | `maxIdleTime` | 1800s | **900s** | 방화벽 타임아웃(1800s)의 50% 수준으로 단축. 유휴 커넥션을 방화벽 드롭 이전에 풀에서 안전하게 제거 |
> | `agedTimeout` | (미설정) | **1740s** | 커넥션 최대 수명을 PG `idle_session_timeout`(1800s)보다 60초 짧게 설정하여 DB 단에서의 강제 차단 방지 |
> | `reapTime` | 300s | **60s** | 풀 정리(reaper) 주기를 60초로 단축하여 `maxIdleTime`/`agedTimeout` 도달 커넥션을 신속히 회수 |

`jvm.options (8GB 호스트 / 인스턴스당 Heap 2.5GB 기준)`
```text

-Xms2560m
-Xmx2560m
-XX:MetaspaceSize=256m
-XX:MaxMetaspaceSize=512m
-XX:+UseParallelGC
-XX:+HeapDumpOnOutOfMemoryError
-Xlog:gc*:file=/var/log/wlp/gc.log:time,uptime,level,tags:filecount=10,filesize=50M

```

---

## 5. 공유 DB 환경 커넥션 풀 가용 가이드 (70% Ceiling Rule)
단일 DB를 여러 서비스가 공유할 때 전사 장애 전파를 막기 위한 인스턴스별 배정 수치입니다.

대원칙: 모든 애플리케이션의 maxPoolSize 총합 <= DB max_connections * 0.7

### 팀별 표준 설정 점검 및 보정 내역

| 팀 / 서비스 | 현행 Java 버전 | 마이그레이션 목표 | 현행 풀 설정 | **최종 확정 maxPoolSize** | 사유 및 보정 방향 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **플랫폼개발 (Nice Park)** | 17 | **현행 유지** | 5 | **20** | 기존 설정 과소로 인한 성능 제한 보정 |
| **플랫폼개발 (Nice Charger)** | 15, 25 | **현행 유지** | 100 / 20 | **20 ~ 30** | 과도한 풀 설정 축소 (웹 100 $\rightarrow$ 20~30) |
| **CL플랫폼 (CLS 전용)** | 15.0.2 | **현행 유지** | 50 | 15 |  현금정보계와 같은 서버 사용. 인스턴스당 15로 제한. maxThreads=200 제한 |
| **주차서비스 (Tomcat 9.x)** | 15.0.2 | **현행 유지** | 100 | **20 ~ 30** | 과대 설정 축소 (공유 DB 환경 리소스 고갈 방지) |
| **현금정보계 (Liberty 23.x)** | 15.0.2 | **현행 유지** | 50 | **15** | 7개 컨테이너 다중화 환경 감안, 인스턴스당 15로 제한 |

### Java 버전 마이그레이션 정책

> 현행 운영 서비스의 Java 버전은 즉시 변경하지 않으며, 아래 원칙에 따라 점진적 전환을 진행한다.

| 구분 | 정책 | 상세 |
| :--- | :--- | :--- |
| **신규 프로젝트** | **Java 25 LTS 적용** | 2026년 6월 기준, 최신 LTS 버전으로 빌드 타겟 설정. Spring Boot 4.x 이상 사용 권장 |
| **기존 운영 서비스** | **현행 유지** | 현재 사용 중인 Java 버전(15, 17, 25)을 그대로 유지. 강제 버전 업그레이드 지양 |
| **점진적 마이그레이션** | **각 팀 재량** | JDK 업데이트 시기 및 방식은 각 팀의 배포 주기, QA 여력, 의존성 호환성을 고려하여 자율 결정 |
| **마이그레이션 권장 순서** | Non-LTS $\rightarrow$ 최신 LTS | Java 15(Non-LTS) 운영 서비스는 차기 정기 배포 주기에 맞춰 Java 25 LTS로의 전환을 권장. 단, 시스템 안정성이 최우선이므로 강제 일정은 없음 |
| **호환성 검증** | 필수 | JDK 버전 변경 시 애플리케이션 전체 회귀 테스트 및 GC 튜닝 재수행 필수. 특히 G1 GC $\leftrightarrow$ Parallel GC 전환 시 GC 로그 기반 성능 검증 필요 |
---

## 6. OS 커널 최적화 설정 파라미터
WAS가 실행되는 인프라 호스트 OS 레벨에 필수 반영할 설정값입니다.

```ini
# /etc/sysctl.d/99-was-tuning.conf
vm.swappiness = 10
fs.file-max = 100000
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.core.somaxconn = 2048
```

```bash
# 보안 셸 내부 또는 실행 스크립트 적용 (ulimit)
ulimit -n 65536
ulimit -u 4096
```