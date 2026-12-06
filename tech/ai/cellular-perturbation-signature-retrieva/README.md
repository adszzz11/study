---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 세포 교란 반응 시그니처 기반 표적·화합물 검색

> **한 줄 정의**: 세포에 가해진 교란 이후의 반응을 비교 가능한 signature로 표현하고, 질의 반응과 관련된 표적 또는 화합물 후보를 검색하는 접근이다.

## Overview

관찰된 반응을 query signature로 표현하고, 후보 ID가 붙은 참조 사례와 비교한다. 사례별 점수를 후보별로 집계한 뒤 표적과 화합물의 top-k 목록을 각각 만든다. 두 목록은 후보 집합과 관련성 기준이 다르므로 따로 평가한다.

제공된 영상 요약은 00:47에 **GeneSpeak-FP**를 이 주제를 다루는 연구로 소개한다. 실습은 임의 숫자와 가상 ID를 사용해 검색 원리를 설명한다. 영상 요약에서 확인되는 연구 범위는 [[tech/ai/cellular-perturbation-signature-retrieva/03-references|References]]에 정리했다.

## Learning Path

- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/01-overview|Overview]]에서 query, 사례, 후보의 관계를 이해한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/02-ecosystem|Ecosystem]]에서 메타데이터 조회, 분류, 직접 유사도 검색을 비교한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/03-references|References]]에서 영상 요약의 근거 범위와 실습 참고 자료를 확인한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/01-getting-started|시작하기]]에서 동일 질의로 두 종류의 후보 순위를 계산한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/02-deep-dive|심화]]에서 집계 방식, Hit@k·Recall@k, 데이터 분할을 비교한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/05-projects|Projects]]에서 검색 데모와 실패 분석 리포트를 설계한다.
- [ ] [[tech/ai/cellular-perturbation-signature-retrieva/cheatsheet|Cheatsheet]]에서 계산식과 점검 항목을 빠르게 찾는다.

## When To Use

- 알려진 식별자 없이 관찰된 반응에서 후보 탐색을 시작할 때
- 질의와 비교할 수 있는 참조 사례가 있고 관련성의 기준을 정의할 수 있을 때
- 후속 검토에 사용할 복수의 후보와 순위의 근거가 필요할 때

## When Not To Use

- 정확한 ID나 이름을 이미 알고 있으며 해당 항목의 기록만 확인하면 될 때
- 질의와 비교할 표현이 없거나 관심 후보가 참조 컬렉션에 포함되지 않을 때
- 순위만으로 표적의 인과적 역할이나 화합물의 작용 기전을 확정해야 할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/langchain-crewai/04-learning/03-rag|RAG]] — 표현을 비교해 질의에 관련된 항목을 검색하는 구조를 비교해 볼 수 있다.

## Sources

- 「AI 취업 준비와 연구 논문, Aiffel AI Research Advanced Bootcamp 소개」 00:47 제공 요약. 원본 URL은 제공 자료에서 확인할 수 없다.
- 직접 유사도 실습 참고 자료. [scikit-learn의 cosine similarity 문서](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html), [Euclidean distance 문서](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.euclidean_distances.html)
