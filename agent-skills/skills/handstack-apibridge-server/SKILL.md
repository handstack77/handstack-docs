---
name: handstack-apibridge-server
description: HandStack apibridge 모듈이 관제·중개하는 .NET 파일 기반 앱(api.cs 한 파일) API 서버를 새로 만들거나 기존 서버를 apibridge 규약에 맞춘다. 서버 정의 파일(servers/{ServerID}.json), health·admin 엔드포인트, X-Admin-Token, ApiBridge 로그 파일, .abr 중개 계약과 CommandType A 거래, 직접 중개(relay) 경로를 함께 다루며, apibridge에서 서버가 시작되지 않거나 Unreachable·503·403이 나는 문제도 이 스킬로 진단한다.
---

# apibridge 파일 기반 앱 API 서버

apibridge는 `api.cs` 한 파일로 만든 ASP.NET Core 서버를 ack 안에서 시작·중지·감시하고, transact 거래(`CommandType A`)와 직접 중개(`/apibridge/api/relay/{ServerID}/{path}`)로 요청을 전달한다. 서버가 아래 규약을 지켜야 시작 판정, 상태 표시, 정상 종료, 로그 조회가 동작한다. 호출 사슬은 `화면 transaction 키 → .txn ServiceID(A) → .abr <request id> → 서버 /api/... → <output path> 매핑 → 화면 outputs`다.

## 먼저 확인

1. 대상 저장소의 `AGENTS.md`/`CLAUDE.md`를 읽고, apibridge 모듈이 로드되는지(`AppSettings:LoadModules`), 서버 정의 경로(`module.json`의 `ServerDefinitionPath`, `ServerBasePath`)를 확인한다. 값은 읽기만 하고 토큰은 출력하지 않는다.
2. 새 서버는 모듈의 `Templates/todo-api`(또는 [api-template.md](references/api-template.md))에서 시작한다. 규약만 옮겨 붙일 때는 [server-conventions.md](references/server-conventions.md)의 체크리스트를 따른다.
3. 서버 ID, 포트, 관리 방식(`Process`/`External`), 실행 형태(`Source`/`Executable`)를 정한다. 포트는 다른 서버·호스트와 겹치지 않게 고르고, `BindAddress`는 기본 `127.0.0.1`을 유지한다.

## 서버 규약 (반드시 지킬 것)

- `#:sdk Microsoft.NET.Sdk.Web`과 `#:property TargetFramework=net10.0`을 둔다. 설치된 SDK가 더 높아도 운영 런타임(ASP.NET Core 10)에 맞춘다.
- `WebApplicationOptions.ContentRootPath = AppContext.BaseDirectory`로 둔다. apibridge는 빌드 결과 폴더에서 실행하므로 작업 폴더 기준으로 `appsettings.json`을 찾으면 설정이 비어 있다.
- `GET /health/ready`: 준비 완료일 때만 200, 시작 전·drain·종료 중에는 503. 시작 판정은 이 응답만 본다. `checks[0].description`에 단계(`starting|draining|stopping`)를 넣는다.
- `GET /admin/status`(`status`, `ready`, `pid`, `version`, `environment`, `startedAt`, `uptimeSeconds`, `requests{total,failed,inFlight}`, `memory{workingSetMb,gcHeapMb}`, `threads`, `runtime`, `os`)와 `POST /admin/drain|resume|stop`. 관리 경로는 `X-Admin-Token`을 고정 시간 비교로 검사하고, 토큰 설정이 비어 있으면 루프백만 허용한다.
- 설정 키 `Admin:Token`, `ApiBridge:ServerID`, `ApiBridge:LogFile`을 읽는다. apibridge가 환경 변수(`Admin__Token`, `ApiBridge__ServerID`, `ApiBridge__LogFile`, `ASPNETCORE_URLS`)로 주입한다. 포트를 코드에 고정하지 않는다.
- `ApiBridge:LogFile`이 있으면 파일 로그를 직접 남긴다. ack가 재시작돼 프로세스에 재부착하면 콘솔 출력은 다시 받을 수 없다.
- 요청 헤더 `X-HandStack-GlobalID`를 응답 헤더로 되돌리고 요청 로그에 `gid=`로 남긴다.
- 업무 API는 `/api/` 아래에만 둔다(직접 중개 기본 허용 접두사). `/admin`, `/health`는 중개·계약에서 호출할 수 없다.
- 오류는 `{"error": "..."}`와 적절한 상태 코드(400/404/409/500), 목록은 JSON 배열, 단건은 객체로 반환한다. apibridge가 거래 오류 메시지로 `error`를 먼저 읽는다.
- `Shutdown:TimeoutSeconds`는 서버 정의 `StopTimeoutSeconds`(기본 30)보다 짧게 둔다. `/admin/stop`은 `StopApplication()`만 호출하고 202를 돌려준다.
- 응답 JSON은 소스 생성(`JsonSerializerContext`)으로 직렬화한다. C# 주석(`//`, `/* */`)을 새로 넣지 않는다.

## 연결 순서

