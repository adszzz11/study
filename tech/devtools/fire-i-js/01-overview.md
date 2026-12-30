---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Fire i js의 정체를 확인하는 법

## What · 이름에서 알 수 있는 범위

제품명, npm package 이름, GitHub repository 이름은 서로 다를 수 있다. 아래 표는 검색 단서다. 어느 후보도 Fire i js와 동일하다고 확인되지 않았다.

| 후보 표기 | 원문에서 찾을 단서 | 다음 확인 |
|---|---|---|
| Fire.js | JavaScript 파일명 또는 라이브러리명 | script의 배포 경로와 README 대조 |
| FireI.js | 대문자 I가 포함된 이름 | import 문자열과 scope 확인 |
| Fire 계열 CLI | 함수가 명령어로 노출되는 예제 | 실행 언어와 명령어 등록 방식 |
| Firebase JavaScript SDK | 로그인이나 데이터베이스 접근 | 서비스명과 SDK 초기화 코드 |
| Firecrawl JavaScript SDK | URL에서 Markdown 추출 | API endpoint와 응답 예시 |

## Why · 식별이 먼저인 이유

같은 `await run(input)`이라도 로컬 변환은 CPU와 메모리가, 외부 API 호출은 네트워크 지연과 요청 한도가 병목일 수 있다. 호출이 프로세스 밖으로 나가는지 확인해야 측정할 비용과 실패 조건을 정할 수 있다.

## 핵심 특징을 확인할 근거

| 질문 | 확인할 증거 |
|---|---|
| Node.js 또는 Browser에서 동작하는가 | 지원 버전 표, 브라우저 빌드, 각 환경의 최소 실행 결과 |
| Deno와 Bun에서도 동작하는가 | runtime별 CI 기록과 동일 입력의 결과 |
| ESM과 CommonJS를 모두 제공하는가 | package.json의 type, exports 및 import와 require 테스트 |
| TypeScript를 지원하는가 | types, 선언 파일과 실제 반환값의 일치 여부 |
| 어디까지 공개 API인가 | 문서화된 export, Promise 반환 여부, 이벤트 구독과 해제 방법 |
| 어떻게 확장하고 설정하는가 | 환경변수와 코드 설정의 우선순위, Plugin·Middleware·Hook 예제 |
| 실패와 의존성을 어떻게 관리하는가 | 예외 유형, 복구 절차, 직접·전이 의존성 목록 |

모든 항목은 미확인이다. 예를 들어 `exports`가 있어도 브라우저에서 Node.js 전용 모듈을 호출하면 실행에 실패할 수 있다.

## Sources

- [Node.js 패키지 진입점과 모듈 형식](https://nodejs.org/api/packages.html)
- [npm package.json 필드](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/)
