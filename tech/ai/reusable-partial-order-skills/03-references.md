---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS References

Dongqing Li 외, *Learning Reusable Partial-Order Skills from Agent Traces*, arXiv:2612.17451.

## 초록의 평가 결과

| 평가 | 저자가 보고한 결과 | 해석 범위 |
|---|---|---|
| Synthetic 구조 복원·예측 | 완료된 실행에서 두 지표가 개선됐다. | 미완료 실행 수와 원인, 개선 폭은 초록에 제시되지 않는다. |
| Coverage-controlled TaskBench | 미관측 유효 순서를 테스트된 total-order와 sequence 모델보다 잘 예측했다. | 비교 범위는 해당 시뮬레이션과 테스트된 모델이다. |
| τ³-Retail | 학습된 library에서 skill 내부의 선행 관계와 skill 간 transition을 확인했다. | 두 구조는 각각 action의 순서와 skill 구간 사이의 이동을 보여준다. |
| Paired synthetic Retail executor | 120개 task에서 online token 사용량을 86.97% 절감했고, strict task success의 사전 지정 non-inferiority margin을 충족했다. | 실험에서 허용한 성공률 하락 범위가 기준이다. 절대 성공률, margin 수치, 사전에 구성한 library의 구축 비용은 초록에 제시되지 않는다. |

실험 조건과 결과는 제공된 dossier의 초록 요약을 바탕으로 정리했다. 전체 비용 절감률을 계산하려면 library 구축 비용과 반복 사용 횟수가 추가로 필요하다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
