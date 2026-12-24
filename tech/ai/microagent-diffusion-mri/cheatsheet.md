---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# MicroAgent Cheatsheet

## 알고리즘을 읽는 순서

| 기호 | 의미 | 확인 질문 |
|---|---|---|
| D, M | 데이터 특성과 목표 모델 | 어느 획득 조건에서 DTI 또는 NODDI를 추정하는가? |
| R, A, T | 입력 표현, 신경망 구조, 학습 전략 | 이번 후보에서 무엇이 바뀌었는가? |
| r | 다차원 Reward | 기준들이 충돌하면 어떻게 선택하는가? |
| H | 현재 탐색의 후보와 평가 이력 | 다음 제안에 어떤 결과가 반영되는가? |
| S | 이전 탐색에서 얻은 Skill | 평가 데이터와 분리된 경험인가? |

기호는 [[tech/ai/microagent-diffusion-mri/04-learning/02-deep-dive|개념 설명용 표기]]다.

## 숫자를 인용하기 전

- **4개 획득 조건**에서 DTI 지표 오차가 기존 피팅 및 비교한 Self-supervised 방법보다 낮았다.
- **CHCP**에서 평가한 NODDI 파라미터 모두 오차가 감소했다.
- **5배 가속** 종양 데이터에서는 주변 백질 경로 복원의 정성적 개선을 보고했다.
- **70% 초과 감소**는 Multi-resolution Phantom의 DTI 지표 오차에 해당한다. 분모는 Skill-free Agent의 오차다.
- **탐색 효율 1위**는 대표 Configuration Search에서의 ICRL 결과다. 시간 단축률은 확인되지 않았다.

## 빠른 판독

```text
상대 감소율 = (기준 오차 − 비교 오차) / 기준 오차
기준 오차 > 0일 때
70% 초과 감소 ⇔ 비교 오차 < 기준 오차 × 0.30
```

[[tech/ai/microagent-diffusion-mri/03-references|실험별 근거 확인]] · [[tech/ai/microagent-diffusion-mri/README|학습 경로로 돌아가기]]

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
