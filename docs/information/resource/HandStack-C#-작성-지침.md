---
sidebar_position: 81
---

# HandStack C# 작성 지침

이 문서는 HandStack 저장소의 C# 소스(호스트, 모듈, 공통 인프라, CLI, 테스트)와 함수 계약(`.fnc`, `featureMain.cs`)의 C# script를 작성할 때 지켜야 할 주석 규칙을 명시합니다. 화면 HTML/JavaScript는 [HandStack 화면 JavaScript 작성 지침](./HandStack-화면-JavaScript-작성-지침.md)을 따릅니다.

## 코드 주석 규칙

- 신규 코드: `//`, `/* */` 주석을 추가하지 않습니다. No Comment.
- 의도 표현: 식별자 이름과 메서드 분리로 의도를 드러냅니다. 배경 설명이 필요하면 커밋 메시지, PR 본문, 연계 문서에 남깁니다.
- 기존 주석: 코드를 수정하면서 주변의 `//`, `/* */` 주석을 발견하면 같은 변경에서 함께 삭제합니다. 저장소의 기존 C# 소스는 이 규칙에 맞춰 `//`, `/* */` 주석을 제거했습니다.
- 유지 대상: `///` XML 문서 주석과 `#region`/`#endregion`은 유지합니다. 요청 없이 새로 늘리거나 지우지 않습니다.
- 계약 파일: `.fnc`의 `<script>` 안에 들어가는 C# 코드에도 같은 규칙을 적용합니다. `.fnc`, `.dbc`, `.txn`의 XML/JSON 계약 구조(예: `Comment` 필드, XML 주석)는 이 규칙의 대상이 아닙니다.

## 확인 방법

- 문자열 안의 `//`(URL, 경로, 정규식 패턴)는 주석이 아니므로 정규식 검색만으로 삭제하지 않습니다. Roslyn 같은 구문 분석 기반 도구로 `SingleLineCommentTrivia`, `MultiLineCommentTrivia`만 대상으로 합니다.
- 삭제 전후로 `///` 줄 수와 `#region` 개수가 같은지, 관련 프로젝트 빌드(`dotnet build <csproj> -c Debug`)가 성공하는지 확인합니다.
