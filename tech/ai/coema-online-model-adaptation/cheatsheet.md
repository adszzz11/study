---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# CoEMA Cheatsheet

[[tech/ai/coema-online-model-adaptation/README|학습 경로로 돌아가기]]

## 상황별 판단표

| 상황 | 적용할 개념 | 먼저 확인할 기록 |
|---|---|---|
| 정답이 여러 업데이트 뒤에 도착 | Temporal Credit Assignment | 예측 ID, 당시 모델 버전, 정답 도착 시각 |
| 특정 결정의 효과가 궁금함 | Counterfactual Attribution | 해당 결정을 생략한 비교 경로 |
| 결과가 구간마다 다름 | Replay-based Validation | 초기 상태, 입력 순서, 평가 표본 |
| 생성한 변화가 비현실적임 | Realism-calibrated Generation | 실제 변화량·속도·지속 시간의 조합 |
| 같은 실패가 반복됨 | Feedback-driven Generation | 실패 조건, 다음에 변형할 변수 |

## 기여도 부호 읽기

높을수록 좋은 정확도 기준으로 **실제 경로 − 생략 경로**를 계산한다.

- 양수면 해당 업데이트가 유리했을 가능성이 있다.
- 0이면 이 표본의 집계 점수에서 차이가 없다.
- 음수면 생략 경로가 더 좋았다. 손실처럼 낮을수록 좋은 지표는 해석이 반대다.

## 검증 체크리스트

- [ ] 예측 당시 알 수 없었던 정답이 정책에 들어가지 않았는가?
- [ ] 원래 경로가 재현되고 두 경로의 평가 ID가 같은가?
- [ ] 후속 행동을 고정했는지 정책을 다시 실행했는지 명시했는가?
- [ ] 누락된 정답이 특정 집단에 집중되는지 확인했는가?
- [ ] 실패 조건을 변형하면서 실제 Drift의 범위를 확인했는가?
- [ ] 환경 생성에 쓰지 않은 사례에서 전이와 비용을 평가했는가?

판단이 애매하면 [[tech/ai/coema-online-model-adaptation/04-learning/02-deep-dive|비교 경로 설계]]를 확인하고 [[tech/ai/coema-online-model-adaptation/05-projects|전이 평가]]로 이어간다.

## Sources

- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872)
