---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

| 프로젝트 | 구현 범위 | 완료 기준 |
|---|---|---|
| Provider별 5.6 전환 점검표 | 플랜, provider, endpoint, region, model ID, quota, fast mode, effort, auto-compact 설정, 데이터 보존 조건을 환경별로 기록한다. | 환경마다 기대 모델과 관찰 모델이 기록되고, 가용성 fallback과 quota 실패·대기를 구분한다. 전환 보류 환경은 사용 가능한 고정 ID 또는 계열 기본값을 기록한다. |
| Headless 회귀 검증 | 작은 schema와 `tools`가 지정된 agent로 정상 실행, 중단 결과 처리, background 완료를 검증한다. | 정상 결과는 schema를 통과하고, 중단은 성공으로 집계되지 않으며, 완료 결과를 받은 뒤 프로세스가 종료한다. 각 실행의 stdout·stderr·종료 코드를 보관한다. |
| Worktree 보존 실험 | 격리된 저장소에서 agent 재개 전후의 변경 위치와 상위 세션 삭제 후 내부 세션 변경을 검사한다. | main checkout diff가 기준 상태와 일치하고, agent의 추적 파일 변경과 untracked 파일이 해당 worktree에 남는다. |

점검 기록에는 예상값, 관찰값, 확인 날짜를 남긴다. 환경 제약으로 실행하지 못한 항목은 사유를 적어 합격 결과와 구별한다.

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
