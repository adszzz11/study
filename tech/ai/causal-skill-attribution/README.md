---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Agentic Skill Attribution via Causal Graph Discovery

> **한 줄 정의**: Agentic Skill Attribution은 LLM agent에 제공한 skill 문서의 개별 chunk가 어떤 행동을 유도하고, 그 행동이 task 성공에 어떤 영향을 주는지 추정하는 문제다.

## Overview

Skill 문서 전체의 성공률에는 서로 다른 chunk의 효과가 섞인다. Yuzhu Mao와 Liang Zhao의 **Skill Attribution via Causal Discovery (SACD)**는 task context, skill chunk, agent behavior, task success를 heterogeneous graph로 표현한다.

- **입력 및 관측** — Skill chunk를 agent context에 넣고 task context, 행동 trajectory, 성공 여부를 기록한다.
- **학습 데이터** — Skill-level과 behavior-level intervention으로 관찰 rollout의 confounding을 완화한다.
- **모델링** — Differentiable causal discovery로 causal structure와 mechanism을 함께 학습한다.
- **활용** — Post-hoc diagnosis로 수정·pruning 후보를 찾고, pre-hoc prediction으로 실행 전 행동과 결과의 분포를 추정한다.

## Learning Path

- [ ] [[tech/ai/causal-skill-attribution/01-overview|Overview]]에서 문제 정의와 SACD 구조를 읽는다.
- [ ] [[tech/ai/causal-skill-attribution/02-ecosystem|Ecosystem]]에서 상관관계, causal discovery, ablation의 질문을 비교한다.
- [ ] [[tech/ai/causal-skill-attribution/03-references|References]]에서 보고된 수치와 초록에서 확인 가능한 범위를 살핀다.
- [ ] [[tech/ai/causal-skill-attribution/04-learning/01-getting-started|시작하기]]에서 confounding과 두 종류의 개입을 실습한다.
- [ ] [[tech/ai/causal-skill-attribution/04-learning/02-deep-dive|Deep Dive]]에서 chunk 상호작용과 예측 검증을 다룬다.
- [ ] [[tech/ai/causal-skill-attribution/05-projects|Projects]]에서 skill 문서 감사, 경량화, 실행 전 선택을 설계한다.
- [ ] [[tech/ai/causal-skill-attribution/cheatsheet|Cheatsheet]]로 rollout 기록과 결과 해석을 점검한다.

## When To Use

- 반복 실행에서 특정 chunk가 유도하는 검증·재시도 행동과 성공률 변화를 연결하고 싶을 때.
- 행동을 로그에서 일관되게 판정할 수 있고, chunk 제공과 대상 행동을 바꿔 비교할 수 있을 때.
- 여러 skill 후보를 실행하기 전에 성공 확률과 행동 발생 확률을 함께 추정하고 싶을 때.

## When Not To Use

- 성공 여부만 기록되어 행동 경로를 복원하거나 개입할 수 없을 때.
- 한 구성에서 특정 chunk를 제거했을 때의 총효과만 필요하고, chunk ablation으로 그 질문에 답할 수 있을 때.
- 개입이 대상 행동과 함께 다른 도구 권한이나 실행 상태까지 바꾸고, 그 차이를 실험 설계에서 분리하기 어려울 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills Ecosystem]]

## Sources

- https://arxiv.org/abs/2612.15898
