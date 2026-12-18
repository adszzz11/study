---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

[[tech/ai/agentic-ux/README|Agentic UX의 상태 표시와 사용자 제어]]

## 상태 모델

실행 시작 시 기준값과 날씨 입력을 작업 레코드에 저장한다. 실행 중 슬라이더를 움직이면 사용자 설정을 갱신한다. 완료 결과에는 해당 작업에 저장한 입력과 적용값을 표시한다.

```text
settings  { autoEvaluate: false, thresholdPct: 70 }
activeRun { id: "run-01", thresholdPct: 40, rainChancePct: 60,
            status: "running", cancelRequested: true }
```

| 현재 상태 | 사건 | 다음 표시 |
|---|---|---|
| `idle` | 자동 평가 시작 조건 충족 | `running` · 평가 중, 이번 평가 기준 표시 |
| `running` | 설정 변경 | `running` · 이번 평가 기준 유지, 다음 평가 기준 갱신 |
| `running` | 중지 요청 접수 | `running` · 중지 요청됨 |
| `running` | 작업의 중지 확정 | `cancelled` · 중지 완료 |
| `running` | 결과 또는 오류 확정 | `completed` 또는 `failed` · 결과 이유 또는 실패 원인 표시 |

## 완료와 중지 요청이 겹칠 때

같은 작업 ID에서 처음 확정된 종료 상태를 유지한다. 계산 완료가 먼저 확정됐으면 결과를 보여주고, 요청이 도착했을 때 평가가 이미 끝났음을 표시한다. 중지가 먼저 확정됐으면 늦게 도착한 계산 결과가 화면을 덮어쓰지 않게 한다. 다음 평가는 새 ID를 사용한다.

‘중지 요청됨’과 ‘중지 완료’는 각각 텍스트로 제공한다. 웹에서는 일반적인 진행·완료 메시지에 `role="status"`를 적용하고 갱신 뒤에도 사용자의 키보드 포커스가 유지되는지 확인한다.

## 검증

- 실행 중 40%에서 70%로 바꾸고 완료해도 결과의 적용값이 40%인지 확인한다.
- 중지 처리를 지연시켜 실제 중지까지 ‘중지 요청됨’이 표시되는지 확인한다.
- 완료가 먼저 확정되는 순서와 중지가 먼저 확정되는 순서를 각각 재현한다.

## Sources

- Nielsen Norman Group — User Control and Freedom. https://www.nngroup.com/articles/user-control-and-freedom/
- W3C WCAG 2.2 — Understanding Status Messages. https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
