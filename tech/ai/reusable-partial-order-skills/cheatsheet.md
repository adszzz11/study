---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS Cheatsheet

| 용어 | 빠른 해석 |
|---|---|
| Action dictionary | 입력 label 집합. Label의 추상화 수준은 분석자가 정한다. |
| Skill 수 | 학습 전에 지정하는 입력 설정 |
| Boundary / assignment | Trace를 연속 구간으로 나누는 위치 / 구간에 배정된 skill |
| Precedence graph | 같은 skill의 여러 실행에서 공유하는 action 선행 제약 |
| Topological order | DAG의 모든 선행 제약을 만족하는 직렬 순서 |
| Output validity | 개별 실행에서 후속 action이 소비할 output의 유효 상태 |
| Skill transition | 구간 사이에서 한 skill이 다른 skill로 이어지는 관계 |
| Semi-Markov DP | 주어진 구조 후보에서 허용되는 구간 분할과 skill 할당의 확률 기여를 정확히 합산 |

```text
제약            A ≺ C, B ≺ C
허용 순서       A, B, C  /  B, A, C
위반 순서       C, A, B
repair 예시     lookup → [만료] → lookup → record
```

- **순서 일반화**는 처음 보는 유효 순서와 제약 위반 순서를 함께 평가한다.
- **실행 비용**은 online token과 library 구축 비용을 따로 측정한다.
- **보고 수치**는 120개 paired synthetic Retail task에서 online token 86.97% 절감이다. Strict task success는 사전 지정 non-inferiority margin을 충족했다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
