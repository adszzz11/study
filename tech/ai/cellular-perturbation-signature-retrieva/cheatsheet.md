---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

```text
query signature → reference comparison → case scoring
                → candidate aggregation → top-k ranking
```

| 항목 | 빠른 확인 |
| --- | --- |
| 관련성 | 전체 패턴 일치 또는 일부 특징 공유 중 검색 목표를 명시한다. |
| Cosine similarity | 내적을 두 벡터의 L2 norm 곱으로 나눈다. 클수록 방향이 유사하다. 영벡터는 별도로 처리한다. |
| Euclidean distance | 좌표별 차이의 제곱합에 제곱근을 취한다. 작을수록 가깝다. |
| 후보 집계 | 후보 ID별로 최고 점수 또는 평균 점수를 계산한 뒤 top-k를 고른다. |
| Hit@k | 상위 k개 중 관련 후보가 하나 이상 있으면 1이다. |
| Recall@k | 상위 k개에 포함된 관련 후보 수를 전체 관련 후보 수로 나눈다. |
| Coverage | 관련 후보가 참조 컬렉션에 있는지 확인한다. |
| Split | 후보 ID의 학습·평가 중복 여부와 질의의 자기 참조 여부를 확인한다. |

## 기술 스택 요약

- 문제 유형은 세포 반응을 질의로 사용하는 **signature-based retrieval**이다.
- 개념 흐름은 질의 표현, 참조 비교, 후보별 점수 집계, top-k ranking으로 이어진다.
- 학습용 구현은 Python 표준 라이브러리, 합성 벡터, cosine similarity 또는 Euclidean distance, Hit@k·Recall@k를 사용한다.
- 영상 요약에서 소개한 연구명은 **GeneSpeak-FP**다. 실제 assay, 모델, 데이터셋, 소프트웨어 스택 및 성능 수치는 자료에서 확인할 수 없다.

## Sources

- GeneSpeak-FP 소개는 영상 00:47 제공 요약에 근거한다. 원본 URL 미제공.
- [Cosine similarity 공식](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html), [Euclidean distance 공식](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.euclidean_distances.html)
