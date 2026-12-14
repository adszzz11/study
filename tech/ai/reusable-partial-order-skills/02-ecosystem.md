---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS Ecosystem

## 접근 비교

| 접근 | 순서를 다루는 방식 | 선택 기준 | 실험에서 비교한 범위 |
|---|---|---|---|
| RPOS | Skill별 공통 precedence graph와 instance별 output validity를 추적한다. | 여러 유효 순서에서 공통 제약을 찾고 repair를 설명하고 싶을 때 | TaskBench 순서 예측, τ³-Retail library 분석, synthetic Retail executor 평가 |
| Total-order 모델 | 절차를 정해진 순서로 표현한다. 구현에 따라 유효한 다른 순서를 별도 경로로 둔다. | 순서가 고정된 절차를 간결하게 표현할 때 | TaskBench에서 테스트된 모델 대비 RPOS의 미관측 유효 순서 예측이 우세했다. |
| Sequence 모델 | 관측한 action sequence를 바탕으로 다음 action 또는 전체 순서를 모델링한다. | 순서 예측이 주목적일 때. 그래프를 통한 제약 검토 가능성은 모델 설계에 달려 있다. | TaskBench에서 테스트된 모델 대비 RPOS가 우세했다. 모델명과 설정은 초록에 제시되지 않는다. |
| Stepwise agent | 실행 중 각 단계에서 다음 action을 결정한다. | 매 단계 의사결정에 드는 online token을 비교할 때 | 120개 paired synthetic Retail task에서 library 기반 executor의 비용·성공률 비교 기준이었다. |

TaskBench는 coverage를 통제한 순서 예측 실험이다. Retail executor 평가는 같은 task를 각 실행 방식에 적용해 online token과 strict task success를 측정했다. 두 결과를 각각 순서 일반화와 실행 비용의 근거로 읽는다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
