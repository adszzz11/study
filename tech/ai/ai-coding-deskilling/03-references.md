---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# 에세이의 근거와 해석 범위

## 읽기 기준

John McBride가 2026년 12월 29일에 발표한 개인 비평문을 제공된 dossier에 따라 정리했다. 창업 경험은 문제를 발견하는 단서다. 같은 현상이 다른 개발자에게 얼마나 자주 나타나는지는 이 자료만으로 알 수 없다.

| 구분 | 자료가 말하는 것 | 추가로 확인할 것 |
|---|---|---|
| 자기 보고 | 저자는 Go와 Rust 숙련도가 떨어졌다고 느꼈다. | 과거와 현재의 비슷한 과제에서 독립 구현과 오류 수정 결과가 달라졌는가? |
| 비유 | 조립만 하는 목수는 제작 기술을 연습할 기회가 적다. | 실제 개발자가 설계와 실패 분석에 쓰는 시간도 줄었는가? |
| 산업 전망 | Junior 성장 기회가 줄고 전문가에게 부담이 쏠릴 수 있다. | 채용 규모, 멘토링 시간, 리뷰 담당자 분포가 어떻게 변했는가? |
| 운영 전망 | 신뢰성 저하, 보안 누락, 복구 지연이 생길 수 있다. | 배포당 장애 건수, 보안 결함, 복구 시간을 서비스별로 비교했는가? |

## 이 노트에서 추가한 내용

- [[tech/ai/ai-coding-deskilling/01-overview|역량 계층과 Feedback Loop]]는 저자의 경험을 질문으로 바꾼 분석 틀이다.
- [[tech/ai/ai-coding-deskilling/02-ecosystem|Knowledge Debt와 개발 방식 비교]]는 팀의 작업 방식을 검토하기 위한 해석이다.
- [[tech/ai/ai-coding-deskilling/04-learning/01-getting-started|Retry 실습]]과 [[tech/ai/ai-coding-deskilling/05-projects|프로젝트]]는 학습용으로 설계했다. 원문에서 수행한 실험이나 측정 결과가 아니다.

## 반대 증거도 찾기

Agent 사용 후 구현 시간이 줄고 나중에 혼자 낯선 오류까지 해결했다면 그 사례에서는 숙련도 저하를 단정하기 어렵다. 반대로 시간이 늘었더라도 과제 난이도, 언어 친숙도, 최근 연습량이 달라졌다면 원인을 하나로 좁히기 어렵다. 비교할 때는 이 조건을 함께 기록한다.

## Sources

- John McBride, [The great de-skilling of tech workers](https://johncodes.com/archive/2026/12-29-im-angry/) (2026-12-29)
