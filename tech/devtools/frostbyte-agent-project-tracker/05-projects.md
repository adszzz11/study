---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 적용 방식 | 확인할 결과 |
|---|---|---|
| 소규모 SaaS 버그 수정 릴리스 | 포털 제보와 고객 인터뷰를 각각 Signal로 기록한다. 동일한 버그 Task에 연결하고 현재 Release에 넣는다. 에이전트가 변경 내용·테스트 결과를 남기면 담당자가 검토한다. | Changelog 항목에서 Release와 Task를 찾아 고객 제보, 수정 근거, 테스트 결과까지 추적할 수 있는지 확인한다. |
| 두 에이전트의 병렬 유지보수 | Claude Code와 Codex가 같은 Release의 독립적인 Task를 하나씩 맡는다. 두 세션이 상태와 구현 결정을 갱신한다. 하나를 검토 전 상태로 두고 새 세션이 인수한다. | 새 세션이 다시 물어본 항목 수, 중복으로 수정한 범위, 다른 세션의 상태 갱신을 확인할 수 있었는지 기록한다. |
| 사용자 요청 기반 기능 출시 | 포털 투표가 있는 요청과 인터뷰에서 나온 피드백을 검토하고, 범위를 정한 이유를 Task에 적고 Signal을 연결한다. Release에 배정해 공개 Roadmap과 Changelog를 확인한다. | 팀이 기능 선택 이유를 다시 찾을 수 있는지, 사용자가 요청에서 공개 진행 상태와 출시 결과를 찾을 수 있는지 확인한다. |

## 프로젝트 종료 기록

Task에 연결된 Signal, 배정된 Release, 구현 결정, 검증 결과를 담는다. 작업 완료와 Release 완료 시점의 표시를 각각 기록하고, 마지막에 남은 확인 사항과 담당자를 적는다.

[[tech/devtools/frostbyte-agent-project-tracker/README|학습 경로]]

## Sources

- [Frostbyte – Project tracker for coding agents](https://getfrostbyte.dev/?via=hn)
