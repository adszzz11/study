---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

```text
과제 입력 + 스킬 이름·설명 → VLM selector → 스킬 이름 → 절차 로드
```

| 지표 또는 실험 | 결과 | 해석 |
|---|---|---|
| 선택 정확도 | 평균 **43%** | 세 VLM과 두 라이브러리의 정답 스킬 이름 선택률 |
| Linear probe | **64~86%** | 이름 출력 직전 hidden state에서 정답을 판별한 비율 |
| Contrastive activation steering | 평균 **+1.6%p** | 해당 추론 개입 후 선택 정확도 변화 |
| 정답이 될 수 없는 후보 제거 | **+13~24%p** | 적용 가능성을 미리 아는 조건에서 선택 정확도 변화 |
| 이름 교환 | 정답 이름을 정답 설명보다 더 자주 추종 | 이름과 설명이 충돌할 때 후보 선택에 사용한 단서 |
| Supervision | 대부분의 설정에서 선택 개선 | Instruction-level probe 정확도는 대체로 안정적 |

## 빠른 평가 체크리스트

- [ ] 같은 과제의 정답 ID와 selector의 출력 이름을 기록했다.
- [ ] Probe 학습용 과제와 평가용 과제를 분리했다.
- [ ] 이름 교환 시 후보 ID와 설명을 고정했다.
- [ ] 후보 제거 시 정답 후보 보존율과 전체 선택 정확도를 함께 기록했다.
- [ ] 선택 정확도 변화는 %p로 표시하고, 절차 실행 성공률이 필요하면 별도로 측정했다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
