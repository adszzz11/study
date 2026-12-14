---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Agent Trace에서 학습하는 Reusable Partial-Order Skills

> **한 줄 정의**: Reusable Partial-Order Skills(RPOS)는 action label이 붙은 agent trace에서 skill의 경계와 할당을 추론하고, 여러 실행에 공통으로 적용되는 action 선행 제약을 학습하는 확률 모델이다.

## Overview

`A → B → C`와 `B → A → C`가 관측됐다면, 두 순서는 `A ≺ C`, `B ≺ C`라는 공통 제약으로 설명할 수 있다. RPOS는 이런 제약을 skill별 **precedence graph**로 표현한다. 개별 실행에서 조회 결과가 만료돼 같은 action을 다시 수행하는 경우는 instance별 **output validity**로 다룬다.

- **입력**은 action-labelled trace, 사전에 정한 action dictionary와 skill 수다.
- **학습**에서는 skill boundary, assignment, precedence graph를 함께 추론한다. Semi-Markov dynamic programming으로 각 구조 후보에서 허용되는 분할과 할당의 확률 기여를 합산한다.
- **실행 표현**은 partial-order skill library, skill 간 transition, instance별 output validity로 구성된다.
- **평가**에서는 TaskBench의 미관측 유효 순서 예측이 향상됐다. 별도의 120개 paired synthetic Retail task에서 library 기반 executor는 stepwise agent 대비 online token 사용량을 **86.97% 절감**했고, strict task success의 사전 지정 non-inferiority margin을 충족했다.

## Learning Path

- [ ] [[tech/ai/reusable-partial-order-skills/README|학습 경로]]에서 적용 조건을 확인한다.
- [ ] [[tech/ai/reusable-partial-order-skills/01-overview|Overview]]에서 관측 순서, 공통 제약, 실행 상태를 구분한다.
- [ ] [[tech/ai/reusable-partial-order-skills/02-ecosystem|Ecosystem]]에서 순서 예측 모델과 executor 비교의 평가 조건을 확인한다.
- [ ] [[tech/ai/reusable-partial-order-skills/03-references|References]]에서 평가별 결과와 근거 범위를 확인한다.
- [ ] [[tech/ai/reusable-partial-order-skills/04-learning/01-getting-started|시작하기]]에서 DAG, skill 경계, repair를 손으로 추적한다.
- [ ] [[tech/ai/reusable-partial-order-skills/04-learning/02-deep-dive|심화]]에서 segmentation 합산과 미관측 순서 평가를 실습한다.
- [ ] [[tech/ai/reusable-partial-order-skills/05-projects|Projects]]에서 업무 trace나 synthetic executor에 적용한다.
- [ ] [[tech/ai/reusable-partial-order-skills/cheatsheet|Cheatsheet]]로 모델 구성과 평가 지표를 복습한다.

## When To Use

- 반복 업무의 trace에서 여러 실행 순서가 공유하는 선행 제약을 찾을 때
- retry와 repair가 포함된 trace에서 재실행 이유를 실행별 output validity로 설명할 때
- 반복 실행에 skill library를 재사용하고, 성공률과 요청당 online token을 함께 평가할 때

## When Not To Use

- 업무 순서가 명세로 고정되어 있고 하나의 고정 workflow로 충분할 때
- Action label이 일관되지 않거나, 제한된 순서 관측으로 실제 의존성을 확정해야 할 때
- 외부 시스템의 side effect와 동시 실행 안전성을 보장해야 할 때. DAG가 허용하는 순서는 직렬 실행 순서 후보로 해석한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agentic-design-patterns/README|Agentic Design Patterns]] · workflow, tool use, 상태 및 복구 설계

## Sources

- https://arxiv.org/abs/2612.17451
