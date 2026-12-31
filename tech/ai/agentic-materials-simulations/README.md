---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Benchmarks, Skills and Workflows — 재료 시뮬레이션을 위한 Agentic AI

> **한 줄 정의**: AI Agent가 domain-specific skills와 executable workflows를 활용해 재료의 물성을 자율적으로 계산하고, 전용 benchmark로 계산 정확도와 효율성을 각각 평가하는 연구다.

## Overview

두 Agent가 같은 전자 밴드 구조를 예측해도 한쪽이 매번 계산을 여러 번 다시 수행한다면, 같은 예산으로 조사할 수 있는 재료 수가 달라진다. 이 연구는 **물성 예측이 얼마나 정확한가**와 **그 결과를 얻는 데 얼마나 많은 자원이 드는가**를 함께 묻는다.

초록에 따르면 Agent는 이미 여러 물성을 높은 정확도로 추정할 수 있다. 더 어려운 재료 시뮬레이션으로 적용 범위를 넓히려면 계산 효율을 개선해야 한다. 이 노트에서는 전자 밴드 구조와 포논 진동수를 사례로 두 평가 축을 읽는 법을 익힌다.

## Learning Path

- [ ] [[tech/ai/agentic-materials-simulations/01-overview|Overview]]에서 물성 예측과 자율 재료 탐색의 관계를 설명한다.
- [ ] [[tech/ai/agentic-materials-simulations/02-ecosystem|Ecosystem]]에서 Agent와 workflow engine의 역할을 비교한다.
- [ ] [[tech/ai/agentic-materials-simulations/03-references|References]]에서 초록으로 확인할 수 있는 주장을 구분한다.
- [ ] [[tech/ai/agentic-materials-simulations/04-learning/01-getting-started|시작하기]]에서 가상 실행 세 건을 채점한다.
- [ ] [[tech/ai/agentic-materials-simulations/04-learning/02-deep-dive|Deep Dive]]에서 물리량별 비교 조건과 실패 처리 기준을 정한다.
- [ ] [[tech/ai/agentic-materials-simulations/05-projects|Projects]]에서 Skills와 Recipes의 효과를 분리하는 실험을 설계한다.
- [ ] [[tech/ai/agentic-materials-simulations/cheatsheet|Cheatsheet]]로 결과 보고 전 누락된 항목을 점검한다.

## When To Use

- 과학 계산 Agent에 어떤 전문지식과 실행 절차를 제공할지 설계할 때
- 한정된 계산 예산으로 신뢰할 수 있는 물성 예측을 몇 건 얻을지 비교할 때

## When Not To Use

- 특정 simulator의 설치 명령이나 검증된 입력 파라미터가 필요할 때
- 모델별 성능 순위나 실제 재료 탐색 캠페인의 비용을 추산할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills Ecosystem]]

## Sources

- [Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202) — 초록 및 서지정보
