---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/ai/unlabeled-prompt-optimization/README|학습 경로로 돌아가기]]

## 논문

Sean Paul Bergeron, Evgeny Livshits, Konstantin Berlin. *Unlabeled Prompt Optimization Through Multi-Agent Clustering of Execution Trajectories*. arXiv v1, 2026년 12월 3일. [arXiv](https://arxiv.org/abs/2612.06387)

## 초록에서 확인할 항목

| 항목 | 제공된 초록 정보 |
|---|---|
| 평가 범위 | Classification, generation, agentic tool use에 걸친 6개 benchmark |
| Executor | Claude Haiku 4.5, GPT-5.6 Luna |
| 결과 | State-of-the-art baseline 대비 경쟁력 있는 성능, 검토 단위 수 기준 최대 195배 차이 |
| 상세 수치 | Benchmark별 성능, 검토 단위 수, baseline 이름은 제공된 초록에 명시되지 않음 |
| 구현 세부 | Agent별 clustering 역할, trajectory 표현과 유사도, cluster 구성 및 prompt revision 절차는 제공된 초록에서 확인할 수 없음 |

최대 195배는 검토 단위 수의 최대 비교치다. 전체 작업량을 추산하려면 cluster 해석 시간, clustering 비용, 수정 후 재실행 비용을 각각 측정해야 한다. 이 학습 노트의 mock tool과 묶음 규칙은 방법을 익히기 위한 실습 예시다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
- 동일 논문의 DOI <https://doi.org/10.48550/arXiv.2612.06387>
