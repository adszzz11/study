---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# SACD Overview

## What

Agent는 skill 문서에서 절차 지식을 받아 실행한다. SACD는 문서를 chunk 단위로 보고, 어떤 chunk가 행동을 바꾸는지와 그 행동이 성공 가능성에 미치는 영향을 함께 추정한다.

## Why

한 chunk가 필요한 검증을 늘리는 동안 다른 chunk가 불필요한 재시도를 늘릴 수 있다. 문서 전체 성공률만 보면 어느 절차를 손볼지 판단하기 어렵다. 어려운 task에 검증 chunk가 더 자주 제공되면, 난이도별로 도움이 되는 chunk도 전체 집계에서는 실패와 함께 관찰될 수 있다. 재시도와 실패의 관계도 이전 실행 상태의 영향을 받는다. 먼저 발생한 오류가 재시도와 최종 실패 모두를 유발할 수 있다.

## 핵심 특징

| 구성 | SACD에서의 역할 | 해석할 때 볼 점 |
|---|---|---|
| Heterogeneous graph | Task context, skill chunk, agent behavior, task success를 서로 다른 변수 유형으로 모델링한다. | 중심 경로는 `chunk → behavior → success`다. 허용 edge와 행동의 시간 구조는 제공된 초록 정보에서 확인하기 어렵다. |
| Skill-level intervention | Skill을 바꾼 rollout으로 chunk와 행동·결과의 관계를 추정한다. | 실습에서는 같은 난이도에서 chunk 포함 여부를 무작위로 바꾼다. |
| Behavior-level intervention | 행동을 바꾼 rollout으로 행동과 결과 사이의 observational confounding을 완화한다. | 실습에서는 동일한 초기 상태에서 대상 행동만 바꾸고 실행 조건이 함께 변했는지 점검한다. |
| Differentiable causal discovery | Causal structure와 causal mechanism을 동시에 학습한다. | Structure는 변수 간 연결을, mechanism은 연결된 입력이 바뀔 때 행동이나 성공 분포가 어떻게 달라지는지를 표현한다. |

- **Post-hoc diagnosis** — 실행 trajectory를 바탕으로 beneficial, harmful, neutral chunk를 식별한다. 특정 chunk가 재시도를 늘리고 그 재시도가 동일한 유형의 task에서 성공 가능성을 낮춘다면, 해당 경로를 문서 수정 근거로 삼을 수 있다.
- **Pre-hoc prediction** — 실행 전에 task context와 skill 구성을 입력해 행동 분포와 outcome 분포를 추정한다. 두 구성의 성공 확률이 비슷해도 검증이나 재시도 발생 확률은 다를 수 있다.

보고된 성능과 해석 범위는 [[tech/ai/causal-skill-attribution/03-references|References]]에서 확인한다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
