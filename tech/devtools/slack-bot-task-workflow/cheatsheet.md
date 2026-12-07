---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 요청과 결과

```text
요청  대상 저장소·파일 + 원하는 변경 + 검증 범위 + 완료 조건
접수  request_id + 채널 + thread_ts
실행  run_id + 대상 리비전 + 실행 상태
결과  변경 요약 + 테스트 범위·상태 + 실패 단계·로그 또는 미실행 사유
```

| 상황 | 확인할 항목 |
| --- | --- |
| 필수 테스트 통과 | 실행 성공, 검사 대상 리비전, 필수 테스트 통과를 확인하고 완료로 표시한다. |
| 테스트 실패 | 실패 테스트와 해당 실행 로그를 남긴다. |
| 테스트 미실행 | 끝난 단계와 테스트를 실행하지 못한 사유를 남긴다. |
| 작업을 다시 실행 | 같은 `request_id`에 새 `run_id`를 발급하고 해당 시도의 검증 결과를 저장한다. |
| Slack 전송 실패 | 저장된 결과의 전송을 재시도한다. HTTP 429이면 `Retry-After`를 따른다. |
| 동시 요청 | 각 `request_id`가 원래 Slack 채널과 스레드를 가리키는지 점검한다. |

## Sources

- `channel`, `thread_ts`를 사용한 스레드 답글. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/)
- API 호출 제한과 재시도 간격. [Slack Web API rate limits](https://docs.slack.dev/apis/web-api/rate-limits/)
- 학습 순서와 나머지 노트는 [[tech/devtools/slack-bot-task-workflow/README|Slack을 통한 봇 작업 요청과 결과 확인]]에서 확인한다.
