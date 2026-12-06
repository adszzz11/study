---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

제공된 요약에 이름이 나온 연구는 GeneSpeak-FP다. 아래 표는 반응을 검색 단서로 쓰는 문제를 기준으로 접근법을 비교한다.

| 접근 | 질의 및 기준 | 적합한 문제 | 주요 한계 |
| --- | --- | --- | --- |
| 반응 signature 기반 검색 | 반응 표현을 입력해 표적·화합물 관련도를 계산한다. | 반응을 출발점으로 관련 후보를 탐색할 때 | 참조 범위와 관련성 정의에 따라 순위가 달라진다. |
| 메타데이터 검색 | ID, 이름, 주석으로 조회한다. | 알려진 항목의 기록을 확인할 때 | 주석에 없는 반응 유사성을 직접 비교하기 어렵다. |
| 고정 클래스 분류 | 반응을 입력받아 미리 정한 클래스별 점수를 낸다. | 예측 후보 집합이 고정되어 있을 때 | 후보가 바뀌면 출력 공간과 평가 설정을 다시 검토한다. |
| 직접 유사도 검색 | signature 사이의 유사도나 거리를 계산한다. | 표현과 점수 함수의 영향을 확인할 때 | 표현에 빠진 특징은 점수 함수만 바꿔 복구하기 어렵다. |

직접 유사도 검색은 signature 기반 검색의 baseline으로 쓸 수 있다. 이후 다른 표현이나 scoring 방법을 비교할 때는 질의, 참조 후보, 관련 후보 정의와 (k)를 고정한다. 같은 표현으로 cosine similarity와 Euclidean distance를 비교하는 예제는 [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/01-getting-started|시작하기]]에 있다.

## Sources

- 연구 소개 범위는 영상 00:47 제공 요약에 근거한다. 원본 URL 미제공.
- 직접 유사도 검색에 사용하는 점수 함수. [scikit-learn의 pairwise metrics 문서](https://scikit-learn.org/stable/modules/metrics.html)
