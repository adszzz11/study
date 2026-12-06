---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

## What

Signature는 교란 뒤 관찰된 반응을 다른 사례와 비교할 수 있게 만든 표현이다. 질의는 단일 반응 사례일 수도 있고, 여러 사례의 대표 표현일 수도 있다. 동일한 질의라도 **표적 검색**은 표적 ID를, **화합물 검색**은 화합물 ID를 순위화한다. 여러 화합물이 관련 반응을 보일 수 있으므로 질의마다 복수의 관련 후보를 정의할 수 있다.

## Why

후보 이름이나 ID를 모를 때도 관찰된 반응을 검색 단서로 쓸 수 있다. 전체 반응 양상이 닮은 사례를 먼저 찾는 목표와 일부 특징을 공유하는 사례를 먼저 찾는 목표는 서로 다른 순위를 만든다. 따라서 평가에 쓰는 관련성 기준은 검색 목표에 맞춰 사전에 정한다.

## 핵심 구성

| 구성 | 역할 | 확인할 점 |
| --- | --- | --- |
| Query | 비교할 반응을 입력한다. | 단일 사례인지 대표 반응인지 기록한다. |
| Signature representation | 질의와 참조 사례를 같은 기준으로 표현한다. | 크기나 일부 특징의 차이가 표현에 보존되는지 확인한다. |
| Reference collection | 참조 사례와 후보 ID를 연결한다. | 후보 포함 여부와 후보별 사례 수를 확인한다. |
| Scoring and ranking | 사례를 점수화하고 후보 ID 단위로 순위를 매긴다. | 후보별 최고 점수와 평균 점수는 서로 다른 관련성을 반영한다. |
| Evaluation | 관련 후보가 상위 결과에 얼마나 나타나는지 확인한다. | 검색 종류별로 정답 집합과 평가 분할을 정의한다. |

후보에 참조 사례가 여러 개 있으면 최고 점수는 단일 사례의 강한 일치에, 평균 점수는 사례 전반의 일치에 무게를 둔다. 반응 유사성에서 얻은 순위는 그 기준 아래에서의 일치 정도를 보여 준다. 표적의 인과적 역할을 판단하려면 독립적인 근거가 필요하다.

이 구조는 제공 요약에 등장하는 검색 주제를 정보 검색 관점에서 설명한 것이다. GeneSpeak-FP의 구현 정보는 [[tech/ai/cellular-perturbation-signature-retrieva/03-references|References]]를 참고한다.

## Sources

- GeneSpeak-FP를 소개한 영상의 00:47 제공 요약. 원본 URL 미제공.
- 벡터 표현 비교의 예. [scikit-learn의 pairwise metrics 문서](https://scikit-learn.org/stable/modules/metrics.html)
