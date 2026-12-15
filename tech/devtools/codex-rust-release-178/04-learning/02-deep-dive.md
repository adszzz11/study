---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

## 1. JSON 이벤트와 완료 시점 기록

테스트 workspace에서 읽기 작업을 요청한다. stderr를 따로 저장하면 JSON 스트림과 프로세스 진단을 함께 볼 수 있다. 아래 예제의 일반 작업은 JSON 출력 형식을 확인하는 용도다. Goal 완료 시점은 활성 Goal이 있는 세션에서 별도로 관찰한다.

```bash
codex exec --json '현재 테스트 폴더의 Markdown 파일 목록을 확인해 줘.' \
  > events.jsonl 2> diagnostics.log
exit_code=$?
printf 'exit_code=%s\n' "$exit_code"
```

| 관찰 항목 | 확인할 내용 |
|---|---|
| tool call, hook prompt, subagent 활동 | 원본 이벤트의 유형과 순서를 남긴다. hook과 subagent 활동은 해당 기능이 활성화되고 실제로 동작한 실행에서 확인한다. |
| warning과 error | 실제 출력의 warning 표시를 기준으로 별도 집계한다. 이미 알고 있는 유형 외의 레코드도 원본을 보존해 파서가 스트림을 계속 처리하는지 점검한다. |
| 활성 Goal | 중간 turn 종료, 후속 이벤트, 최종 답변과 프로세스 종료의 순서를 남긴다. 호출자의 완료 처리가 중간 turn 뒤에 실행되는지 확인한다. |

## 2. 재연결에서 복구와 보류 관찰

1. Cloud 테스트 대화에서 답변을 기다리는 동안 연결을 끊었다가 복구한다. 답변이 끊긴 동안 도착했다면 복구 후 transcript에 나타나는지 확인한다.
2. 편집 중인 draft를 준비하고 재연결 후 이어 쓸 수 있는지 확인한다. 전송 여부가 불확실한 메시지가 생기면 검토 상태로 남는지 확인한다.
3. 테스트 대화에서 권한 변경을 동반하는 재연결을 관찰할 수 있다면, 변경 확인에 실패했을 때 queued prompt가 보류되는지 확인한다. 권한 상태와 메시지 전달 상태를 기록지의 별도 열에 적는다.
4. 전환·재개·fork 전후의 workspace 폴더와 권한 설정을 비교한다. 환경에서 재현하지 못한 조건은 미재현으로 표시한다.

## 3. 이력 요청에서 상세 로딩 비교

같은 대화에서 이력 상세를 포함한 응답과 상세를 지연한 응답을 비교한다. changelog에서 `thread/items/read`의 deferral과 item revision을 확인하고, 실제 request 형식은 사용 중인 버전의 app-server reference에서 확인한다.

- 목록의 turn metadata만으로 tool call, 파일 수정, subagent 활동을 표시할 수 있는지 확인한다.
- 이미지나 tool output 항목을 펼칠 때만 상세가 조회되는지 요청 로그에서 확인한다.
- 재개 후 같은 항목과 revision의 cache를 재사용할 수 있는지 확인한다. revision이 달라진 항목은 다시 조회해 이전 상세가 남는지 점검한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/pull/66906
- https://github.com/openai/codex/pull/66928
- https://github.com/openai/codex/pull/67295
- https://github.com/openai/codex/pull/67361
- https://github.com/openai/codex/pull/66798
- https://github.com/openai/codex/pull/67260

