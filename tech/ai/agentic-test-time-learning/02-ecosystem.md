---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Self-correction, RSI, SC2SE 비교

[[tech/ai/agentic-test-time-learning/README|학습 경로로 돌아가기]]

| 접근 | 개선이 일어나는 지점 | 평가에서 확인할 질문 |
|---|---|---|
| 문제별 self-correction | 현재 문제의 초기 풀이를 검증하고 수정한다. | 동일한 solver와 교정 예산에서 경험을 skill로 전달하면 후속 문제의 초기 ACC가 오르는가? |
| 비교 대상 RSI baseline | 저자들이 비교군으로 사용한 반복적 자기개선 접근이다. | baseline의 방법명, 실행 설정과 평균 ACC의 집계 방식을 어떻게 정의했는가? |
| SC2SE | 교정 경험을 solver용 skill로 축적해 후속 문제의 초기 풀이와 추가 교정에 활용한다. | 초기·최종 ACC는 각각 어떻게 달라지며, aggregation 전후 calibration에서 어떤 오류가 줄어드는가? |

## 비교를 읽는 방법

- **후속 풀이의 변화**를 보려면 후속 문제의 초기 답변을 비교한다. 같은 문제에서 추가 교정을 거친 효과는 초기·최종 답변을 짝지어 살핀다.
- **비교 범위**는 저자들이 보고한 same-pool 평가의 평균 ACC다. 초록에는 RSI 방법명과 호출 예산이 제시되지 않으므로 다른 RSI 설정이나 비용 대비 효율까지 일반화하기 어렵다. [arXiv 초록](https://arxiv.org/abs/2612.03069)
- 같은 solver에서 두 효과를 분리하는 실습은 [[tech/ai/agentic-test-time-learning/04-learning/02-deep-dive|Deep Dive]]를 참고한다.

## Sources

- [SC2SE 논문 초록](https://arxiv.org/abs/2612.03069)
