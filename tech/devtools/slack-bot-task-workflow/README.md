---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Slack을 통한 봇 작업 요청과 결과 확인

> **한 줄 정의**: Slack에서 봇에 작업을 요청하고, 응답과 검증 상태를 통해 요청한 작업의 결과를 확인하는 개발 워크플로다.

## Overview

영상 「Orca가 1위에 오른 주간 GitHub TOP 10」의 Orca 시연에는 Slack 요청, 봇 응답, 테스트 통과 표시가 함께 나온다. 자료에서 확인 가능한 범위는 화면에 나타난 세 요소까지다.

이 노트의 실습에서는 요청에 `request_id`, 실행 시도에 `run_id`를 부여한다. Slack 스레드에 대상 리비전과 테스트 범위를 남기면 요청자가 무엇이 어떤 근거로 완료됐는지 확인할 수 있다.

## Learning Path

- [ ] [[tech/devtools/slack-bot-task-workflow/01-overview|Overview]]에서 요청부터 검증까지의 흐름 파악하기
- [ ] [[tech/devtools/slack-bot-task-workflow/02-ecosystem|Ecosystem]]에서 Orca, CLI-Anything, superpowers의 관점 비교하기
- [ ] [[tech/devtools/slack-bot-task-workflow/03-references|References]]에서 영상 자료의 범위와 Slack API 문서 확인하기
- [ ] [[tech/devtools/slack-bot-task-workflow/04-learning/01-getting-started|시작하기]]에서 완료 조건을 담은 요청과 응답 작성하기
- [ ] [[tech/devtools/slack-bot-task-workflow/04-learning/02-deep-dive|심화 실습]]에서 실행 재시도와 응답 전송 실패 재현하기
- [ ] [[tech/devtools/slack-bot-task-workflow/05-projects|Projects]]에서 프로젝트를 골라 완료 기준 검증하기
- [ ] [[tech/devtools/slack-bot-task-workflow/cheatsheet|Cheatsheet]]로 요청과 결과 메시지 점검하기

## When To Use

- 팀이 Slack에서 범위가 명확한 작업이나 테스트를 요청하고 결과를 같은 스레드에서 확인할 때
- 동시 요청과 재시도가 있어 작업 시도별 테스트 범위와 결과를 추적해야 할 때

## When Not To Use

- 요청 대상과 완료 조건을 정하려면 먼저 설계 논의가 필요할 때
- 운영 환경 변경에 별도 승인 절차가 필요하고 Slack 요청만으로는 실행 권한을 확인할 수 없을 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/qa/README|QA]]
- [[tech/ai/cli-anything/README|CLI-Anything]]

## Sources

- 시연 관찰은 제공된 영상 dossier를 바탕으로 정리했다. 원본 영상 URL은 제공되지 않았다.
- Slack 스레드 답글에 사용하는 `thread_ts`를 설명한다. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/)
- Slack 이벤트 수신과 재전송 동작을 설명한다. [Slack Events API](https://docs.slack.dev/apis/events-api/)