1. 서버 정의 `servers/{ServerID}.json`: `ServerID`(파일 이름과 같음), `ManagementMode`, `LaunchType`, `WorkingDirectory`, `SourceFile` 또는 `ExecutablePath`, `Port`, `AdminToken`, `AutoStart`, `RestartPolicy`, `RelayPathPrefixes`. `AdminToken`은 예시에 placeholder만 쓰고 실제 값은 운영 정의 파일에만 둔다.
2. 관리 API로 확인: `GET /apibridge/api/server/list` → `POST /apibridge/api/server/start?serverID=...` → `GET .../status` → `GET .../logs?source=app`.
3. `.abr` 계약 `Contracts/apibridge/{App}/{Project}/{TransactionID}.abr`: `<request id seq>`에 `method`, `path`(`/api/...`), `querystrings`, `body type="json|raw|params"`, `<output type path>`, `<param>`. 문자열을 JSON 본문에 넣을 때는 `{#Name}`(JSON 이스케이프), 경로 조각은 `{@Name}`(URL 인코딩)을 쓴다.
4. `.txn` 서비스 `CommandType: "A"`, `ServiceID`=`.abr` `id`, 입력 `Row`/`Rejected` 등 기존 규약을 따른다. 출력 개수·순서·Form/Grid는 `.abr` `<output>`과 화면 `outputs`가 모두 같아야 한다(`handstack-transaction-contracts`).
5. 서버 관제 화면은 거래 대신 관리 REST(`/apibridge/api/server/list|status|logs|start|stop|restart|drain|resume`)를 직접 호출한다(모듈 화면 `ABR010` 참고). 이 API는 모듈 인증(같은 PC, `AllowClientIP`)만 통과시키므로 `AuthorizationKey`를 화면 스크립트에 넣지 않는다. 업무 거래 안에서 관리 동작이 필요할 때만 `<management action="..." server="{@ServerID}">`를 쓰고, 허용 동작은 apibridge `module.json`의 `TransactionManagementActions`로 줄인다.

## 함정

- ack 기본값 `IsModulePurgeContract=true`는 시작할 때 `contracts`를 비우고 모듈 원본 `Contracts`를 다시 복사한다. 운영 중 `contracts/apibridge/servers`에만 만든 정의는 사라지므로 모듈 원본 `Contracts/apibridge/servers`에 두거나 `ServerDefinitionPath`를 contracts 밖으로 지정한다.
- `Source` 실행은 `dotnet build api.cs -c Release` 결과를 실행한다. 첫 시작은 빌드 시간만큼 걸리므로 `StartTimeoutSeconds`를 넉넉히 준다(예: 120). 빌드 오류는 `logs?source=console`에 남는다.
- 서버를 다시 시작하지 않으면 서버 정의 변경(포트·환경 변수)이 반영되지 않는다. 파일 감시는 정의만 다시 읽는다.
- 이미 다른 프로세스가 같은 포트에서 응답하면 시작을 거부한다. 포트 충돌과 남은 프로세스를 먼저 정리한다.
- Linux에서 ack를 systemd로 실행하면 기본 `KillMode=control-group`이 자식 서버까지 종료한다. 서버를 유지하려면 `KillMode=process`를 쓴다.
- 직접 중개는 `Cookie`, `AuthorizationKey`, `X-Admin-Token`, `X-Forwarded-*`를 전달하지 않고 응답 `Set-Cookie`도 버린다. 서버 인증은 별도 헤더(예: `Authorization`)로 설계한다.
- 한글 본문을 보내는 테스트 도구가 UTF-8이 아니면 서버 JSON 바인딩이 400을 돌려준다. `Content-Type: application/json; charset=utf-8`과 UTF-8 파일 본문으로 시험한다.

## 증상별 진단

| 증상 | 확인 순서 |
| --- | --- |
| 시작 실패·시간 초과 | `logs?source=console`(빌드 오류·포트 충돌) → `/health/ready`가 준비 후 200인지 → `ContentRootPath` → `StartTimeoutSeconds` |
| `Unreachable` | 프로세스 생존 → `BaseUrl`/`BindAddress` → 방화벽 → `HealthCheckTimeoutSeconds` |
| 상태 칸이 비어 있음 | `/admin/status` 401(토큰 불일치) 또는 필드 이름(camelCase) 확인 |
| 거래 `503`·"트래픽을 받지 않는 상태" | 서버 `Use`, 상태(Stopped/Draining) → `resume` |
| 중개 403 | 경로가 `RelayPathPrefixes`에 없음, `/admin`·`/health`·`..`·잘못된 `%` 인코딩 |
| 거래 결과가 비어 있음 | `<output path>` 도트 경로와 응답 JSON 구조, 출력 개수·순서 |

## 검증

- `dotnet build api.cs -c Release` 성공, 직접 실행해 `/health/ready` 200, `/admin/status` 필드 확인, `/admin/stop` 후 종료 코드 0.
- apibridge로 start → status(`Running`, `Ready`) → 거래·중개 호출 → drain(중개 503) → resume → stop을 확인한다. `logs?source=app`에 요청 로그와 `gid=`가 남는지 본다.
- 응답·로그·문서 예시에 `AdminToken` 실제 값이 없는지 확인한다.

## 문서 확인

`handstack-docs` MCP: `reference/api/modules/apibridge`(서버 정의·`.abr`·API·설정), `reference/api/modules/transact`(CommandType·RoutingCommandUri), `reference/거래-계약-명세`. 예제는 사이트 `static/sample/apibridge`와 모듈 `Templates/todo-api`를 기준으로 하며, 두 곳이 다르면 모듈 템플릿이 원본이다.
