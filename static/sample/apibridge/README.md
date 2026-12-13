# apibridge 샘플

apibridge 모듈이 관제·중개하는 .NET 파일 기반 앱 API 서버(`todo-api`)와 연결 계약 전체입니다. 같은 파일이 HandStack 저장소의 `2.Modules/apibridge` 아래(`Templates`, `Contracts`, `wwwroot`)에 들어 있어 모듈을 빌드하면 바로 실행할 수 있습니다.

상세 규칙: [apibridge 모듈](/docs/reference/api/modules/apibridge).

| 파일 | 배치 위치(모듈 기준) | 설명 |
| --- | --- | --- |
| `todo-api/api.cs`, `appsettings.json`, `api.run.json` | `Templates/todo-api/` | apibridge 최적화 서버 템플릿 |
| `servers/todo-api.json` | `Contracts/apibridge/servers/` | 서버 정의(Process·Source, 포트 5180) |
| `contracts/apibridge/HDS/TST/TST030.abr` | `Contracts/apibridge/HDS/TST/` | todo-api 중개 계약(LA01 목록, GA01 단건, IA01 등록, UA01 완료, DA01 삭제) |
| `contracts/apibridge/HDS/ABR/ABR010.abr` | `Contracts/apibridge/HDS/ABR/` | 관리 동작을 거래로 실행하는 참고 계약(list·status·logs·start·stop·restart·drain·resume). 관제 화면은 사용하지 않습니다. |
| `contracts/transact/HDS/.../*.json` | `Contracts/transact/HDS/` | `CommandType A` 거래 계약 |
| `view/ABR010.html`, `ABR010.js` | `wwwroot/apibridge/view/ABR/` | 서버 관제 화면(`/apibridge/view/ABR/ABR010.html`). 관리 REST(`/apibridge/api/server/*`)를 직접 호출하므로 ack와 같은 PC나 `AllowClientIP`에 등록한 PC에서 엽니다. |
| `apibridge.http` | 모듈 루트 | 관리 REST·중개·거래 호출 예제 |

## 실행 순서

1. `dotnet build 2.Modules/apibridge/apibridge.csproj -c Debug`로 모듈을 `%HANDSTACK_HOME%/modules/apibridge`에 배치합니다.
2. `ack --port=8421 --modules=wwwroot,transact,dbclient,apibridge`로 호스트를 시작합니다.
3. `POST /apibridge/api/server/start?serverID=todo-api`로 서버를 시작합니다. 처음에는 `api.cs` 빌드 때문에 몇 초 걸립니다.
4. `apibridge.http`의 거래(`HDS/TST/TST030`)·중개(`/apibridge/api/relay/todo-api/api/todos`) 요청을 실행하거나 관제 화면을 엽니다.
5. `POST /apibridge/api/server/stop?serverID=todo-api`로 서버를 중지합니다.

서버 정의의 `AdminToken`은 placeholder입니다. 운영에서는 다른 값으로 바꾸고, ack 기본 설정 `IsModulePurgeContract=true`가 `contracts`를 다시 만든다는 점을 고려해 정의 파일을 모듈 원본 `Contracts/apibridge/servers`에 두거나 `ServerDefinitionPath`를 contracts 밖으로 지정합니다.

## 서버만 단독 실행

```bash
cd todo-api
dotnet run api.cs
curl -s http://localhost:5180/health/ready
curl -s http://localhost:5180/api/todos
```

토큰 설정이 비어 있으면 `/admin/*`는 같은 PC에서만 호출할 수 있습니다.
