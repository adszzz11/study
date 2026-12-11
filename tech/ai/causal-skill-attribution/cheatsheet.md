---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# SACD Cheatsheet

| 알고 싶은 것 | 비교 | 기록할 값 |
|---|---|---|
| Chunk가 행동을 바꾸는가? | 같은 task 조건에서 chunk 포함 vs. 제외 | 행동률 차이, rollout 수 |
| 행동이 성공을 바꾸는가? | 결정 직전 상태를 맞춘 뒤 행동 실행 vs. 생략 | 성공률 차이, 개입과 함께 달라진 조건 |
| Chunk 제거의 총효과는? | 원본 vs. 제거본 | 성공률 차이, task 유형별 결과 |
| Chunk가 서로를 대체하는가? | A+B, A만, B만, 둘 다 제외 | 구성별 성공률과 행동률 |
| 실행 전 예측을 검증할 수 있는가? | 새 task의 예측 확률 vs. 실측 빈도 | 행동·성공의 예측 오차, 후보 순위 |

```text
success_rate = successes / rollouts
delta_pp = 100 * (variant_rate - baseline_rate)
relative_change_pct = 100 * (variant_rate / baseline_rate - 1)
                     # baseline_rate > 0일 때 정의
```

- [ ] Task context, chunk IDs, behavior events, success를 rollout마다 기록했다.
- [ ] 행동은 실제 로그 이벤트로 판정하고 개입 전 실행 상태를 확인했다.
- [ ] Beneficial·harmful·neutral 판정에 task 유형과 skill 구성을 함께 남겼다.
- [ ] Pruning 후보를 동시에 제거한 구성을 재실행했다.
- [ ] 예측은 새 task에서, 진단은 실제 제거 rollout에서 검증했다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
