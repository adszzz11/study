---
date: 2026-11-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — Proxy audit와 independent review

[[tech/ai/moral-deskilling/README|학습 경로]]

## Proxy audit

추가 돌봄 우선순위를 과거 1년 의료비로 정하고 상위 한 명을 선정하는 가상 규칙을 검토한다.

| 환자 | 시나리오에서 가정한 돌봄 필요 | 지난 1년 의료비 | 점수에 없는 정보 |
|---|---|---|---|
| A | 같은 수준의 질환 관리와 방문 지원이 필요함 | 80만 원 | 이동 제약으로 진료를 미룬 이력이 있음 |
| B | 같은 수준의 질환 관리와 방문 지원이 필요함 | 240만 원 | 정기 진료를 받을 수 있었음 |

1. 의료비 순위와 시나리오에서 가정한 돌봄 필요를 각각 비교한다.
2. A의 순위가 낮아지는 이유를 의료비가 돌봄 필요의 **proxy**라는 가정과 연결해 설명한다.
3. 증상과 기능 상태, 진료 접근 장벽, 본인과 돌봄 제공자의 설명 가운데 추가로 확인할 항목을 적는다. 어떤 정보가 들어오면 순위나 보류 여부를 바꿀지도 정한다.

## Independent review

가상의 조달 사례에서 공급업체 A는 가격과 납기에서 앞선다. 하청업체의 노동 조건 확인서는 누락돼 있다. 학습 진행자는 참가자가 최초 판단을 적을 때까지 AI 추천을 가린다.

1. 결정 기준, 영향을 받는 당사자, 부족한 증거를 검토하고 잠정 판단을 기록한다.
2. AI 추천인 “A 승인 권고”와 그 근거인 가격·납기 점수를 공개한다.
3. 판단을 유지하거나 바꾼 이유를 적는다. 새로 확인한 사실과 추천 문구에서 얻은 인상을 구분한다.
4. 검토 순서의 영향을 비교하려면 동등한 사례를 두 그룹에 균형 있게 배정하고, 한 그룹에는 추천을 먼저 보여준다. 두 그룹에서 누락 정보 발견률과 추가 증거 요청을 같은 기준으로 채점한다.

```text
사례 ID:
영향을 받는 당사자:
추천 공개 전 잠정 판단 및 근거:
추가로 확인할 정보:
AI 추천 및 사용한 지표:
공개 후 판단 및 변경을 뒷받침하는 증거:
```

다음 실습은 [[tech/ai/moral-deskilling/04-learning/02-deep-dive|심화 실습]]에서 이어진다.

## Sources

- [Moral Deskilling: How AI Quietly Weakens the People Who Decide — SmarterArticles](https://smarterarticles.co.uk/moral-deskilling-how-ai-quietly-weakens-the-people-who-decide)
