# WAS Server 표준 설정 가이드라인 V1

> **설계 기준**: 컨설팅사 권장 3-Tier Capacity Rule (Web Server -> WAS -> DB)

> **원천**: `source/apache-tuning-guide.md` (Apache 튜닝 가이드 V3.1), `harness/vendor-research.md`

> **대상**: Apache Tomcat 9.x, Spring Boot 내장 Tomcat, IBM WebSphere Liberty 23.x

> **가정**: 4 Core CPU / 4~32GB RAM (Apache 가이드와 동일 기준)

---

## 1. 설계 원칙: 3-Tier Capacity Planning

```
Web Server (Apache)     --->     WAS Server     --->     Database
MRW (MaxRequestWorkers)          maxThreads                maxPoolSize
       |                             |                          |
       +--- 처리량 비례 감소 ------->+                          |
                                      +--- 자원 독립 산정 ----->+
```

| 계층 | 핵심 파라미터 | 산정 기준 | 의미 |
| :--- | :--- | :--- | :--- |
| **Web Server** | MaxRequestWorkers | RAM + CPU 기반 | 클라이언트 연결을 모두 수용 (정적 + 동적 + KeepAlive) |
| **WAS** | maxThreads | **CPU 코어 수** 기반 | 동적 요청 처리 스레드 (정적/KeepAlive 제외한 실제 워커) |
| **DB** | maxPoolSize | **DB 서버 CPU 코어 수 + 공유 분할** 기반 | DB 연결 풀 (WAS 자원과 독립 산정) |

> **설계 변경 이력**: 기존 1/4 비율을 "Web -> WAS -> DB 모든 파라미터에 선형 적용"하는 것은
> **치명적 설계 오류(Anti-Pattern)**로 판명되었다. (상세 분석은 Section 3 참조)
> 각 계층은 자원의 비용 구조가 근본적으로 다르므로, 독립적인 산정 기준을 적용한다.

---

## 2. Web Server -> WAS 파라미터 매핑

| Apache (Event MPM) | WAS (Tomcat/Liberty) | 관계 | 비고 |
| :--- | :--- | :--- | :--- |
| MaxRequestWorkers | maxThreads | MRW / 4 | 동시 처리 워커 수 |
| MinSpareThreads | minSpareThreads | MinSpare / 4 | 대기 스레드 최소 |
| MaxSpareThreads | -- | 미매핑 | Tomcat은 MaxSpareThreads 미사용 |
| ListenBacklog (1024) | acceptCount | Backlog / 4 | 대기 큐 |
| 총 연결 한계 | maxConnections | 총연결 / 4 | 최대 연결 수 |
| **KeepAliveTimeout (3s)** | **keepAliveTimeout** | **1:1 매핑** | KeepAlive 연결 유휴 대기 시간. WAS는 ms 단위 |
| -- | connectionTimeout | 독립 설정 | 요청 라인/헤더 읽기 비즈니스 제한 시간. 20,000~60,000ms |
| MaxConnectionsPerChild | -- | 미매핑 | WAS는 프로세스 재시작 없음 |

---

## 3. Anti-Pattern 분석: 선형 비례 1/4 규칙의 실패

> 본 절에서는 "모든 계층에 동일한 1/4 비율을 적용"하는 방식이
> **왜 동적 티어 아키텍처에서 치명적인 설계 오류인지**를 분석한다.
> **본 섹션의 수치는 절대 프로덕션에 적용해서는 안 된다.**

### 3.1 실패 사례: 선형 1/4 매핑 수치

Apache Event MPM 전략 B 기준값에서 각 계층에 1/4을 선형 적용한 결과:

| RAM | Apache MRW | WAS maxThreads (MRW/4) | DB maxPoolSize (maxThreads/4) |
| :--- | :---: | :---: | :---: |
| 4 GB | 2,856 | 714 | **178** |
| 8 GB | 6,120 | 1,530 | **382** |
| 16 GB | 9,600 | 2,400 | **600** |
| 32 GB | 25,600 | 6,400 | **1,600** |

