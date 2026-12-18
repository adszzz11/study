---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem — 운영 방식 비교

[[tech/devtools/deepseek-harness-plugins/README|학습 경로]]

팀에서 이미 쓰는 도구를 기준으로 작업 기록, 세션 응답, 결과 검토가 어디에서 일어나는지 비교한다. 아래 비교는 운영 구조를 기준으로 한다.

| 대안 | Harness에서 제공하는 방식 | 선택 기준 |
| --- | --- | --- |
| 외부 Kanban과 개별 에이전트 세션 | Board에서 작업을 계획하고 sidebar에서 현재 세션 상태를 본다. | 팀 작업 기록의 기준이 외부 보드인지, Harness에서 개입 대상을 찾는 빈도가 높은지 확인한다. |
| 수동 요약과 새 채팅 | Sidecar로 현재 맥락을 읽고 brief를 새 세션으로 넘긴다. | 요약 작성과 검토에 드는 시간, 인계에서 누락된 결정 수를 비교한다. |
| 별도 Git 리뷰 화면 | 세션에서 제시된 커밋을 열고 줄을 인용해 피드백한다. | 에이전트와 수정 의견을 빠르게 주고받는지, 팀 승인과 지속적인 기록이 필요한지 확인한다. |
| Shell script · task runner · CI | 세션 가까이에서 YAML 다단계 절차를 재실행한다. | 환경 격리, 실패 처리, 팀 공용 로그가 필요한 범위를 확인한다. |
| `cron` · 외부 scheduler | Scheduled script가 백그라운드에서 상태를 polling한다. | 스크립트가 실행되는 위치와 운영자가 결과를 확인하는 경로를 비교한다. |

## Sources

- `@lukstei/dsh-plugins` User Guide · <https://lukstei.com/dsh-plugins/>
