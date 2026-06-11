# [요청] 운영 DB2 Debezium UDF 기반 CDC 설정 절차

아래 절차대로 운영 IBM DB2 Server에 Debezium UDF 기반 CDC 설정이 가능합니다.

## 1. 배경 / 목적

test 서버에서 Db2 → PostgreSQL CDC는 Debezium UDF 방식으로 검증 완료되었습니다.  
운영 DB2에도 동일 방식으로 ASN Capture 기반 CDC를 적용하는 것이 목적입니다.  
Debezium UDF 방식은 서버 OS 명령 중심의 `asnclp` 방식보다 SQL 세션에서 `start`, `ADDTABLE`, `reinit` 제어가 가능해 운영 제어가 단순합니다.

## 2. 사전 확인 사항

아래 내용은 운영 적용 전 핵심 요약입니다.

- 방식 선택  
  Debezium UDF 방식을 사용합니다. 클래식 `asnclp` 방식도 CDC 구성은 가능하지만, 운영 시 `asncap`, `asnclp`, `asnccmd` 같은 OS 명령을 반복 실행해야 하고 Debezium이 기대하는 CD 테이블 메타데이터를 수동으로 맞춰야 합니다. UDF 방식은 SQL 세션에서 `start`, `status`, `ADDTABLE`, `REMOVETABLE`, `reinit`을 처리하므로 DBA 작업 흐름이 단순합니다.
- UPDATE 처리  
  UPDATE 처리는 Debezium 호환 구조가 중요합니다. Debezium DB2 Source Connector는 UPDATE를 단일 `U` 로그가 아니라 `D/I` 쌍으로 해석하는 구조를 기대합니다. UDF 방식은 Debezium 기준의 CD 테이블명과 PRUNCNTL 메타데이터를 자동으로 맞춥니다.
- 검증된 순서  
  test 서버 구축은 `asncdc.c` 컴파일, `$HOME/sqllib/function` 배치, `asncdc_UDF.sql` 실행, `asncdctables.sql`/`asncdcaddremove.sql` 실행, ASN 관련 bind, `ADDTABLE`, `reinit` 순서로 검증되었습니다. 운영도 같은 순서로 진행하면 됩니다.
- 필수 보완 테이블  
  Db2 v11.5.8에서는 `IBMQREP_PART_HIST` 테이블이 없으면 `reinit` 시 `ASN0645E`가 발생하고 `asncap`이 종료될 수 있습니다. 따라서 `asncdctables.sql` 실행 후 본문에 포함한 `IBMQREP_PART_HIST` 생성 SQL 또는 첨부 `asncdctables_2.sql`을 반드시 추가 실행해야 합니다.
- DB명 확인  
  UDF 실행 시 DB alias와 실제 DB명이 다르면 `capture_server`가 잘못 잡혀 연결 실패가 발생할 수 있습니다. 운영 SCHEMA의 실제 catalog alias와 `asncdc.c` 내부 DB명 처리 결과가 일치하는지 확인해야 합니다.
- REINIT 기준  
  테이블 추가/삭제 후에는 `asncap`이 실행 중인 상태에서 `VALUES ASNCDC.ASNCDCSERVICES('reinit','asncdc')`를 실행해야 등록 상태가 Active로 반영됩니다. 등록 후 `ASNCDC.IBMSNAP_REGISTER.STATE = 'A'`인지 확인합니다.
- 운영 준비  
  운영 적용 전 IIDR/SQL Replication 라이선스, Capture 파라미터(`COMMIT_INTERVAL`, `RETENTION_LIMIT` 등), `IBMSNAP_CAPMON`/`IBMSNAP_CAPTRACE` 기반 모니터링, ASNCDC 스키마 백업 기준을 확인해야 합니다.

## 3. 전체 작업 흐름 요약

아래 순서로 진행합니다.

1. `asncdc.c` UDF 컴파일
2. Db2 시작 및 DB 접속 확인
3. Db2 ASN 관련 bind 수행
4. 운영 반영 전 DB backup 수행
5. UDF 라이브러리 배포
6. Debezium UDF 및 ASNCDC control table 생성
7. Capture agent 실행
8. 테이블 CDC 등록: `ADDTABLE`
9. Capture agent 재초기화: `reinit`

## 4. 실제 Db2 설정 절차

아래 명령은 Db2 인스턴스 접근 가능한 계정으로 실행합니다.

### Step 1. 환경 변수 로드

수행 이유: Db2 명령, `bldrtn`, `asncap`이 인스턴스 환경을 참조합니다.

```bash
# Test Server에서는 nicen*** 계정으로 진행
su - db2inst1 
. $HOME/sqllib/db2profile
export DB2INSTANCE=db2inst1
```

### Step 2. 작업 파일 배치

수행 이유: Debezium UDF 컴파일 및 SQL 등록 스크립트가 필요합니다.

첨부파일을 아래 경로에 배치합니다.

```bash
mkdir -p $HOME/asncdctools/src
cd $HOME/asncdctools/src
```

배치 대상:

