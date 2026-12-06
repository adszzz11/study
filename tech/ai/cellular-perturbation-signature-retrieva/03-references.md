---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/ai/cellular-perturbation-signature-retrieva/README|학습 경로]]

## 연구 소개의 근거

- 영상 「AI 취업 준비와 연구 논문, Aiffel AI Research Advanced Bootcamp 소개」의 00:47 제공 요약은 **GeneSpeak-FP**를 세포 수준의 교란 반응으로 표적과 화합물을 검색하는 연구로 소개한다.
- 확인 가능한 범위는 연구명과 연구 주제다. 실제 assay, 측정 항목, 입력 형식, 모델과 학습법, 데이터셋, 소프트웨어 스택, 성능 수치는 제공 요약으로 확인할 수 없다.
- [[tech/ai/cellular-perturbation-signature-retrieva/04-learning/01-getting-started|시작하기]]의 코드는 일반적인 직접 유사도 검색을 설명한다. 예제 출력은 합성 벡터와 가상 ID로 계산한 결과다.

## Sources

- 영상 00:47 제공 요약. 원본 URL과 논문 식별자 미제공.
- 정규화된 내적으로 계산하는 cosine similarity. [scikit-learn 문서](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.cosine_similarity.html)
- 벡터 좌표 차이를 반영하는 Euclidean distance. [scikit-learn 문서](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.euclidean_distances.html)
- 지정한 그룹을 학습과 평가에서 분리하는 분할 방식. [scikit-learn의 GroupShuffleSplit 문서](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GroupShuffleSplit.html)