### 3.2 실패 메커니즘 분석: 왜 이 수치가 시스템을 마비시키는가

#### (1) 자원 비용의 비대칭성: 소켓(Socket) vs 세션(Session)

| 계층 | 연결 1개당 자원 비용 | 단위 |
| :--- | :--- | :--- |
| **Web Server (Apache)** | 소켓 + 버퍼 (~8KB) | 비동기 이벤트, 커널 영역 처리 |
| **WAS (Tomcat)** | 스레드 스택 (1MB) + Heap 객체 | OS 스레드 1:1 매핑, 컨텍스트 스위칭 비용 |
| **DB (PostgreSQL)** | 프로세스/스레드 (~10MB) + 세션 상태 + 트랜잭션 컨텍스트 + Lock 테이블 | 상태 유지(Stateful), 디스크 I/O 동반 |

Web Server의 비동기 소켓 연결은 수단(수천 개)이 가능하지만, DB의 상태 유지 세션은
비동기 처리가 불가능하며 각 연결이 독립적인 트랜잭션 상태와 Lock 자원을 소비한다.
이 두 자원을 동일한 선형 비율로 산정하는 것은 아키텍처적으로 성립하지 않는다.

#### (2) DB 리소스 고갈 및 Lock 경합 폭발

`maxPoolSize = 1,600`이 단일 애플리케이션에서 단일 DB로 연결될 때의 파급:

```
1. PostgreSQL 기본 max_connections = 100~200 (운영 환경 일반적 설정)
   -> 1,600개 연결 시도 중 1,400~1,500개는 즉시 거부 (FATAL: sorry, too many clients)

2. 연결 수용 자체가 가능하다 하더라도 (max_connections = 2000으로 상향한 경우):
   -> PostgreSQL 연결당 메모리: ~10MB (work_mem, 컨텍스트 포함)
   -> 1,600 x 10MB = 16GB를 DB 서버 메모리만으로 소모
   -> shared_buffers, 캐시를 위한 메모리 부족 -> 디스크 I/O 폭증

3. Lock 경합 지수:
   -> 활성 트랜잭션 1,600개가 동시에 동일 테이블/인덱스에 접근
   -> PostgreSQL의 Lock Manager는 procarray를 순차 탐색 (O(n) 비용)
   -> 1,600개 연결에서 Lock 충돌 탐지만으로 CPU 병목 발생

4. 장애 전파 (Cascade Failure):
   -> HikariCP가 1,600개 풀을 유지하기 위해 주기적으로 연결 생성/검증
   -> DB가 과부하로 응답 지연 -> connectionTimeout 초과 -> 풀 전체 무효화
   -> 재연결 Storm 발생 -> DB 완전 마비 -> 전사 서비스 중단
```

#### (3) 공유 DB 환경에서의 다중 애플리케이션 충돌

실제 운영 환경에서는 하나의 DB 서버를 여러 팀/애플리케이션이 공유한다.
단일 애플리케이션이 maxPoolSize=600~1,600을 점유하면 다른 서비스의 커넥션조차 확보하지 못해
**DB 하나의 장애가 전사 시스템으로 전파**된다.

### 3.3 Anti-Pattern 결론

> **선형 비례(1/4) 적용은 다음 이유로 프로덕션에서 절대 금지한다:**
>
> 1. Web의 비동기 소켓과 DB의 상태 유지 세션은 자원 비용이 근본적으로 다름
> 2. DB 커넥션 풀은 WAS 스레드 수나 RAM 크기에 비례하지 않음
> 3. 공유 DB 환경에서 단일 앱의 과도한 풀 점유는 타 서비스 장애를 유발
> 4. 1,600개 풀은 Lock 경합과 메모리 고갈로 DB 서버 자체를 마비시킴

---

## 4. 표준 설정 가이드라인

> 각 계층의 자원 특성에 맞는 독립 산정 기준을 적용한 프로덕션 표준 설정안.
> WAS maxThreads는 **CPU 코어 수**, DB maxPoolSize는 **DB 서버 코어 수 + 공유 분할** 기반.

