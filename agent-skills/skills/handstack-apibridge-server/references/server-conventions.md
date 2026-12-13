# apibridge 서버 규약 상세

apibridge가 서버를 판정하고 호출할 때 읽는 값과 형식이다. 기존 서버를 apibridge에 붙일 때 체크리스트로 쓴다.

## 엔드포인트

| 경로 | 인증 | 응답 | apibridge가 쓰는 곳 |
| --- | --- | --- | --- |
| `GET /health/live` | 없음 | 항상 200 | (운영 도구용) |
| `GET /health/ready` | 없음 | 준비 200, 그 외 503. `{"status","durationMs","checks":[{"name","status","description","durationMs"}]}` | 시작 완료 판정, 주기 감시, `checks[0].description`을 단계로 사용 |
| `GET /admin/status` | `X-Admin-Token` | 아래 상태 JSON | 목록·상태 화면 |
| `POST /admin/drain` | `X-Admin-Token` | `{"status":"draining","message"}` | drain 동작 |
| `POST /admin/resume` | `X-Admin-Token` | `{"status","message"}` | resume 동작 |
| `POST /admin/stop` | `X-Admin-Token` | 202 `{"status":"stopping","message"}` | 정상 종료(이후 apibridge가 프로세스 종료를 기다림) |

토큰 설정(`Admin:Token`)이 비어 있으면 `/admin/*`는 루프백 주소만 허용한다. 토큰 비교는 `CryptographicOperations.FixedTimeEquals`를 쓴다.

## /admin/status 필드 (camelCase)

```json
{
  "service": "sample-api",
  "version": "1.0.0",
  "environment": "Production",
  "status": "running",
  "ready": true,
  "pid": 12345,
  "host": "server01",
  "startedAt": "2026-01-01T00:00:00+00:00",
  "uptimeSeconds": 120,
  "requests": { "total": 10, "failed": 0, "inFlight": 1 },
  "memory": { "workingSetMb": 52.8, "gcHeapMb": 3.1, "gen0": 1, "gen1": 0, "gen2": 0 },
  "threads": 24,
  "runtime": ".NET 10.0.x",
  "os": "..."
}
```

`status` 값은 `starting|running|draining|stopping`이다. apibridge 상태로 `Starting|Running|Draining|Stopping`에 대응하고, 값이 없으면 `/health/ready` 결과로 판단한다.

## 설정과 주입 환경 변수

| 설정 키 | 환경 변수 | 주입 조건 |
| --- | --- | --- |
| (Kestrel URL) | `ASPNETCORE_URLS=http://{BindAddress}:{Port}` | `Process` 모드 |
| `Admin:Token` | `Admin__Token` | 서버 정의 `AdminToken`이 있을 때 |
| `ApiBridge:ServerID` | `ApiBridge__ServerID` | `Process` 모드 |
| `ApiBridge:LogFile` | `ApiBridge__LogFile` | `Process` 모드, `{ServerLogBasePath}/{ServerID}/app.log` |
| 정의 `Environment` | 이름 그대로 | 정의에 있을 때 |

apibridge는 상속 환경에서 `ASPNETCORE_URLS`, `DOTNET_STARTUP_HOOKS`, `MSBuild*` 관련 변수를 지우고 위 값을 넣는다. 서버는 포트·토큰·로그 경로를 코드나 `appsettings.json`에 고정하지 않는다.

## 요청·응답 형식

- 요청 헤더 `X-HandStack-GlobalID`: 거래는 transact GlobalID, 직접 중개는 `RELAY_{guid}`. 응답 헤더로 되돌리고 로그에 남긴다.
- 직접 중개가 붙이는 헤더: `X-Forwarded-For`. 지우는 헤더: `Host`, `Cookie`, `AuthorizationKey`, `X-Admin-Token`, `X-Api-Key`, `X-Forwarded-*`, `Forwarded`, `X-Real-IP`, hop-by-hop.
- 성공 응답: 목록은 배열, 단건은 객체. 거래 매핑은 배열을 여러 행, 객체를 한 행, 원시값을 `Value` 열로 바꾸고 중첩 객체·배열은 JSON 문자열로 넣는다. 목록을 `{ "items": [...] }`처럼 감싸면 `.abr`에 `<output path="items">`를 적는다.
- 오류 응답: `{"error": "..."}`. apibridge는 `error`, `message`, `title`, `detail` 순서로 읽어 `"{상태코드} {사유}: {메시지}"`를 거래 오류로 돌려준다.
- 숫자 열은 정수/실수를 섞지 않으면 `number`/`numeric`, 불리언은 `bool`, 그 밖은 `string` 메타로 바뀐다. 화면 그리드 열 형식과 맞춘다(불리언은 `checkbox`).

## 서버 정의 파일

```json
{
    "ServerID": "sample-api",
    "Name": "샘플 API",
    "Use": true,
    "ManagementMode": "Process",
    "LaunchType": "Source",
    "WorkingDirectory": "sample-api",
    "SourceFile": "api.cs",
    "BindAddress": "127.0.0.1",
    "Port": 5190,
    "Environment": { "ASPNETCORE_ENVIRONMENT": "Production" },
    "AdminToken": "change-this-admin-token",
    "AutoStart": false,
    "RestartPolicy": "OnFailure",
    "MaxRestartCount": 5,
    "StartTimeoutSeconds": 120,
    "StopTimeoutSeconds": 30,
    "RelayPathPrefixes": [ "/api/" ]
}
```

- 상대 `WorkingDirectory`는 모듈 `ServerBasePath` 기준이다.
- `Executable`은 `ExecutablePath`(게시본 실행 파일 또는 `.dll`)를 실행한다. 게시는 `dotnet publish api.cs -c Release -o <폴더>`로 만든다.
- `External`은 `BaseUrl`(경로 없는 `http(s)` 주소)만 두고 시작하지 않는다. stop은 `/admin/stop`만 보낸다.

## .abr 예시

```xml
<mapper xmlns="contract.xsd">
    <header>
        <application>HDS</application>
        <project>ABC</project>
        <transaction>ABC010</transaction>
        <server>sample-api</server>
        <use>Y</use>
        <desc>샘플 API 중개</desc>
    </header>
    <commands>
        <request id="LA01" seq="0" desc="목록">
            <method>GET</method>
            <path>/api/items</path>
            <querystrings><value id="q">{@Keyword}</value></querystrings>
            <output type="Grid" path="" />
            <param id="@Keyword" type="String" length="100" value="NULL" />
        </request>
        <request id="UA01" seq="0" desc="수정">
            <method>PUT</method>
            <path>/api/items/{@ItemID}</path>
            <body type="json">{ "name": {#Name}, "price": {@Price} }</body>
            <output type="Form" path="" />
            <param id="@ItemID" type="Int32" value="NULL" required="true" />
            <param id="@Name" type="String" length="100" value="NULL" />
            <param id="@Price" type="Decimal" value="0" />
        </request>
    </commands>
</mapper>
```

`{@Price}`처럼 JSON에 숫자를 그대로 넣을 때는 값이 숫자인지 서버에서 검증한다. 문자열은 항상 `{#Name}`을 쓴다. 모든 `<param>`을 그대로 객체로 보내려면 `<body type="params" />`를 쓴다.
