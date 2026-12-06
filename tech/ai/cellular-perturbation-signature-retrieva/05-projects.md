---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

## 반응 signature 검색 데모

- **입력** — 합성 query 벡터, scoring 방식, 후보 집계 방식, `k`.
- **출력** — 표적과 화합물의 top-k 목록을 각각 표시한다. 후보마다 점수와 참조 사례 ID를 표시한다. 최고 점수는 해당 사례를, 평균은 집계에 포함한 사례와 각 점수를 보여 준다.
- **완료 기준** — 동일 후보 ID가 한 목록에 한 번만 나타난다. 고정된 예제에서 [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/01-getting-started|시작하기]]의 순위를 재현한다. 동점 처리 규칙이 있어 입력 행 순서를 바꿔도 순위가 유지된다.

```text
query_id | candidate_type | rank | candidate_id | score | contributing_case_ids
```

## 검색 실패 분석 리포트

기준 사례를 한 번 실행한 뒤 한 번에 한 조건만 바꾼다. 각 실행에서 후보 순위, top-k, 정답 포함 여부를 기록한다.

| 합성 조건 | 비교할 결과 |
| --- | --- |
| 유사한 반응을 서로 다른 후보에 연결 | 동점이나 근접한 점수에서 관련 후보가 상위에 남는지 확인한다. |
| 관련 후보를 참조 컬렉션에서 제거 | 해당 후보를 반환할 수 없는 상태를 `미등록`으로 기록한다. |
| 벡터의 한 좌표만 크게 변경 | 같은 설정에서 거리와 순위의 변화량을 확인한다. |
| 관련 후보는 등록되어 있으나 top-k 밖으로 밀림 | `등록·순위 밖`으로 기록하고 해당 후보의 실제 순위를 남긴다. |

- **완료 기준** — 결과 표에서 후보별 미등록 건수와 등록·순위 밖 건수를 따로 집계한다. 질의 단위로 평가할 때는 복수 정답의 일부만 등록된 경우도 볼 수 있도록 관련 후보 수와 등록된 관련 후보 수를 함께 남긴다. 집계식은 [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/02-deep-dive|심화]]를 참고한다.

## Sources

- 데모의 점수 함수 정의. [scikit-learn의 pairwise metrics 문서](https://scikit-learn.org/stable/modules/metrics.html)
