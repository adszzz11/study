---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 요청 작성

테스트용 Slack 채널과 로컬 샘플 저장소를 준비한다. 실제 봇이 없어도 요청과 응답을 예제 메시지로 만들어 상태 전이를 먼저 확인할 수 있다.

```text
대상: sample-calc 저장소의 add 함수
변경: 음수 입력을 더할 때 잘못 반환되는 합계 수정
검증: tests/test_calc.py 실행
완료 조건: add 수정과 해당 테스트 통과를 원래 스레드에서 확인
```

## 응답 연습

1. 요청에 `req-001`을 부여하고 원래 메시지가 속한 채널과 스레드의 `thread_ts`를 기록한다.
2. 첫 시도를 `run-001`로 기록하고 샘플 저장소의 대상 리비전에서 테스트를 실행한다. Python·pytest 프로젝트라면 아래 명령을 사용할 수 있다.
3. 아래 상황별 응답을 각각 작성한다. 실제 검증으로 남길 때는 실행한 명령, 대상 리비전과 테스트 결과를 기록한다.

```bash
python -m pytest tests/test_calc.py
```

| 상황 | 스레드에 남길 내용 |
| --- | --- |
| 접수 | 요청 ID, 대상과 완료 조건 |
| 실행 중 | 실행 ID, 현재 단계 |
| 실행 실패 | 실패 단계, 관련 로그, 테스트 미실행 사유 |
| 테스트 실패 | 대상 리비전, 테스트 범위, 실패한 항목과 로그 |
| 테스트 통과 | 대상 리비전, 테스트 범위와 결과, 완료 여부 |
| 테스트 미실행 | 끝난 작업 범위, 미실행 사유, 완료 조건 충족 여부 |

기존 스레드 안에서 받은 요청에는 그 스레드의 `thread_ts`를 사용한다. 채널의 최상위 메시지에서 받은 요청에는 그 메시지의 `ts`를 답글의 `thread_ts`로 사용한다.

## Sources

- 요청을 받은 채널과 스레드에 답글을 보내는 API. [Slack chat.postMessage](https://docs.slack.dev/reference/methods/chat.postMessage/)
- 실패한 실행과 결과 전송을 재시도하는 방법은 [[tech/devtools/slack-bot-task-workflow/04-learning/02-deep-dive|심화 실습]]에서 다룬다.
