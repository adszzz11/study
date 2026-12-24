---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 — Skill을 언제 재사용할 수 있을까

아래는 후속 검증을 위한 설계안이다. 실제 실험에는 획득 조건이 기록된 데이터, 참조값, 후보 평가 구현이 필요하다.

## 프로젝트 1 · 해상도 전이 검증

**질문**은 이전에 보지 못한 공간 해상도에서 Skill이 DTI 지표 오차를 낮추는지다.

1. 여러 해상도의 Phantom 중 하나를 최종 평가용으로 남긴다. 같은 원본에서 파생된 데이터가 양쪽에 섞이는지 기록한다.
2. 나머지 조건에서 Skill을 만들고 고정한다. 평가용 참조값은 후보 선택과 Skill 갱신에서 제외한다.
3. 같은 후보 공간, 초기 시드 목록, 탐색 예산으로 Skill 사용군과 미사용군을 실행한다.
4. 각 군에서 검증 기준으로 선택을 마친 뒤 최종 평가 오차를 구한다. 해상도를 바꾸어 반복한다.
5. [[tech/ai/microagent-diffusion-mri/04-learning/01-getting-started|상대 감소율]]과 두 군의 절대 오차를 해상도별로 함께 보고한다. 악화된 조건도 표시한다.

**산출물**은 해상도별 비교표와 선택된 구성 목록이다. 입력 표현, 구조, 학습 전략을 하나씩 고정하고 다시 비교하면 어느 축의 변경에 결과가 민감한지 살펴볼 수 있다.

## 프로젝트 2 · ICRL 탐색 효율 비교

같은 후보 공간에서 ICRL과 무작위 탐색을 비교한다. 무작위 탐색은 이 실습에서 제안한 대조군이다.

```csv
resolution,seed,method,skill_enabled,trial,elapsed_seconds,representation,architecture,strategy,validation_error
```

- 매 시도까지 가장 낮았던 검증 오차를 기록한다. 실패한 시도의 소요 시간도 예산에 포함한다.
- 가로축을 후보 수와 누적 시간으로 바꿔 두 그래프를 그린다. 세로축은 누적 최저 검증 오차로 통일한다.
- 사전에 정한 목표 오차에 처음 도달한 시점과 예산 내 미도달 횟수를 시드별로 기록한다.

**완료 기준**은 후보 수와 시간을 기준으로 했을 때 어느 방법이 앞서는지 각각 설명하고, 최종 평가 오차를 탐색용 검증 오차와 분리해 보고하는 것이다. [[tech/ai/microagent-diffusion-mri/02-ecosystem|비교군 선택 기준]]으로 결론의 범위를 점검한다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