### 4.1 산정 기준

| 파라미터 | 산정 방식 | 근거 |
| :--- | :--- | :--- |
| **maxThreads** | `min(CPU_cores * 50, 500)` (WAS CPU 코어 기준) | Tomcat 기본값 200, 4 Core에서 200이 최적 |
| **maxPoolSize** | HikariCP 공식: `DB_Cores * 2 + 스팬들 수` (DB 서버 코어 기준) | HikariCP Wiki (Brett Wooldridge) |
| **minSpareThreads** | maxThreads / 8 | Tomcat 기본 25 (200/8=25)과 일치 |
| **acceptCount** | 100 (기본값) | Tomcat 기본 100이 대부분의 워크로드에 적합 |
| **Heap** | Container RAM * 50~70% (고정) | JVM 튜닝 가이드 표준 |

### 4.2 Thread 설정 (WAS CPU 코어 수 기준)

| CPU 코어 | maxThreads | minSpareThreads | acceptCount | maxConnections | 비고 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 2 | 100 | 10 | 100 | 8,192 | 소규모/개발 |
| 4 | **200** | **25** | **100** | **8,192** | **표준 (Tomcat 기본값)** |
| 8 | 400 | 50 | 200 | 8,192 | 중규모 |
| 16 | 500 | 50 | 200 | 8,192 | 대규모 (Tomcat 권장 상한) |

> maxThreads 산출 공식: `min(CPU_cores * 50, 500)`
> Tomcat은 NIO 커넥터(8.5+ 기본)를 사용하므로 maxConnections=8192로 충분.

### 4.3 DB Connection Pool 설정 (DB 서버 코어 기반)

#### 기본 원칙: maxPoolSize는 WAS 자원이 아닌 DB 서버 자원으로 산정

```
잘못된 산정: maxPoolSize = maxThreads / 4   (WAS 자원 기준)
올바른 산정: maxPoolSize = DB_Cores * 2 + N  (DB 서버 자원 기준)
```

| DB 서버 CPU 코어 | HikariCP 공식 결과 | **표준 maxPoolSize** | 비고 |
| :--- | :---: | :---: | :--- |
| 4 Core | (4 * 2) + 2 = 10 | **20** | 기본 표준 (여유 포함) |
| 8 Core | (8 * 2) + 2 = 18 | **20~30** | 표준 상한 |
| 16 Core | (16 * 2) + 2 = 34 | **30~50** | 대규모 DB (공유 환경에서는 인스턴스당 30 이하 권장) |

> **인스턴스당 기본 표준**: maxPoolSize = **20~30**
> 특별한 사유(벤치마크 기반 근거)가 없는 한 30을 초과하지 않는다.

#### 스케일 아웃 전략: 단일 호스트 RAM 분할 원칙

단일 호스트(물리 서버 또는 VM) 내에서 다중 WAS 인스턴스를 운영할 때,
각 인스턴스의 Heap은 **[호스트 총 가용 RAM x JVM 최대 점유율(약 60~70%)] / 인스턴스 수**로 엄격히 분할한다.
Metaspace, OS 커널, 페이지 캐시를 위한 여유 공간을 반드시 확보해야 한다.

| 호스트 RAM | 인스턴스 수 | 인스턴스당 Heap (Xms=Xmx) | JVM 총 점유 | 호스트 점유율 | per-instance maxPoolSize | **총 DB 연결** | 비고 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| 4 GB | 1 | **2,048m** | 2,048m | 50% | 20 | **20** | 단일 인스턴스 |
| 8 GB | 2 | **2,560m** | 5,120m | 62.5% | 20~30 | **40~60** | 이중화 권장 |
| 16 GB | 3 | **3,584m** | 10,752m | 65.6% | 20~30 | **60~90** | 3-way 분할 |
| 32 GB | 4 | **5,120m** | 20,480m | 62.5% | 30 | **120** | 4-way 분할 필수 |

