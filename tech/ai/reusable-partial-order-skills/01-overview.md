---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS Overview

## What

RPOS는 action-labelled trace를 연속 구간으로 나누고 구간별 skill을 추론한다. 같은 skill에 할당된 여러 구간은 하나의 precedence graph를 공유하며, 각 실행은 자기 output validity 상태를 갖는다.

## Why

- **관측 순서와 의존성.** `A → B → C`에서 `B`가 `A`의 output을 소비했는지, agent가 그 순서를 선택했는지는 순서만으로 구분하기 어렵다. 두 action이 모두 `C`보다 앞서야 한다면 `B → A → C`도 허용할 수 있다.
- **반복과 repair.** 조회 결과가 만료돼 같은 조회를 다시 수행하면 trace에 label이 두 번 등장한다. Instance의 validity 상태를 갱신하면 공통 DAG를 유지하면서 재실행을 표현할 수 있다.
- **경계와 구조의 상호 의존성.** 경계를 옮기면 skill 내부에서 관찰되는 action 조합과 순서가 달라진다. 그래프가 달라지면 각 skill이 설명할 수 있는 구간도 달라진다.

## 핵심 구성

| 구성 요소 | 역할 | 해석할 때 볼 점 |
|---|---|---|
| Action dictionary와 skill 수 | 분석자가 사전에 지정한다. | Label을 묶거나 세분화하면 표현 가능한 선행 관계가 달라진다. |
| Segmentation과 assignment | 연속 구간의 경계와 각 구간의 skill을 공동 추론한다. | 구간 경계를 고정하면 그래프 후보가 받는 근거가 달라진다. |
| Precedence graph | Skill별 공통 제약을 DAG로 표현한다. | 여러 topological order의 존재는 실행 순서의 유연성을 뜻한다. 동시 실행 안전성은 별도 검증이 필요하다. |
| Output validity | 각 skill instance에서 action output의 유효성을 추적한다. | 세부 무효화·복구 규칙은 초록에 제시되지 않는다. |
| Semi-Markov dynamic programming | 고정된 구조 후보에서 허용되는 분할·할당을 합산한다. | 정확성의 범위는 후보별 합산이다. 구조 탐색의 전역 최적성과 계산 비용은 초록에서 확인할 수 없다. |

Skill 내부 edge는 한 skill 안에서 지켜야 할 action 순서를 표현한다. Skill 간 transition은 한 구간의 skill 다음에 이어지는 skill을 표현한다. 두 관계는 분석 단위가 다르다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
