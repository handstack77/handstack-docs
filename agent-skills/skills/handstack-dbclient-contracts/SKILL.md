---
name: handstack-dbclient-contracts
description: HandStack dbclient SQL 계약(.dbc, 문서 예제는 .xml)을 설계·수정·진단한다. statement id·seq, SQL 파라미터 type/length/기본값, Flag 기반 C/U/D SQL 분기, 다중 결과 집합, 동적 SQL(if 조건, filters, pretreatment), Exception 결과, SQL 트랜잭션·동시성 요청이면 계약 파일을 열기 전에 반드시 사용한다. 거래 계약(.txn)도 함께 만들거나 고치면 handstack-transaction-contracts를 함께 사용한다.
---

# SQL(.dbc) 계약 개발

`.txn` 서비스의 `CommandType D`는 `.dbc`의 `statement id`로 이어진다. 이 이름이 한 글자라도 다르면 "계약을 찾을 수 없음" 오류가 난다. 화면·거래까지 함께 바꾸는 작업은 `handstack-transaction-contracts`의 연결표에서 시작한다.

## 시작 전에

1. 프로젝트의 `AGENTS.md`/`DESIGN.md`/모듈 README, 그리고 같은 프로젝트 폴더의 비슷한 `.dbc`(또는 `.xml`)와 그것을 부르는 `.txn`을 읽는다. 기존 파일을 다른 확장자로 바꾸지 않는다.
2. DB 종류와 데이터 원본(`<datasource>` ID)은 파일 이름이 아니라 서버 설정(`module.json`의 `DataSource`)이 결정한다. 설정 값(연결 문자열·키)을 읽거나 출력에 복사하지 않는다. SQL 문법(T-SQL/Oracle/MySQL/PostgreSQL/SQLite)은 이웃 계약과 같은 방언을 쓴다.
3. 연결 확인: `../handstack-source-trace/scripts/hs_inspect.py --screen <ID>`로 현재 상태를 보고 시작한다.

## 식별자

dbclient의 키는 `ApplicationID|ProjectID|TransactionID|{id}{seq 두 자리}`다 — `id="GD01" seq="0"` → `GD0100`. 화면과 `.txn`은 `GD01`만 쓴다. 계약 파일 위치는 `Contracts/dbclient/{App}/{Project}/{TransactionID}.dbc`다. 기존 ID를 요청 없이 개명하지 않는다.

## 작업 흐름

1. **statement 표부터 쓴다**: id·seq / 파라미터 / `<if>` 분기 / 결과 집합 순서.
2. **`.dbc`** — [SQL 계약 규칙](references/dbc-sql.md): header, `<statement id seq>`, CDATA, `<param id type length value>`, `<if test="(Flag == 'U')">`, 다중 statement, `Exception` 결과, 안전한 동적 SQL.
3. **정적 검증**: XML 파싱, `(id,seq)` 중복 없음, SQL의 `@Param`과 `<param>` 선언 대응, `hs_inspect.py` ERROR 0.
4. **실행 검증**: 서버가 읽는 계약 경로와 캐시를 확인한다(원본 → 배포/복사 → 서버 감시/refresh). 승인된 테스트 환경에서 정상·빈 결과·검증 실패·저장 롤백을 확인한다. 실행하지 못한 SQL은 검증했다고 쓰지 않는다.

## 지켜야 할 원칙

- **값은 바인딩, 식별자는 허용 목록**: 입력은 `@Param`으로 바인딩한다. 테이블명·정렬 컬럼을 사용자 문자열로 이어 붙이지 않는다. 사용자 정의 검색 조건은 `<filters>`(허용 컬럼·연산자 선언)로 받는다.
- **원자성**: 롤백은 예외일 때만이라, SQL이 오류를 `Exception` 결과로 돌려주면 같은 요청의 다른 seq 변경은 커밋된다([동시성과 원자성](references/dbc-sql.md#8-동시성과-원자성-소스-기준)). seq를 한 트랜잭션으로 묶는 `TransactionScope`는 `.txn` 속성이다(`handstack-transaction-contracts`). 규칙이 복잡하거나 동시 저장이 있으면 `handstack-rules-and-verification`.
- **결과 집합 순서가 계약**이다. `SELECT` 순서를 바꾸면 화면 `outputs`와 거래 계약도 같이 맞춘다(`handstack-transaction-contracts`).
- **생성/복사 파일 구분**: 서버 배포 폴더의 복사본이 아니라 소스 저장소의 원본을 수정한다. 빌드가 계약을 덮어쓰는 구조면 어떤 쪽이 원본인지 먼저 확인한다.

## 문서 확인

`handstack-docs` MCP: `reference/api/modules/dbclient`(계약·식별자·`<filters>`·공급자별 타입), `tutorial/dbclient-SQL계약/*`, `startup/handsonlab/게시판-프로젝트-시작하기`(CRUD ID 규칙). 없으면 `https://handstack.kr/docs/<id>`. 로컬 소스와 문서가 다르면 서버 모듈 소스(`QueryDataClient`, `DatabaseMapper`)를 확인한다.
