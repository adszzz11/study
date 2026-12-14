---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS 심화

## 분할과 할당의 합산 실습

아래 예시는 길이 4의 trace에서 길이 1~2인 segment와 두 skill을 가정한다. `scores[i, j]`는 구간 `[i, j)`를 각 skill에 할당하는 임의 가중치다. 구간 점수를 곱하고 모든 분할·할당에 대해 더하는 교육용 예시이며, 논문 고유의 확률식과 state는 초록에 제시되지 않는다.

```python
from itertools import product
from math import prod

trace = ("A", "B", "C", "D")
n = len(trace)
scores = {
    (i, j): (1 + i, 1 + j - i)
    for i in range(n)
    for j in range(i + 1, min(i + 2, n) + 1)
}

# 모든 절단 위치와 skill 할당을 열거한다.
total = 0
for cuts in product((False, True), repeat=n - 1):
    points = [0] + [i for i, cut in enumerate(cuts, 1) if cut] + [n]
    spans = list(zip(points, points[1:]))
    if any(span not in scores for span in spans):
        continue
    for skills in product(range(2), repeat=len(spans)):
        total += prod(scores[span][skill] for span, skill in zip(spans, skills))

# 마지막 segment의 시작점을 바꾸며 이전 합산 결과를 재사용한다.
dp = [1] + [0] * n
for end in range(1, n + 1):
    for start in range(max(0, end - 2), end):
        dp[end] += dp[start] * sum(scores[start, end])

assert total == dp[n]
print(total)
```

길이를 5~6으로 늘리거나 한 skill의 가중치를 0으로 바꿔 두 값이 여전히 같은지 확인한다. 이 예시의 가중치는 이전 skill에 의존하지 않는다. 이전 skill에 따라 transition 점수가 달라지는 경우에는 DP 상태에 직전 skill 정보를 포함해야 한다.

## 미관측 순서 예측 평가

1. `A ≺ C`, `B ≺ C`인 DAG에서 유효한 순서를 열거하고 `A, B, C`를 학습에 사용한다.
2. `B, A, C`를 미관측 유효 순서로, `C, A, B`를 제약 위반 순서로 평가한다.
3. 학습에서 본 순서, 미관측 유효 순서, 위반 순서의 점수를 각각 기록한다. 더 큰 DAG에서는 여러 holdout을 만들고, 학습 trace가 action 쌍의 상대 순서를 얼마나 다양하게 포함하는지도 기록한다.

이 예시는 유효 순서의 일반화와 제약의 식별을 구분하는 실습이다. 유효 trace 두 개만으로 두 edge의 필요성을 확정하기는 어렵다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