> **Heap 분할 산출**: `floor(호스트_RAM * 0.625) / 인스턴스_수` (1024MB 단위 절삭)
> - 4 GB: floor(4096 * 0.625) / 1 = 2,560 -> 실제 할당 2,048m (단일 인스턴스는 50% 보수적 할당)
> - 8 GB: floor(8192 * 0.625) / 2 = 2,560m
> - 16 GB: floor(16384 * 0.625) / 3 = 3,413 -> 3,584m (3584 * 3 = 10,752 = 65.6%)
> - 32 GB: floor(32768 * 0.625) / 4 = 5,120m
>
> **잔여 RAM 용도**: OS 커널, 페이지 캐시, Metaspace(256~512m x N), Direct Buffer, 컨테이너 오버헤드.
> 32GB의 경우 잔여 약 12GB로 Metaspace 4 x 512m + OS/커널 = 충분한 여유 확보.

#### HikariCP 공통 설정 (모든 환경)

| 파라미터 | 표준값 | 비고 |
| :--- | :--- | :--- |
| **maxLifetime** | 1,740,000ms (29min) | DB wait_timeout(30min)보다 짧게 |
| **connectionTimeout** | 30,000ms (30s) | 풀 획득 대기 시간 (소켓 수명과 무관) |
| **minimumIdle** | = maxPoolSize | Fixed-size pool (HikariCP 권장) |
| **idleTimeout** | 600,000ms (10min) | minimumIdle < maxPoolSize인 경우만 동작. fixed-size에서는 무의미 |
| **leakDetectionThreshold** | 60,000ms (60s) | 커넥션 누수 탐지 (프로덕션 권장) |

### 4.4 JVM 메모리 설정 (인스턴스당)

> 단일 호스트 내 다중 인스턴스 환경에서 각 인스턴스에 할당하는 JVM 설정.
> Heap은 호스트 RAM을 인스턴스 수로 분할한 값(4.3절 스케일 아웃 표 참조)을 적용한다.

| 호스트 RAM | 인스턴스 수 | 인스턴스당 Heap (Xms=Xmx) | Metaspace Min | Metaspace Max | GC | 비고 |
| :--- | :---: | :--- | :--- | :--- | :--- | :--- |
| 4 GB | 1 | **2,048m** | 256m | 256m | G1 GC | 단일. 메모리 여유 최소 |
| 8 GB | 2 | **2,560m** | 256m | 512m | G1 GC | 이중화. 인스턴스당 2.5GB |
| 16 GB | 3 | **3,584m** | 256m | 512m | G1 GC | 3-way 분할. 인스턴스당 3.5GB |
| 32 GB | 4 | **5,120m** | 256m | 512m | G1 GC | 4-way 분할 필수. 인스턴스당 5GB |

> **Heap 분할 원칙**: 프로덕션에서 Xms = Xmx 고정. Heap은 호스트 RAM의 62.5%를 인스턴스 수로 분할.
> 4 GB 단일 인스턴스는 예외적으로 50% 보수적 할당 (Metaspace + OS 여유 확보).
> 32 GB 초과 호스트 또는 인스턴스당 Heap 5GB 초과 시 G1 GC 대신 ZGC(Java 21+) 전환 고려.

### 4.5 WAS 종류별 적용 상세

#### 4.5.1 Apache Tomcat 9.x (독립) -- 주차서비스팀

```xml
<!-- server.xml - Connector 설정 (4 Core / 8GB 호스트 / 인스턴스당 2,560m) -->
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

<!--
  connectionTimeout : 요청 라인/헤더 읽기 비즈니스 제한 시간 (ms)
  keepAliveTimeout  : KeepAlive 연결 유휴 대기 시간 (ms).
                      Apache ProxyPass ttl보다 길게 설정하여
                      상위 계층이 먼저 안전하게 연결을 닫도록 보장.
-->
```

```bash
# JVM 옵션 (setenv.sh, 8GB 호스트 / 인스턴스당)
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseG1GC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -XX:HeapDumpPath=/var/log/tomcat/heapdump.hprof \
           -Xlog:gc*:file=/var/log/tomcat/gc.log:time,uptime,level,tags"
```