```text
asncdc.c
asncdc_UDF.sql
asncdcaddremove.sql
asncdctables.sql
asncdctables_2.sql
```

### Step 3. UDF 컴파일

수행 이유: IBM Db2 공식 절차상 C/C++ routine/UDF는 `bldrtn`으로 공유 라이브러리로 빌드할 수 있습니다.

```bash
cd $HOME/asncdctools/src
ls -al | grep asncdc.c # 출력 결과 asncdc.c 파일이 있어야 함.
$HOME/sqllib/samples/c/bldrtn asncdc # 만약, 해당 디렉토리에 bldrtn이 없을 경우 which bldrtn 으로 해당 위치 찾은 후 실행.
```

컴파일 결과 파일 확인:

```bash
ls -l $HOME/asncdctools/src/asncdc # 출력 결과 asncdc.c 파일과 asncdc 파일 2개가 있어야 함.
```

### Step 4. Db2 시작 및 DB 접속 확인

수행 이유: 이후 SQL 스크립트 실행, bind, control table 생성이 DB 연결을 필요로 합니다.

```bash
db2instance -list #db2 인스턴스 떠있는지 확인
db2 connect to {DB_SCHEMA_NAME} # Test DB2 Server에서는 devn*** Schema 사용
```

- DB명이 운영 alias와 다르면 실제 운영 alias로 변경해 실행해 주세요.
- **[중요]** DB Alias값이 Real Name과 다른경우, asncdc.c 컴파일러 내용을 필수로 수정해야 합니다.

### Step 5. bind 작업

수행 이유: test 서버 구축 시 ASN 관련 bind를 수행했습니다. 운영에서도 동일하게 반영합니다.

```bash
cd $HOME/sqllib/bnd

db2 connect to {DB_SCHEMA_NAME}
db2 bind db2schema.bnd blocking all grant public sqlerror continue
```

### Step 6. DB backup

수행 이유: [필요시] 운영 DB에 CDC control table, UDF, DATA CAPTURE 설정이 추가되므로 변경 전 복구 지점을 확보하기 위한 운영 안전 절차입니다.

```bash
db2 backup db {DB_SCHEMA_NAME} online to /backup/{DB_SCHEMA_NAME} include logs
```

백업 경로는 운영 표준 경로로 변경해 주세요.

### Step 7. UDF 라이브러리 배포

수행 이유: Db2 external UDF는 서버의 `sqllib/function` 경로에서 로드됩니다.

```bash
cp $HOME/asncdctools/src/asncdc $HOME/sqllib/function/
chmod 755 $HOME/sqllib/function/asncdc
ls -l $HOME/sqllib/function/asncdc
```

### Step 8. UDF 등록 및 control table 생성

수행 이유: Debezium 공식 절차는 `asncdc_UDF.sql`, `asncdctables.sql`, `asncdcaddremove.sql`을 실행해 UDF와 ASNCDC control table/procedure를 생성합니다.

```bash
db2 connect to {DB_SCHEMA_NAME}

db2 -tvmf $HOME/asncdctools/src/asncdc_UDF.sql
db2 -tvmf $HOME/asncdctools/src/asncdctables.sql
db2 -tvmf $HOME/asncdctools/src/asncdcaddremove.sql
```

### Step 9. IBMQREP_PART_HIST 생성

수행 이유: test 서버 Db2 v11.5.8 환경에서 `IBMQREP_PART_HIST` 누락 시 `ASN0645E`로 `reinit` 실패가 발생했습니다.

아래 SQL을 반드시 실행 **(또는 첨부된 `asncdctables_2.sql`로 실행합니다.)** 합니다.

`[방법 1] sql 직접 실행`
```sql
CREATE TABLE ASNCDC.IBMQREP_PART_HIST
(
    LSN                 VARCHAR(16) FOR BIT DATA NOT NULL,
    HISTORY_TIME        TIMESTAMP NOT NULL,
    TABSCHEMA           VARCHAR(128) NOT NULL,
    TABNAME             VARCHAR(128) NOT NULL,
    DATAPARTITIONID     INTEGER NOT NULL,
    TBSPACEID           INTEGER NOT NULL,
    PARTITIONOBJECTID   INTEGER NOT NULL,
    PRIMARY KEY (LSN, TABSCHEMA, TABNAME, DATAPARTITIONID, TBSPACEID, PARTITIONOBJECTID)
) ORGANIZE BY ROW;

CREATE UNIQUE INDEX ASNCDC.IBMQREP_PART_HISTX
ON ASNCDC.IBMQREP_PART_HIST (TABSCHEMA ASC, TABNAME ASC, LSN ASC);
```

`[방법 2] asncdctables_2.sql 실행`

```bash
db2 -tvmf $HOME/asncdctools/src/asncdctables_2.sql
```

## 5. 캡처 에이전트 실행 및 확인 방법

### 실행

수행 이유: Debezium은 DB2 로그를 직접 읽지 않고, `asncap`이 생성한 CD 테이블을 SQL polling으로 읽습니다.

```bash
db2 "VALUES ASNCDC.ASNCDCSERVICES('start','asncdc');"
```

