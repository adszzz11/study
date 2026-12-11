---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# SACD References

**Yuzhu Mao, Liang Zhao**, *Agentic Skill Attribution via Causal Graph Discovery* (arXiv:2612.15898).

## 보고된 결과

| 항목 | 제공된 초록 정보 | 추가 확인 항목 |
|---|---|---|
| Harmful chunk 제거 | 여러 benchmark에서 성공률이 평균 **20.3% 개선**됐다. | 상대 개선율인지 percentage-point 증가인지, benchmark별 기준선과 결과가 무엇인지 |
| Neutral chunk pruning | Skill 텍스트가 **31.5% 압축**됐고 성능 손실은 미미했다. | 길이 단위와 성능 손실의 실제 크기, task 유형별 성능 |
| Pre-hoc prediction | 행동과 결과 예측에서 correlation-based 및 standard causal discovery baseline을 일관되게 앞섰다. | Benchmark별 차이, 예측 metric과 baseline 설정, 데이터 분할 |

## 방법을 재현할 때 확인할 항목

- Skill-level·behavior-level intervention의 프로토콜, 각각의 기여도와 개입 비용.
- Differentiable causal discovery의 objective, 구조 제약과 graph 정확도 평가.
- Agent runtime, 라이브러리, benchmark 이름과 세부 실행 설정.

이 노트는 제공된 dossier의 초록 요약을 근거로 한다. 실습 노트의 설정과 수치는 학습용 예시다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