#### 4.5.2 Spring Boot 내장 Tomcat -- 플랫폼개발팀

```yaml
# application.yml (4 Core / 8GB 호스트 / 인스턴스당 2,560m, Spring Boot 3.x)
server:
  tomcat:
    threads:
      max: 200
      min-spare: 10
    max-connections: 8192
    accept-count: 100
    connection-timeout: 20s
    keep-alive-timeout: 15s
    max-keep-alive-requests: 100
```

```bash
# JVM 옵션 (8GB 호스트 / 인스턴스당)
JAVA_OPTS="-Xms2560m -Xmx2560m \
           -XX:MetaspaceSize=256m -XX:MaxMetaspaceSize=512m \
           -XX:+UseG1GC \
           -XX:+HeapDumpOnOutOfMemoryError \
           -Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags"
```

> **프로퍼티 검증**:
> - `server.tomcat.threads.max` / `min-spare`: Spring Boot 2.x/3.x 표준. int 타입.
> - `server.tomcat.connection-timeout`: **Duration 타입**. `20s` 표기.
> - `server.tomcat.keep-alive-timeout`: **Duration 타입**. Spring Boot 3.1+ 지원. `15s` 표기.
> - `server.tomcat.max-keep-alive-requests`: int 타입. Spring Boot 3.x 지원.
> - Spring Boot의 min-spare 기본값은 10 (독립 Tomcat의 25보다 낮음). 정상 동작.

#### 4.5.3 IBM WebSphere Liberty 23.x -- 현금정보계팀

```xml
<!-- server.xml (4 Core / 8GB 호스트 / 인스턴스당 2,560m) -->
<httpEndpoint id="defaultHttpEndpoint"
              host="*"
              httpPort="9080"
              httpsPort="9443">
  <httpOptions keepAliveTimeout="15s" />
</httpEndpoint>

<executor id="defaultExecutor"
          coreThreads="8"
          maxThreads="200" />

<connectionManager id="defaultConnectionManager"
                   maxPoolSize="15"
                   minPoolSize="15"
                   connectionTimeout="30s"
                   maxIdleTime="1800s"
                   reapTime="300s"
                   purgePolicy="FailingConnectionOnly" />
```

```bash
# JVM 옵션 (jvm.options, 8GB 호스트 / 인스턴스당)
-Xms2560m
-Xmx2560m
-XX:MetaspaceSize=256m
-XX:MaxMetaspaceSize=512m
-XX:+UseG1GC
-XX:+HeapDumpOnOutOfMemoryError
-Xlog:gc*:file=/var/log/wlp/gc.log:time,uptime,level,tags
```

> Liberty의 executor는 기본적으로 자동 튜닝(maxThreads=-1)을 사용하나,
> 컨테이너 환경에서 CPU 자원 인식 오류 방지를 위해 명시적 설정 권장.
> coreThreads = CPU 코어 * 2, maxThreads = CPU 코어 * 50 (Tomcat과 동일 기준).
> 현금정보계팀은 7개 컨테이너를 운영하므로, 컨테이너당 maxPoolSize=15로 설정하여
> 총 연결 7 x 15 = 105 (공유 DB 환경 70% Ceiling 내 관리 필요).

---

## 5. 공유 DB 환경 커넥션 풀 분할 원칙

> 실제 운영 환경에서는 하나의 DB 서버를 여러 팀/애플리케이션이 공유한다.
> 전체 풀의 합이 DB 수용 한계를 초과하면 특정 앱의 트래픽 스파이크가
> 타 서비스의 장애로 전파된다. 이를 방지하기 위한 자원 격리(Partitioning) 가이드라인이다.

### 5.1 분할 원칙: 70% Ceiling Rule

```
DB max_connections = 1,000 (DB 서버 설정)
      |
      +-- 30% 예약 (300): 관리자 세션, 모니터링, pg_terminate_backend, 긴급 접속
      |
      +-- 70% 가용 (700): 애플리케이션 커넥션 풀 전체 합산 상한
             |
             +-- 팀별 쿼터 할당 (서비스 중요도 + 트래픽 가중치 기반)
```

