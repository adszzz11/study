---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Fire i js의 비교 대상 고르기

## 같은 입력과 출력으로 비교하기

Fire i js의 용도가 밝혀지면 해당 행의 과제를 먼저 실행한다. 서로 다른 행의 도구를 한 순위표에 넣으면 서비스가 대신 처리한 일까지 라이브러리 성능으로 해석하기 쉽다.

| 확인된 용도 | 비교 후보와 특징 | 같은 조건에서 해 볼 과제 |
|---|---|---|
| CLI | Commander.js의 명령·옵션 정의, Yargs의 argument parsing | 필수 옵션 누락 시 도움말과 종료 코드 비교 |
| HTTP 서버 | Express의 routing·middleware, Fastify의 schema 검증·plugin | 같은 JSON 요청을 검증하고 잘못된 필드에 400을 반환하는 코드와 지연 비교 |
| BaaS 연동 | Firebase JS SDK의 Authentication과 Database | 로그인 후 사용자별 레코드 읽기, 권한 거부와 요청 비용 확인 |
| Web scraping | Firecrawl의 웹 콘텐츠 추출과 변환 | 허용된 같은 페이지에서 본문 누락률과 문서당 비용 비교 |
| Browser automation | Playwright의 브라우저 제어와 테스트 | 버튼 클릭 후 나타나는 텍스트를 읽고 timeout 재현 |

## 선택을 가르는 질문

- **수집과 조작** — 최종 산출물이 Markdown이면 본문 품질을 측정한다. 클릭 순서나 화면 상태를 검증해야 하면 브라우저 제어 범위를 살핀다.
- **외부 SDK** — 인증정보가 머무는 위치, API 한도, 데이터 반출 형식과 교체 비용을 확인한다.
- **서버와 CLI** — 서버는 동시 요청에서의 지연을, 단발 CLI는 프로세스 시작부터 종료까지 걸린 시간을 비교한다.

## Sources

아래는 비교 후보의 문서다.

- [Commander.js](https://github.com/tj/commander.js/) · [Yargs](https://yargs.js.org/)
- [Express](https://expressjs.com/) · [Fastify](https://fastify.dev/)
- [Firebase Web](https://firebase.google.com/docs/web/setup) · [Firecrawl](https://docs.firecrawl.dev/) · [Playwright](https://playwright.dev/docs/intro)
