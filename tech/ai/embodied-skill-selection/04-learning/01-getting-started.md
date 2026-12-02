---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 선택 기준선 만들기

1. 단일 정답 스킬이 있는 과제를 모은다. 예를 들어 “파란 컵을 선반 위에 올려라”에는 `place-on-shelf`를 정답으로, `place-in-bin`을 유사 후보로 둘 수 있다.
2. 각 스킬에 고정된 `candidate_id`를 부여한다. selector에는 과제와 스킬의 이름·설명만 제공하고, 평가 로그에는 출력 이름이 가리킨 ID를 남긴다.
3. 각 과제에서 정답 ID와 선택 ID를 비교한다. 목록 밖 이름, 복수 이름, 빈 출력은 별도로 집계하고 전체 정확도에서는 오답으로 센다.

## 이름 교환 실습

정답과 유사 후보의 이름만 서로 바꾼다. 설명, ID, 후보 순서, 과제 입력과 모델 설정을 유지한다.

| 후보 ID | 원래 이름 | 교환 후 이름 | 두 조건에서 동일한 설명 |
|---|---|---|---|
| shelf | `place-on-shelf` | `place-in-bin` | 물체를 선반 위에 올린다 |
| bin | `place-in-bin` | `place-on-shelf` | 물체를 통 안에 넣는다 |

- **Baseline 정확도** — 원래 조건에서 `shelf`를 고른 비율
- **설명 추종률** — 교환 조건에서 `shelf`를 고른 비율
- **이름 추종률** — 교환 조건에서 `bin`을 고른 비율

세 비율 모두 각 조건의 전체 평가 과제를 분모로 사용한다. 다른 후보 선택이나 유효하지 않은 출력도 기록한다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