> **핵심 원칙**: 모든 애플리케이션의 maxPoolSize 합산 <= DB max_connections * 0.7
> 이 한계를 넘으면 어떤 앱이든 트래픽 폭증 시 다른 앱의 커넥션을 고갈시킬 수 있다.

### 5.2 트래픽 가중치 기반 쿼터(Quota) 할당 가이드

| 분류 | 서비스 특성 | 가중치 | DB 가용량(700) 중 할당 비율 | 산출 예시 |
| :--- | :--- | :---: | :---: | :--- |
| **Tier 1 (Critical)** | 실시간 결제/인증, RTO 10초 이하 | 40% | 280 connections | 플랫폼개발팀 (NP+NC) |
| **Tier 2 (Standard)** | 일반 비즈니스 서비스 | 30% | 210 connections | 주차서비스팀, 현금정보계팀 |
| **Tier 3 (Batch/Analytics)** | 배치, 리포팅, 대시보드 | 20% | 140 connections | 분석/배치 애플리케이션 |
| **Reserve** | 예비/신규 서비스 | 10% | 70 connections | 향후 확장분 |

### 5.3 팀별 DB 커넥션 풀 할당 예시

> DB max_connections = 1,000, 가용 한계 = 700 기준

| 팀 | 서비스 | Tier | 할당 쿼터 | 인스턴스 수 | per-instance maxPoolSize | 총 연결 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| 플랫폼개발 | Nice Park | 1 | 140 | 2 | 20 | 40 |
| 플랫폼개발 | Nice Charger (web) | 1 | 100 | 2 | 20 | 40 |
| 플랫폼개발 | Nice Charger (admin) | 2 | 40 | 1 | 20 | 20 |
| 주차서비스 | Park Service | 2 | 80 | 2 | 20 | 40 |
| 현금정보계 | NIBS 외 6개 컨테이너 | 2 | 100 | 7 | 10~15 | 70~105 |
| -- | **합산** | -- | -- | -- | -- | **210~245** |
| -- | **잔여 가용량** | -- | -- | -- | -- | **455~490** |

> 위 예시에서 전체 애플리케이션 합산(245)은 가용 한계(700)의 35% 수준으로 충분한 여유를 확보.
> 향후 신규 서비스나 배치 애플리케이션 추가 시에도 70% Ceiling 내에서 수용 가능하다.

### 5.4 풀 분할 운영 지침

| 지침 | 내용 |
| :--- | :--- |
| **쿼터 초과 금지** | 각 팀/앱은 할당된 쿼터 내에서만 maxPoolSize를 설정. 초과 시 DBA 승인 필수 |
| **모니터링 필수** | DB 활성 세션 수를 실시간 모니터링. `pg_stat_activity` 기준 70% 도달 시 경고 |
| **연결 누수 탐지** | `leakDetectionThreshold=60000` 활성화. 누수 의심 시 즉시 알림 |
| **신규 서비스 등록** | DB 커넥션 풀 할당은 인프라 변경 관리 프로세스에서 필수 승인 항목으로 지정 |
| **정기 감사** | 분기별 각 팀의 maxPoolSize 설정값과 실제 활성 연결 수를 크로스체크 |

---

## 6. 공통 설정

### 6.1 Timeout 캐스케이드 (Web Server -> WAS -> DB)

#### Web Server -> WAS: 프록시 커넥션 유지 시간

```
Apache ProxyPass ttl (60s)           -- 상위 계층이 먼저 연결을 닫음
     |
     |  ttl < keepAliveTimeout 보장   -- 레이스 컨디션 방지 핵심 조건
     v
WAS keepAliveTimeout (75s)           -- 하위 계층은 더 오래 대기
```

