---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 같은 과제에서 selector와 probe 비교하기

1. 단일 정답이 있는 과제에서 출력 이름, 정답 ID, 이름 생성 직전 hidden state를 저장한다. 비교할 모델과 라이브러리 조건마다 layer와 token 위치를 기록한다.
2. 과제 기준으로 데이터를 나눈다. 같은 과제의 변형이 학습 집합과 평가 집합에 함께 들어가지 않게 한다. 학습 집합으로 linear probe를 훈련하고 평가 집합에서만 정답 판별률을 계산한다.
3. 동일 평가 과제에서 selector와 probe의 정오를 교차 집계한다.

| | Probe 정답 | Probe 오답 |
|---|---|---|
| Selector 정답 | 둘 다 정답 | selector만 정답 |
| Selector 오답 | probe만 정답 | 둘 다 오답 |

probe만 맞힌 사례에서 어떤 후보와 혼동했는지 확인한다. 이 분할을 통해 같은 과제에서 정답을 판별할 수 있는 표현이 관찰됐는데도 출력이 어긋난 사례를 찾을 수 있다. Steering을 시험한다면 같은 평가 과제에서 개입 전후의 선택 정확도 차이를 %p로 보고한다.

## 후보 수와 후보 관련성 비교하기

| 조건 | 후보 구성 |
|---|---|
| 전체 | 원래 라이브러리 |
| 관련성 기준 제거 | 해당 과제에서 정답이 될 수 없는 후보를 사전 판단으로 제거 |
| 무작위 제거 | 같은 수의 후보를 무작위로 제거하되 정답은 보존 |

과제별 제거 개수를 맞추고 무작위 조건은 여러 seed로 반복한다. 전체 조건과 무작위 조건을 비교해 후보 수 감소와 연관된 변화를 보고, 후보 수를 맞춘 두 제거 조건을 비교해 어떤 후보를 제거했는지에 따른 차이를 본다. 정답 후보를 항상 남겨 두는 실험과 자동 필터의 배포 평가는 정답 후보 보존 조건이 다르다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
