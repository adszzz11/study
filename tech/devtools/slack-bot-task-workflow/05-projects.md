---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 구현 범위 | 완료 기준 |
| --- | --- | --- |
| 단위 테스트 요청 봇 | Slack으로 샘플 저장소와 테스트 범위를 받고, 대상 리비전과 테스트 결과를 원래 스레드에 게시한다. | 두 요청을 동시에 보내도 응답이 올바른 스레드에 도착하고 통과·실패·미실행을 구별한다. |
| 소규모 코드 수정 및 검증 봇 | 명시된 파일과 완료 조건을 받아 요청자 권한과 허용 범위를 확인한 뒤, 변경 요약과 테스트 결과를 반환한다. | 첫 시도가 테스트에 실패하고 다음 시도가 성공했을 때, 변경과 테스트 결과가 각각의 `run_id` 및 리비전과 일치한다. |
| Slack 결과 알림 복구 | 실행 결과와 전송 상태를 각각 저장하고, 결과 게시 단계에 오류를 주입한다. | 전송을 다시 시도해도 실행 횟수가 그대로이며 저장한 결과가 원래 스레드에 도착한다. |

## 공통 결과 예시

```text
요청 req-014 · 실행 run-002
대상 sample-calc @ a1b2c3d
변경 add의 음수 입력 처리 수정
검증 tests/test_calc.py · 4 passed
상태 완료
```

실패 재현에는 테스트용 Slack 채널과 샘플 저장소를 사용한다. 테스트가 미실행이면 그 사유를, 실행에 실패했다면 실패 단계와 해당 실행 로그를 응답에 남긴다.

## Sources

- 스레드에 테스트 결과를 게시하는 API. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/)
- 시나리오별 검증 순서는 [[tech/devtools/slack-bot-task-workflow/04-learning/02-deep-dive|심화 실습]]을 참고한다.
