---
date: 2026-11-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem과 감독 방식 비교

[[tech/ai/moral-deskilling/README|학습 경로]]

## 접근별 평가 기준

| 접근 | 주로 다루는 문제 | 확인할 지표나 증거 |
|---|---|---|
| Model fairness audit | 대리변수의 타당도와 집단별 오류 | 필요가 비슷한 집단 사이의 누락률, 결과 격차, 대리변수 변경 전후 차이 |
| Approval-based human-in-the-loop | 승인 절차와 결정 이력 | 승인자와 시점, 기록된 검토 근거, 추가 자료를 요청할 수 있는 화면과 권한 |
| Meaningful human control | 독립적인 판단과 실질적인 개입 | 점수 밖 근거에 대한 접근, 보류 권한, 처리 중단 여부와 후속 조치 |
| Human-only review / deliberate practice | AI 도움 없이 판단하는 역량의 유지 | AI 추천을 가린 동등 난도 표본에서 발견한 이해관계자와 누락 증거, 예외 적용 근거 |
| Appeal and remediation | 결정 이후의 피해 발견과 시정 | 이의제기 접근성, 독립 재검토 배정, 확인된 피해의 시정 완료 여부 |

## 운영 평가

기사가 소개한 2024년 메타분석에서는 사람과 AI의 결합이 둘 중 성과가 더 좋은 쪽을 능가하지 못하는 경우가 많았고, 의사결정 과제에서 결합에 따른 개선이 관찰되지 않았다. 도입 평가에서는 다음 세 항목을 각각 측정한다.

- **결정 성과** — 기준 근거와 일치하는 결정의 비율, 집단별 오류, 알려진 결함 발견률.
- **독립 판단 역량** — AI 출력을 가린 모의 표본에서 이해관계자와 누락 정보를 찾아내는 정도.
- **시정 능력** — 확인된 피해가 실제 중단, 재검토, 시정 완료로 이어지는 비율과 소요 시간.

기사가 소개한 항공의 수동 조작 훈련은 **deliberate practice** 과제를 구성할 때 참고할 수 있는 유추다. 조달이나 의료에서 연습의 효과를 확인하려면 각 업무의 사례와 채점 기준으로 검증한다.

## Sources

- [Moral Deskilling: How AI Quietly Weakens the People Who Decide — SmarterArticles](https://smarterarticles.co.uk/moral-deskilling-how-ai-quietly-weakens-the-people-who-decide)
