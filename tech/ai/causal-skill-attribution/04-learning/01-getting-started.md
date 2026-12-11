---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 1. 행동을 로그로 판정한다

간단한 표 합계 검증 task를 만들고, 행 수나 누락값 유무로 난이도를 정한다. 제공한 chunk는 ID로 남긴다. 검증 행동은 agent가 검증하겠다고 서술한 시점 대신 실제 verifier 호출 이벤트로 기록한다. 성공 여부는 별도 채점 함수로 판정한다.

```json
{
  "task_id": "table-007",
  "rollout_id": "run-041",
  "context": {"difficulty": "hard"},
  "chunk_ids": ["verify_total"],
  "behavior_events": ["compute_total", "verify_total"],
  "success": true
}
```

## 2. Confounding을 재현한다

어려운 task에 검증 chunk를 더 자주 제공한 관찰 데이터에서 전체 성공률과 난이도별 성공률을 각각 계산한다. 아래는 방향이 뒤집히는 예시다.

| 난이도 | Chunk 제공 | Chunk 미제공 |
|---|---:|---:|
| 쉬움 | 9/10 (90%) | 72/90 (80%) |
| 어려움 | 36/90 (40%) | 3/10 (30%) |
| 전체 | 45/100 (45%) | 75/100 (75%) |

난이도별 차이는 각각 +10 percentage points지만 전체 차이는 −30 percentage points다. 다음 rollout에서는 각 난이도 안에서 chunk 제공 여부를 무작위 배정하고, 관찰 데이터에서 계산한 차이와 비교한다.

## 3. 두 개입을 실행한다

1. **Skill-level** — 난이도별로 chunk를 제공하거나 제외하고, verifier 호출률과 성공률을 비교한다.
2. **Behavior-level** — 같은 skill 구성과 계산 직후의 동일한 실행 상태에서 검증 단계 실행 여부를 배정한다. 검증 결과에 따라 원래 흐름대로 마무리하도록 하고, 양쪽 성공률을 비교한다.
3. 두 차이와 각 집단의 rollout 수를 기록한다. Chunk가 verifier 호출을 늘리고 verifier 실행이 성공률을 올리면 `chunk → 검증 → 성공`을 경로 가설로 둔다. 검증 강제가 실행 예산이나 도구 접근 권한까지 바꿨는지 확인한다.

[[tech/ai/causal-skill-attribution/README|학습 경로]]

## Sources

- https://arxiv.org/abs/2612.15898
