---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Embodied Skill Selection에서 내부 증거가 실제 선택으로 이어지는 과정

> **한 줄 정의**: Embodied Skill Selection은 vision-language model(VLM)이 스킬 절차를 불러오기 전에 과제 입력과 각 스킬의 이름·설명을 바탕으로 실행할 스킬을 고르는 단계다.

## Overview

Agent Skills는 선택 시점에 이름과 짧은 설명을 노출한다. VLM selector가 스킬 이름을 출력하면 그 이름에 연결된 절차가 로드된다. 논문은 이 출력 결정을 *behavioral commitment*로 다룬다.

- 세 VLM과 두 embodied skill library에서 **평균 선택 정확도는 43%**였다. 이 지표는 정답 스킬 이름과의 일치 여부를 측정한다. 절차 실행 후 과제 성공률은 초록에 제시되지 않는다.
- 이름 출력 직전 hidden state에 적용한 **linear probe**는 과제의 **64~86%**에서 정답을 판별했다. 그 정보가 실제 출력 결정에 어떻게 쓰였는지는 별도의 개입으로 조사해야 한다.
- 실험에서는 **contrastive activation steering**으로 평균 **+1.6%p**, 정답이 될 수 없는 후보를 제거했을 때 **+13~24%p**의 선택 정확도 향상을 관찰했다. 후보 제거에는 사전에 얻은 적용 가능성 정보가 쓰였다.

## Learning Path

- [ ] [[tech/ai/embodied-skill-selection/01-overview|Overview]]에서 스킬 선택과 절차 로드의 경계를 이해한다.
- [ ] [[tech/ai/embodied-skill-selection/02-ecosystem|Ecosystem]]에서 진단, 추론 개입, 학습 실험을 비교한다.
- [ ] [[tech/ai/embodied-skill-selection/03-references|References]]에서 원문을 읽고 지표의 범위를 확인한다.
- [ ] [[tech/ai/embodied-skill-selection/04-learning/01-getting-started|시작하기]]에서 baseline과 이름 교환 조건을 비교한다.
- [ ] [[tech/ai/embodied-skill-selection/04-learning/02-deep-dive|Deep Dive]]에서 probe 결과와 후보 제거 효과를 분석한다.
- [ ] [[tech/ai/embodied-skill-selection/05-projects|Projects]]에서 metadata 회귀 평가, 후보 필터, supervision 실험을 설계한다.
- [ ] [[tech/ai/embodied-skill-selection/cheatsheet|Cheatsheet]]로 지표와 실험 조건을 복습한다.

## When To Use

- 스킬 이름과 설명을 바꾼 뒤, 같은 과제의 스킬 선택이 어떻게 달라지는지 확인할 때
- 후보 추가나 제거로 생긴 오선택을 추적할 때
- hidden state에 남은 과제 정보와 selector의 출력 사이 관계를 조사할 때

## When Not To Use

- 절차 실행 후의 로봇 과제 성공률을 평가할 때는 별도의 실행 지표가 필요하다.
- 내부 상태를 제공하지 않는 API에서는 출력과 후보군을 이용한 실험만 수행할 수 있다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/deerflow/README|DeerFlow]] — 스킬 라이브러리를 사용하는 agent harness 사례

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
