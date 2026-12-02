---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 원문

- Hanyu Wang, Vaishnav Tadiparthi, Nakul Agarwal, Hossein Nourkhiz Mahjoub, Ehsan Moradi Pari. *From Internal Evidence to Behavioral Commitment in Embodied Skill Selection*. arXiv:2612.00018.
- 초록에서 baseline, linear probe, steering, 라이브러리 개입, supervision 결과를 차례대로 확인할 수 있다.

## 실험을 읽는 순서

1. **평가 단위**를 먼저 확인한다. 평균 선택 정확도 43%는 올바른 스킬 이름을 골랐는지를 나타낸다. 절차 실행 뒤 과제 성공률은 초록에 제시되지 않는다.
2. **비교할 수치의 집계 방식**을 확인한다. 43%는 평균이고 64~86%는 probe 결과의 범위다. 개선폭을 추정하려면 같은 설정과 과제에서 두 결과를 짝지어 확인한다.
3. **개입 시 고정한 조건**을 확인한다. 후보 제거와 이름 교환에서는 과제와 selector를 고정한다. 후보 제거 결과를 배포에 적용하려면 정답 후보 보존율을 별도로 측정한다.
4. **재현에 필요한 조건**을 기록한다. 본문에서 모델·라이브러리별 표, probe 입력과 데이터 분할, steering 위치, supervision 설정을 찾아 실험에 옮긴다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
