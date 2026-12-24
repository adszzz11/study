---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 비교군으로 읽는 MicroAgent

## 비교 목적에 따라 기준선 고르기

| 접근법 | 무엇을 하는가 | MicroAgent와 비교할 때 답할 질문 |
|---|---|---|
| Conventional Fitting | 관측 신호에 목표 모델을 피팅해 파라미터를 구한다 | 전체 접근법이 기존 피팅보다 오차를 줄이는가? |
| 기존 Self-supervised 방법 | 관측 데이터에서 학습 신호를 얻어 정량화한다 | 평가한 기존 학습법과 비교해 오차가 낮은가? |
| Skill-free Agent | 축적된 Skill 없이 후보를 탐색한다 | 과거 경험을 활용하면 새 조건에서 얼마나 개선되는가? |
| MicroAgent | 데이터와 목표 모델에 맞춰 후보를 생성하고 평가 이력과 Skill을 활용한다 | 어떤 조건에서 탐색 효율과 정량화 성능을 함께 개선하는가? |

기존 피팅과의 차이에는 학습 방식과 구성 탐색의 효과가 함께 들어갈 수 있다. Skill의 기여를 보려면 다른 조건을 맞춘 뒤 Skill 사용 여부만 바꾸는 **Ablation**이 적합하다.

## 서로 다른 세 가지 성과

- **정량화 정확도**는 같은 데이터와 지표에서 추정 오차를 비교한다. DTI와 NODDI는 출력이 달라 하나의 오차율로 합치기 어렵다.
- **탐색 효율**은 일정 예산에서 얻은 최선의 오차나 목표 오차에 도달하기까지의 비용으로 평가할 수 있다. 논문이 사용한 정확한 정의는 확인이 필요하다.
- **적응성**은 해상도별로 선택한 구성이 달라졌는지, 그 선택으로 오차도 줄었는지 따로 살핀다.

예를 들어 무거운 후보 하나가 가벼운 후보 열 개보다 오래 걸릴 수 있다. 후보 수와 실제 시간을 함께 기록하면 두 기준에서 순위가 바뀌는지 알 수 있다. [[tech/ai/microagent-diffusion-mri/05-projects|비교 실험 설계]]에서 이를 연습한다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
