---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS 시작하기

## 1. 관측 순서에서 DAG 그리기

```text
관측 trace 1   A → B → C
관측 trace 2   B → A → C

후보 DAG       A ─┐
                 ├→ C
               B ─┘
```

두 trace가 후보 DAG의 topological order인지 확인한다. `C, A, B`에서는 `C`가 두 predecessor보다 먼저 나와 제약을 위반한다. 이제 edge를 하나 지우고 관측 trace를 다시 검사한다. 두 관측은 더 적은 제약을 가진 그래프로도 설명할 수 있다.

## 2. 경계를 옮겨 보기

`lookup → check → record → notify`를 `[lookup, check] [record, notify]`와 `[lookup, check, record] [notify]`로 각각 나눈다. 첫 번째 분할에서 `check → record`는 구간 사이에 있고, 두 번째 분할에서는 한 구간 내부의 관측 순서다. 여러 trace를 추가해 두 경계 후보에서 어떤 action 관계가 반복적으로 관측되는지 기록한다.

## 3. Repair를 validity 상태로 기록하기

공통 제약을 `lookup ≺ record`로 두고 다음 가상 실행을 추적한다.

| 이벤트 | 조회 output | 다음 단계 |
|---|---|---|
| 첫 `lookup` | 유효 | 조회 결과를 사용할 수 있다. |
| 결과 만료 | 무효 | 기록에 필요한 최신 조회 결과가 없다. |
| 두 번째 `lookup` | 유효 | 새 조회 결과를 사용할 수 있다. |
| `record` | 유효한 결과 소비 | 기록을 완료한다. |

같은 DAG 아래에서 만료가 없는 trace도 작성한다. 두 실행에 공통인 edge와 각 실행에서 달라지는 validity 상태를 확인한다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
