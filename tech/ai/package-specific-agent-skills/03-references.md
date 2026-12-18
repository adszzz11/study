---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 논문을 읽을 때 확인할 항목

| 항목 | 확인할 질문 |
|---|---|
| Task 구성 | 어떤 package workflow가 평가에 포함되고 task 성공은 어떻게 판정되는가? |
| 데이터 분할 | 수정 feedback을 얻는 task, 버전 선택용 validation, 최종 test가 어떻게 구분되는가? |
| 비교 조건 | No-skill, 단일 prompt, 두 optimizer 조건은 어떤 실행 모델과 task를 공유하는가? |
| 지표 집계 | 성공률과 로드율은 어떤 단위로 평균하며, run당 비용은 어떤 항목을 포함하는가? |
| 일반화 | 모델별 결과와 전체 평균이 얼마나 일치하며 다른 package를 평가했는가? |

이 노트의 실험 수치는 제공된 dossier를 기준으로 정리했다. 미최적화 skill의 정확한 평균 성공률, memory의 독립 효과, 최적화 총비용은 dossier에 제시되지 않았다.

[[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