> **핵심 원칙**: Apache 리버스 프록시 하단의 WAS 환경에서는, 상위 계층이 하위 계층보다 **먼저** 연결을 닫아야 한다.
>
> `ProxyPass ttl < WAS keepAliveTimeout` 관계가 반드시 성립해야 한다.
> 이 조건이 위배되면 Apache가 이미 WAS가 닫은 연결을 재사용하려다 간헐적 502/503 에러가 발생한다.
>
> ```apache
> # httpd.conf - ProxyPass 설정 예시
> ProxyPass / http://was:8080/ ttl=60 keepalive=On
> ProxyPassReverse / http://was:8080/
> ```

#### WAS -> DB: 커넥션 풀 수명 관리

```
HikariCP idleTimeout (600,000ms = 10min)
  -- 유휴 커넥션 정리. minIdle < maxPoolSize인 경우에만 동작.
  -- fixed-size pool (minIdle = maxPoolSize)에서는 미동작.
     |
     v
HikariCP maxLifetime (1,740,000ms = 29min)
  -- 풀 내 커넥션의 최대 수명 (생성 시점 기준).
  -- DB wait_timeout보다 반드시 짧게 설정.
     |
     |  maxLifetime < DB wait_timeout 보장
     v
DB wait_timeout (1,800,000ms = 30min)  -- DB 서버 설정
```

> **HikariCP 파라미터 역할 정리**:
>
> | 파라미터 | 역할 | 타임아웃 캐스케이드 관련 여부 |
> | :--- | :--- | :--- |
> | **maxLifetime** | 풀 내 커넥션의 최대 수명. DB wait_timeout보다 짧아야 함. | **핵심** -- 소켓 만료 관계의 기준 |
> | **idleTimeout** | 유휴 커넥션의 최대 대기 시간. fixed-size pool에서는 무의미. | **조건부** |
> | **connectionTimeout** | 어플리케이션 스레드가 풀에서 커넥션을 **획득하기 위해 대기**하는 최대 시간. | **무관** -- 소켓 수명과 무관 |
> | **leakDetectionThreshold** | 커넥션 점유 시간이 이 값을 초과하면 경고 로그 출력. | **운영 도구** |

### 6.2 OS/컨테이너 튜닝

```bash
# /etc/sysctl.d/99-was-tuning.conf
vm.swappiness = 10
fs.file-max = 100000
net.ipv4.tcp_fin_timeout = 15
net.ipv4.tcp_tw_reuse = 1
net.core.somaxconn = 2048

# ulimit (WAS 실행 계정)
ulimit -n 65536          # open files (maxConnections + Pool + Log + Buffer)
ulimit -u 4096           # max processes (= threads)
```

### 6.3 GC 로그 필수 수집

모든 WAS에서 GC 로그 수집을 필수화한다. GC 로그가 없으면 Heap/GC 문제 진단이 불가하다.

```bash
# Java 9+ (Unified Logging)
-Xlog:gc*:file=/var/log/app/gc.log:time,uptime,level,tags:filecount=10,filesize=50M
```

---

## 7. 검증 체크리스트

| 검증 항목 | 조건 | 위반 시 영향 |
| :--- | :--- | :--- |
| Xms = Xmx | 프로덕션에서 반드시 동일 | Heap 리사이즈 시 GC Pause 발생 |
| Heap < Container RAM * 0.7 | OOM 방지 | Metaspace, Thread Stack, Native Memory 부족 |
| 인스턴스당 Heap = 호스트 RAM * 0.625 / N | 다중 인스턴스 분할 원칙 | 단일 인스턴스가 호스트 RAM 과점유 |
| maxPoolSize <= 30 (기본) | 인스턴스당 기본 표준 준수 | DB 리소스 고갈, Lock 경합 |
| Sum(maxPoolSize) <= DB max_conn * 0.7 | 공유 DB 환경 70% Ceiling | 타 서비스 커넥션 고갈, 전파 장애 |
| maxLifetime < DB wait_timeout | 커넥션 무효화 방지 | DB가 먼저 연결을 끊어 예외 발생 |
| ProxyPass ttl < WAS keepAliveTimeout | 프록시 레이스 컨디션 방지 | 간헐적 502/503 에러 발생 |
| minIdle = maxPoolSize | Fixed-size pool 유지 | 풀 축소/확장 오버헤드 |
| GC 로그 활성화 | 필수 | 장애 발생 시 원인 분석 불가 |
| Metaspace Max >= Min | 역전 방지 | 현금정보계팀 이슈 재발 (16m < 256m) |
| maxThreads > 0 | CL플랫폼팀 -1(무제한) 금지 | 백프레셔 부재, 리소스 고갈 |
| leakDetectionThreshold 활성화 | 권장 (60,000ms) | 커넥션 누수 무감지 |

