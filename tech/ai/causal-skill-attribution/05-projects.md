---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# SACD Projects

| 프로젝트 | 구현 범위 | 결과물과 검증 기준 |
|---|---|---|
| Skill 문서 감사 | Skill 하나를 chunk로 나누고 실패 유형별로 원본과 chunk 제거본을 실행한다. 개입할 수 있는 행동은 같은 실행 상태에서 실행 여부를 바꿔 비교한다. | Chunk ID, 관련 행동, 성공률 차이, task 유형을 담은 감사표. 수정 후보의 효과를 별도 rollout에서 재검증한다. |
| Skill 경량화 | Neutral 후보를 하나씩 제거하고 여러 후보를 함께 뺀 구성까지 평가한다. 빈도가 낮은 task 유형도 따로 집계한다. | 원본과 경량본의 길이를 같은 단위로 비교하고, 전체·유형별 성공률 및 주요 행동 발생률을 함께 기록한다. |
| 실행 전 skill 선택 | Task별로 후보 구성의 행동과 성공 확률을 예측하고, 예측으로 고른 구성과 기존 기본 구성을 실행한다. | 후보별 예측·실측 평가표. 실제 성공률, 행동 확률의 예측 오차, 후보 순위 일치 여부를 측정한다. |

## 감사표 예시

```text
chunk_id | task_group | behavior | baseline_n | variant_n
baseline_success_rate | variant_success_rate | delta_pp | follow_up_result
```

차이의 방향은 `variant − baseline`으로 정의한다. 동일한 task 집합으로 비교하고, 본 실험을 본 뒤 고른 수정 후보는 별도 rollout에서 확인한다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
