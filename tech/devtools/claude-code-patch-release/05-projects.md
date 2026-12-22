---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 반복 장애 재현 검증

- 팀이 실제로 관찰한 간헐 장애 한 건을 선택한다. 저장소 리비전과 입력을 고정하고, 현재 버전과 `v2.1.356`에서 같은 횟수로 실행한다.
- 동일한 조건에서 정상 작업도 실행해 회귀 여부를 확인한다.
- 재현 절차, 버전별 실패 횟수와 비율, 대표 오류, 결과물 diff 요약을 남긴다. 실행 기록에는 [[tech/devtools/claude-code-patch-release/cheatsheet|Cheatsheet]]의 양식을 사용한다.

## 팀 단위 단계적 업데이트

1. 대표 워크플로별 성공 기준과 롤백 조건을 먼저 정한다. 예를 들어 필수 작업에서 새 오류가 재현되면 확대를 보류하고 검증된 기준 버전으로 복귀하기로 합의한다.
2. 소수 환경에서 패치 후보를 적용하고, 이전 실패의 재발과 정상 작업의 회귀를 기록한다.
3. 관측 기간과 사전 합의한 기준에 따라 확대, 보류 또는 복귀를 결정한다. 시험 버전, 적용 범위, 관찰 결과, 결정을 기록한다.

## Sources

- 검증 대상인 Claude Code 공식 릴리스 <https://github.com/anthropics/claude-code/releases/tag/v2.1.356>