---

## 8. 기존 4개 팀 설정 vs 표준값 비교

### 플랫폼개발팀 (Nice Park / Nice Charger)

| 항목 | 현재 NP | 현재 NC | 표준값 (8GB 호스트/인스턴스당) | 판정 |
| :--- | :--- | :--- | :--- | :--- |
| Java | 17 | 15, 25 | **17 LTS (최소)** | NP: OK / NC: 업그레이드 필요 |
| GC | G1 GC | G1 GC | G1 GC | OK |
| Heap | 70% 비율 | 2,048m 고정 | **2,560m (고정)** | NP: 비율->고정 전환 / NC: 증설 필요 |
| maxThreads | 기본값(200) | 기본값(200) | 200 | OK |
| maxPoolSize | 5 | 100/20 | **20~30** | NP: 과소 / **NC: 과대(웹 100 -> 20~30)** |
| maxLifetime | 1,800,000ms | 2,000,000ms | 1,740,000ms | NP: 보정 / **NC: PgPool timeout 초과** |
| minIdle | 2 | 5 | = maxPoolSize | **NP/NC 모두 fixed-size 미충족** |

### CL플랫폼팀 (CLS 전용 WAS)

| 항목 | 현재 | 표준값 (4GB) | 판정 |
| :--- | :--- | :--- | :--- |
| Java | 15.0.2 | **17 LTS** | 업그레이드 필요 |
| GC | Parallel GC | **G1 GC** | **전환 필수 (Old 90% CRITICAL)** |
| Heap | 2,048m 고정 | **2,048m 고정** | OK (4GB RAM 기준) |
| maxThreads | -1 (무제한) | **200** | **즉시 변경 필요** |
| maxPoolSize | 50 | **N/A** | DB 미사용이므로 불필요 |

### 주차서비스팀 (Tomcat 9.0.70)

| 항목 | 현재 | 표준값 (8GB 호스트/인스턴스당) | 판정 |
| :--- | :--- | :--- | :--- |
| Java | 15.0.2 | **17 LTS** | 업그레이드 필요 |
| GC | G1 GC | G1 GC | OK |
| Heap | 2,048m~4,096m 가변 | **2,560m 고정 (Xms=Xmx)** | 고정 전환 필요 |
| maxThreads | 500 | **200** | 과대 설정 (4 Core 기준) |
| maxPoolSize | 100 | **20~30** | **과대 (DB 공유 환경 고려 시 축소 필수)** |

### 현금정보계팀 (WebSphere Liberty 23.x)

| 항목 | 현재 | 표준값 (8GB 호스트/컨테이너당) | 판정 |
| :--- | :--- | :--- | :--- |
| Java | 15.0.2 | **17 LTS** | 업그레이드 필요 |
| GC | Parallel GC | **G1 GC** | **전환 필요** |
| Heap | 고정/동적 이원 | **2,560m 고정 (Xms=Xmx)** | 통일 필요 |
| Metaspace Max | **16m** (입력 오류 의심) | **512m** | **즉시 정정 필요** |
| executor maxThreads | -1 (자동) | **200 (명시적)** | 명시적 설정 권장 |
| maxPoolSize | 50 | **15 (컨테이너당)** | **7개 컨테이너 x 15 = 105, 공유 DB 환경에서 과대** |
| purgePolicy | EntirePool | **FailingConnectionOnly** | 변경 권장 |
