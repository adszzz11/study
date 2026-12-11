---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# SACD Ecosystem

## Attribution 접근 비교

| 접근 | 답하는 질문 | 필요한 데이터와 해석 범위 | 논문에서의 위치 |
|---|---|---|---|
| Correlation-based attribution | 어떤 chunk나 행동이 성공·실패와 자주 함께 나타나는가? | 기존 rollout으로 후보를 좁힐 수 있다. 난이도에 따라 chunk 노출이나 행동 선택이 달라지면 집계값에 그 영향이 섞인다. | 초록의 비교 baseline |
| Standard causal discovery | 어떤 인과 구조가 측정 변수, 데이터, 모델 가정과 양립하는가? | 비교 결과는 변수 정의, 모델 가정, 각 방법에 제공한 개입 데이터에 좌우된다. | 초록의 비교 baseline. 알고리즘과 입력 조건은 제공된 자료에서 확인하기 어렵다. |
| Chunk ablation | 특정 chunk를 제거하면 현재 skill 구성에서 성공률이 얼마나 바뀌는가? | 같은 조건에서 원본과 제거본을 비교해 총효과를 추정한다. 경로와 chunk 간 상호작용을 확인하려면 추가 비교가 필요하다. | 적용 시 사용할 수 있는 실험 대안 |
| SACD | Chunk가 어떤 행동을 유도하고, 그 행동은 성공 가능성에 어떤 영향을 주는가? | Skill과 behavior 두 수준에서 수집한 개입 데이터로 진단과 예측을 지원한다. 행동을 측정하고 개입할 수 있는 환경이 필요하다. | 논문의 제안 방법 |

## 적용 순서

- 조사할 chunk가 많으면 기존 rollout의 상관관계로 우선순위를 잡는다.
- 제거 결정을 평가하려면 원본과 제거본을 같은 task 분포에 배정한다.
- 수정 근거로 행동 경로가 필요하면 skill 개입과 behavior 개입을 설계한다. 두 chunk가 같은 절차를 유도할 수 있다면 동시 제거 구성도 평가한다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
