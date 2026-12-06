---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

같은 합성 질의로 표적과 화합물의 순위를 따로 만든다. 벡터 좌표와 후보 ID는 임의로 정했다. Python 3 표준 라이브러리만 사용한다.

```python
from collections import defaultdict
from math import dist, hypot
from statistics import mean

query = (1.0, 0.0)
# case_id, target_id, compound_id, signature
references = [
    ("R1", "T1", "C1", (3.0, 0.0)),
    ("R2", "T1", "C2", (0.0, 1.0)),
    ("R3", "T2", "C2", (1.0, 0.2)),
]

def cosine(left, right):
    scale = hypot(*left) * hypot(*right)
    if scale == 0:
        raise ValueError("Cosine similarity requires nonzero vectors")
    return sum(a * b for a, b in zip(left, right, strict=True)) / scale


def rank_candidates(score, candidate_column, aggregate=max, k=2):
    cases_by_candidate = defaultdict(list)
    for row in references:
        cases_by_candidate[row[candidate_column]].append(score(query, row[3]))
    ranked = [
        (candidate, aggregate(scores))
        for candidate, scores in cases_by_candidate.items()
    ]
    return sorted(ranked, key=lambda row: (-row[1], row[0]))[:k]


for name, score in [("cosine", cosine), ("negative distance", lambda a, b: -dist(a, b))]:
    for label, column in [("target", 1), ("compound", 2)]:
        ranked = rank_candidates(score, column)
        print(name, label, [(candidate, round(value, 3)) for candidate, value in ranked])

for label, column in [("target", 1), ("compound", 2)]:
    ranked = rank_candidates(cosine, column, aggregate=mean)
    print("cosine mean", label, [(candidate, round(value, 3)) for candidate, value in ranked])
```

Python 3.10 이상에서 실행한다. 거리에 음수를 붙여 두 점수 모두 큰 값이 상위에 오도록 했다. 동점은 후보 ID의 오름차순으로 정렬한다.

| 점수 및 집계 | 표적 1위 | 화합물 1위 |
| --- | --- | --- |
| Cosine similarity, 최고 | T1 | C1 |
| 음의 Euclidean distance, 최고 | T2 | C2 |
| Cosine similarity, 평균 | T2 | C1 |

- 질의 `(1, 0)`과 사례 R1 `(3, 0)`은 방향이 같다. Cosine similarity는 1이고, Euclidean distance는 2다.
- R1을 `(1, 0)`으로 바꾸고 다시 실행한다. Cosine similarity는 유지되고, 거리는 0이 된다.
- 표적 T1과 화합물 C2에는 각각 참조 사례가 두 개 있다. 출력 목록에서는 후보 ID가 한 번씩 나타난다.

## Sources

- [Cosine similarity 공식](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)
- [Euclidean distance 공식](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.euclidean_distances.html)
