---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 상태 기록

| 기록 단위 | 저장할 항목 |
| --- | --- |
| 요청 | `request_id`, 요청자, 채널, `thread_ts`, 대상, 완료 조건 |
| 실행 시도 | `request_id`, `run_id`, 실행 상태, 대상 리비전, 실패 단계 |
| 검증 | `run_id`, 검사 시점의 리비전, 명령과 범위, 통과·실패·미실행, 로그 |
| 알림 | `run_id`, 전송 상태, 저장된 결과, 전송 성공 시 Slack 메시지 `ts` |

같은 요청이라도 다시 실행하면 새 `run_id`를 부여한다. Slack Events API를 쓴다면 동일한 `event_id`가 재전송됐을 때 접수 기록을 재사용하도록 처리한다.

## 실행 재시도

1. `req-001 / run-001`에서 테스트가 실패하도록 샘플 입력을 구성하고, 실패 결과와 대상 리비전을 저장한다.
2. 원인을 수정한 뒤 같은 요청에 `run-002`를 발급해 테스트를 실행한다.
3. 두 시도의 응답이 같은 스레드에 나타나고, 각 결과에 나온 `run_id`와 리비전이 저장 기록과 일치하는지 확인한다.

## 알림 재시도

1. 실행과 검증 결과를 저장한 다음, Slack 전송 전에 오류를 주입한다.
2. 큐나 저장소에서 해당 알림을 다시 읽고, 저장한 결과를 같은 스레드에 전송한다. HTTP 429 응답을 받았다면 Slack의 `Retry-After` 헤더 값만큼 기다린다.
3. 실행 횟수와 `run_id`는 그대로이고 전송 상태만 성공으로 바뀌는지 확인한다.
4. Slack이 메시지를 받았지만 봇이 응답을 받지 못한 경우도 고려한다. 이때는 결과가 이미 게시됐을 수 있으므로 재전송에 따른 중복 메시지를 처리할 기준을 정한다.

## Sources

- 이벤트 재전송과 이벤트 ID. [Slack Events API](https://docs.slack.dev/apis/events-api/)
- API 호출 제한과 재시도 대기 시간. [Slack Web API rate limits](https://docs.slack.dev/apis/web-api/rate-limits/)
