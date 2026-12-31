---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# CoEMA가 학습하는 두 가지

[[tech/ai/coema-online-model-adaptation/README|학습 경로로 돌아가기]]

## What

예측 모델은 입력으로부터 답을 낸다. Online Data Agent는 그 모델을 언제, 어떻게 바꿀지 결정한다. CoEMA에서 Adaptation Skills는 변화에 대응하는 의사결정 능력이고, Learning Environments는 그 결정을 연습하고 평가하는 상황이다.

## Why

운영 중 입력 분포나 입력과 정답의 관계가 바뀌면 최초 학습 성능이 유지되지 않을 수 있다. Continuous Monitoring으로 분포와 성능을 추적하고 Drift Detection으로 변화의 징후를 찾는다. 이후 Adaptive Model Update의 결과를 평가하고 다음 전략을 개선하는 과정에서 두 문제가 생긴다.

| 시점 | 관찰한 사건 | 판단할 때 주의할 점 |
|---|---|---|
| T1 | 입력 분포 변화 | 성능 저하 여부는 아직 모른다. |
| T2 | 업데이트 A | 이때 생성한 예측에는 B와 C가 관여할 수 없다. |
| T3 | 업데이트 B | A의 효과와 B의 효과가 겹칠 수 있다. |
| T4 | 업데이트 C | 가장 최근의 결정이다. |
| T5 | 일부 과거 예측의 정답 도착 | 정답을 예측 ID와 모델 버전에 연결해야 한다. |

**Delayed and Sparse Feedback** 때문에 T5의 집계 점수만으로 C에 공을 돌리기 어렵다. 분포가 자연스럽게 회복됐거나 쉬운 사례의 정답만 먼저 왔을 수도 있다. 결과를 과거 결정에 배분하는 문제가 Temporal Credit Assignment다.

**Limited Drift Environments**도 문제다. 급격한 변화만 겪은 에이전트는 작은 변화가 오래 누적될 때 너무 늦게 대응할 수 있다. 처음 접하는 변화에도 통하는 전략을 얻으려면 연습할 상황도 바꿔야 한다.

## 두 루프가 만나는 지점

다음은 초록 요약을 재구성한 개념도다. 화살표는 정보의 흐름을 나타내며 실제 모듈이나 실행 순서는 미확인이다.

```mermaid
flowchart TD
    A[Online Data Agent] --> B[모델 업데이트]
    B --> C[지연되고 희소한 피드백]
    C --> D[Counterfactual Attribution]
    D --> E[Replay-based Validation]
    E --> F[Adaptation Skills]
    F --> A
    F -->|미해결 문제| G[Feedback-driven Generation]
    H[실제 Drift 사례] --> I[Realism-calibrated Generation]
    I --> J[Learning Environments]
    G --> J
    J -->|새로운 연습 상황| A
```

예를 들어 완만한 변화에서 반복적으로 업데이트가 늦었다면, 실제로 관찰한 변화 속도를 기준으로 난이도를 세분화한다. 새 환경에서 더 일찍 대응하는 전략을 시험하고, 그 결정이 유효했는지 다시 검증한다. 이 연결이 Bidirectional Co-Evolution Loop다.

## Sources

- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872)
