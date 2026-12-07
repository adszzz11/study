---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 시연 자료

- 영상 제목은 「Orca가 1위에 오른 주간 GitHub TOP 10」이다. 제공된 dossier에 원본 영상 URL이 없다.
- Orca 시연에서 확인할 수 있는 요소는 Slack 요청, 봇 응답, 테스트 통과 표시다. 요청 형식, 실행 환경, 테스트 명령, Slack 연동 방식은 자료에서 확인할 수 없다.

## 읽는 순서

1. [[tech/devtools/slack-bot-task-workflow/01-overview|Overview]]에서 영상 관찰과 설계 모델을 확인한다.
2. Slack 메시지 API에서 원래 요청 스레드로 답글을 보내는 데 필요한 값인 `channel`과 `thread_ts`를 확인한다.
3. Events API로 요청을 받는 구성이라면 이벤트 재전송 방식을 읽고, Web API rate limits 문서에서 결과 발송이 제한됐을 때의 대기 방식을 확인한다.
4. [[tech/devtools/slack-bot-task-workflow/02-ecosystem|Ecosystem]]의 실행 명령과 설계·계획 사례는 각 프로젝트 문서에서 읽는다.

## Sources

- 원래 Slack 스레드에 결과를 붙이는 방법. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/)
- 이벤트 수신과 재전송. [Slack Events API](https://docs.slack.dev/apis/events-api/)
- HTTP 429와 `Retry-After` 처리. [Slack Web API rate limits](https://docs.slack.dev/apis/web-api/rate-limits/)
- 실행 명령 중심 비교 자료. [CLI-Anything repository](https://github.com/HKUDS/CLI-Anything)
- 설계·계획 중심 비교 자료. [superpowers repository](https://github.com/obra/superpowers)
