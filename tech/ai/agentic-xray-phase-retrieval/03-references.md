---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 논문 읽기

Simonne et al., *Language-model agents trained on expert analyses reconstruct coherent X-ray diffraction data*. arXiv v1, 2026년 12월 21일 제출. 이 노트는 제공된 dossier와 arXiv 초록을 바탕으로 작성했다.

| 확인할 주장 | 초록에서 확인할 대목 |
| --- | --- |
| 문제 설정 | 결정 내부 strain을 나노미터 분해능으로 매핑하며 phase retrieval에 전문가 판단이 필요한 이유 |
| 비교 조건 | ID01의 trained agent와 per-scan decision을 제거한 고정 알고리즘 순서 |
| 재사용 실험 | 새 agent에 절차만 전달한 조건과 전문가 일치도가 평가된 스캔 집합 |
| 비용과 운영 | 두 GPU-hours 수치가 집계된 작업 범위와 beamline 사용자 피드백 |

## 본문을 읽을 때 확인할 질문

- Strained scan과 해결 성공은 어떤 규칙으로 분류했는가?
- `skills`를 어떻게 추출하고 전달했으며 어떤 설정에서 실행했는가?
- 새 agent는 전체 스캔 중 몇 개를 해결했으며, 전문가 결과와의 일치도는 어떻게 계산했는가?
- GPU-hours에는 어떤 단계가 포함되며 각 접근의 하드웨어와 실행 예산은 어떻게 설정했는가?

[[tech/ai/agentic-xray-phase-retrieval/README|학습 경로로 돌아가기]]

## Sources

- Simonne et al., arXiv:2612.35577. https://arxiv.org/abs/2612.35577
