---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 | 개입 지점 | 관찰된 결과 | 적용 시 확인할 점 |
|---|---|---|---|
| Metadata-only selection | 전체 라이브러리의 이름·설명 | 세 VLM과 두 라이브러리에서 평균 43% | 동일한 과제 집합에서 baseline 확보 |
| Linear probing | 이름 출력 직전 hidden state | 정답 스킬 64~86% 판별 | 분리된 평가 집합에서 내부 정보의 판별 가능성 측정 |
| Contrastive activation steering | 추론 중 hidden state | 선택 정확도 평균 +1.6%p | 같은 과제·후보에서 개입 전후 비교 |
| 후보 제거 | selector에 제시하는 후보군 | 정답이 될 수 없는 후보 제거 시 +13~24%p | 자동 필터에서는 정답 후보 보존율도 측정 |
| 이름 교환 | 정답과 유사 후보의 이름 | 정답 설명보다 정답 이름을 더 자주 따름 | 이름과 설명이 각각 어느 항목에 붙었는지 추적 |
| Token-level / representation-level supervision | 학습 중 출력 토큰 또는 내부 표현 | 대부분의 설정에서 선택 개선. Instruction-level probe 정확도는 대체로 안정적 | 두 방식의 상대적 우위와 설정별 개선폭은 초록에서 확인할 수 없음 |

hidden state에 접근할 수 있으면 probe와 steering을 통해 각각 판별 가능성과 출력 변화를 측정할 수 있다. 출력만 관찰할 수 있는 환경에서는 라이브러리 구성과 metadata를 바꾼 뒤 같은 과제의 선택 변화를 비교한다. 학습을 적용했다면 원래 후보군과 이름 교환 조건을 모두 평가해 선택 정확도와 단서 사용의 변화를 함께 기록한다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