- 반환값이 실제 실행 명령이 출력되는데, `ps -ef | grep asncap` 명령을 통해서 실제 실행 전, ASNCDCSERVICES 함수로 실행되었는지 확인합니다.
- 실행되지 않았다면, 반환값에 출력된 명령을 OS에서 실행합니다. (Background 실행을 위해 nohup 사용, startmode=warmsi 는 default이기 때문에 생략 가능. commit_interval, prune_interval은 임의 조정 가능.)

예시:

```bash
nohup asncap capture_schema=asncdc capture_server={DB_SCHEMA_NAME} \
  startmode=warmsi autoprune=y \
  commit_interval=10 prune_interval=300 \
  > /tmp/asncap.log 2>&1 &
```

### 상태 확인

```bash
db2 "VALUES ASNCDC.ASNCDCSERVICES('status','asncdc');"
ps -ef | grep asncap
tail -100 /tmp/asncap.log
```

정상 기준:

```text
asncap 프로세스 존재
capture_schema=asncdc
capture_server={DB_SCHEMA_NAME}
```



## 6. 테이블 CDC 활성화 방법 (여기서 부터 진행 보류, 추후 테이블 선정해서 IT기획실 자체적으로 진행 예정)

### Step 1. DATA CAPTURE CHANGES 활성화

수행 이유: Db2 source table이 변경 데이터를 로그에 남기도록 설정해야 합니다.

```sql
ALTER TABLE {DB_SCHEMA_NAME}.테이블명 DATA CAPTURE CHANGES;
```

확인:

```sql
SELECT TABSCHEMA, TABNAME, DATACAPTURE
FROM SYSCAT.TABLES
WHERE TABSCHEMA = '{DB_SCHEMA_NAME}'
  AND TABNAME = '테이블명';
```

`DATACAPTURE = 'Y'`이면 정상입니다.

### Step 2. ADDTABLE 실행

수행 이유: Debezium 공식 절차상 `ASNCDC.ADDTABLE`은 테이블을 capture mode로 등록하고 CD 테이블을 생성합니다.

```sql
CALL ASNCDC.ADDTABLE('{DB_SCHEMA_NAME}', '테이블명');
```

예시:

```sql
CALL ASNCDC.ADDTABLE('{DB_SCHEMA_NAME}', 'PTNRPARKINFO');
CALL ASNCDC.ADDTABLE('{DB_SCHEMA_NAME}', 'PTNRIOCARPTCL');
CALL ASNCDC.ADDTABLE('{DB_SCHEMA_NAME}', 'PTNRCHRGPTCL');
```

### Step 3. reinit 실행

수행 이유: IBM Capture 공식 절차상 신규 replication source 추가 후 `reinit`을 실행해야 Capture가 register table을 다시 읽습니다.

```sql
VALUES ASNCDC.ASNCDCSERVICES('reinit','asncdc');
```

### Step 4. 등록 상태 확인

```sql
SELECT SOURCE_OWNER, SOURCE_TABLE, STATE
FROM ASNCDC.IBMSNAP_REGISTER
WITH UR;
```

정상 기준:

```text
STATE = 'A'
```

CD 테이블 확인:

```sql
SELECT TABSCHEMA, TABNAME
FROM SYSCAT.TABLES
WHERE TABSCHEMA = 'ASNCDC'
  AND TABNAME LIKE 'CDC_{DB_SCHEMA_NAME}_%';
```

## 7. 성능 관련 고려사항

- test 서버에서는 200건 단위 INSERT/UPDATE/DELETE가 약 2초 수준으로 검증되었습니다.
- [필요시] 운영 대량 처리 시 `commit_interval`, `prune_interval`, `retention_limit`, Kafka Connect batch/task 설정 조정이 필요할 수 있습니다.
- Debezium은 CD 테이블을 읽으므로 CD/UOW 테이블 적재량과 pruning 정책을 모니터링해야 합니다.
- [필요시] 운영 초기에는 `IBMSNAP_CAPMON`, `IBMSNAP_CAPTRACE`, `/tmp/asncap.log`를 기준으로 지연과 오류를 확인하는 방식이 적절합니다.

## 8. 첨부파일 설명

- `asncdc.c`  
  Debezium UDF용 C 소스입니다. `bldrtn asncdc`로 컴파일합니다.

- `asncdc_UDF.sql`  
  `ASNCDC.ASNCDCSERVICES` 외부 UDF를 등록합니다. `start`, `stop`, `status`, `reinit` 제어에 사용합니다.

- `asncdcaddremove.sql`  
  `ASNCDC.ADDTABLE`, `ASNCDC.REMOVETABLE` 프로시저를 생성합니다.

- `asncdctables.sql`  
  Debezium UDF 방식에서 사용하는 ASNCDC control table을 생성합니다.

- `asncdctables_2.sql`  
  `IBMQREP_PART_HIST` 생성 SQL입니다. test 서버에서 누락 시 `reinit` 실패가 확인되어 운영 적용 시 함께 실행해야 합니다.