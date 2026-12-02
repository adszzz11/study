---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## Skill metadata 회귀 평가

유사한 스킬 쌍과 혼동이 잦은 과제를 모아 metadata 변경 전후를 동일한 과제·모델·후보 순서에서 실행한다. 정답률과 정답 ID별 오선택 ID를 기록한다. 이름 교환 조건을 추가해 전체 정답률이 비슷한 두 버전도 이름 추종률과 설명 추종률로 비교한다.

**산출물** — 변경 버전별 정확도, 혼동 쌍 표, 이름 교환 결과

## 후보 필터가 있는 selector

관측 가능한 과제 조건을 사용해 스킬 후보를 좁히고 전체 라이브러리 baseline과 비교한다. 예를 들어 해당 장면에 선반이 없으면 선반에 배치하는 스킬을 후보에서 제외하는 규칙을 평가할 수 있다. 조건을 판별할 수 없는 경우에는 후보를 유지하는 정책을 테스트한다.

| 지표 | 계산 |
|---|---|
| 정답 후보 보존율 | 정답이 후보군에 남은 과제 수 ÷ 전체 과제 수 |
| 보존 조건부 정확도 | 정답 선택 수 ÷ 정답이 후보군에 남은 과제 수 |
| 전체 선택 정확도 | 정답 선택 수 ÷ 전체 과제 수 |

**산출물** — baseline 대비 전체 정확도, 필터가 정답을 제거한 사례, 정답이 남아 있어도 selector가 틀린 사례

## Metadata 사용을 점검하는 supervision 실험

동일한 평가 과제와 라이브러리로 학습 전·후를 비교한다. Token-level supervision은 정답 스킬 이름의 출력 토큰에, representation-level supervision은 내부 표현에 학습 신호를 준다. 선택 정확도, instruction-level probe 정확도, 이름 교환 시 설명 추종률을 함께 측정한다. 학습 후 정답으로 바뀐 과제에서 설명 추종도 함께 바뀌었는지 짝지어 분석한다.

**산출물** — 학습 설정별 지표, 과제별 선택 변화, 이름 교환 결과

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
