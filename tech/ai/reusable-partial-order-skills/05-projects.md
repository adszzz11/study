---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# RPOS Projects

## 업무 trace에서 skill library 후보 만들기

- 반복되는 주문 조회, 정책 확인, 처리 결과 기록을 일관된 action label로 매핑한다.
- Action dictionary의 추상화 수준과 skill 수를 바꿔 후보 library를 비교한다. 주요 산출물은 skill별 DAG, 근거 trace, skill 간 transition이다.
- 운영 담당자와 함께 필수 정책 순서를 대조한다. 정책상 필요한 edge의 누락과 관측 순서에서 과도하게 추론한 edge를 기록한다.

## Repair를 포함한 executor 비교

- 조회 결과가 실행 중 만료될 수 있는 synthetic 환경을 만든다. 동일한 task와 초기 조건을 library 기반 executor와 stepwise agent에 각각 제공한다.
- 평가 전에 strict task success의 정의와 허용할 non-inferiority margin을 정한다. Task별 성공 여부, online token, 만료에 따른 재조회 횟수를 함께 기록한다.
- Library 구축에 쓴 token과 요청당 online token을 따로 계측한다. 총 token은 `구축 token + 실행별 online token의 합`으로 계산해 반복 사용 횟수별 비용을 비교한다.

## 절차 변경 전후 trace 감사

- 정책 변경 전후 trace에 같은 action dictionary를 적용하고, task 유형과 관측된 순서의 범위를 비교한다.
- 추가되거나 사라진 edge마다 대표 trace와 해당 정책 조항을 정리한다. Task 구성이 달라졌다면 유사한 task끼리 다시 비교하고, 변경된 edge가 실제 의존성 변화인지 검토한다.

[[tech/ai/reusable-partial-order-skills/README|학습 경로로 돌아가기]]

## Sources

- https://arxiv.org/abs/2612.17451
