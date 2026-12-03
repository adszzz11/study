---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 무엇이 달라지는가

| 요구 | 먼저 비교할 경로 | 확인할 항목 |
|---|---|---|
| 같은 모델에서 로컬 작업 학습 | Homogeneous fine-tuning | parameter 구조, 학습·통신 비용 |
| 다른 모델에 공통 학습 지식 전달 | Heterogeneous fine-tuning | 신호 의미·형식, 공통 입력 대표성 |
| 지시·응답 형식 조정 | Prompt | 지시 준수율, token 수 |
| 최신 사례·조직별 지식 사용 | Memory | 검색 관련성, 권한, 지연 |
| 반복되는 tool 작업 적용 | Skill | 로드 → 실행 → 작업 완료 |

## 비교군과 기록 항목

높을수록 좋은 품질 지표를 선택하고 같은 client의 held-out 입력과 비교 가능한 예산에서 계산한다.

```text
협업의 추가 효과 = shared_local_score - local_only_score
로컬 적응의 추가 효과 = shared_local_score - shared_only_score
```

- [ ] 공유 산출물과 로컬에 남는 정보, client별 적용 규칙을 적었다.
- [ ] 로드·실행 성공과 client별 작업 품질을 각각 집계했다.
- [ ] 평균, 하위 성능 구간, 기준선 대비 하락 client 비율을 확인했다.
- [ ] 학습 시간·전송량·요청당 token·검색 및 tool 지연·저장량 중 해당 비용을 기록했다.
- [ ] 공유 산출물의 잠재 노출 정보, 접근 주체, 위협 모델과 실제 점검 결과를 기록했다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
