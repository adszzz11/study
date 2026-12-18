---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 공개 통계의 기업 규모별 시각화

> **한 줄 정의**: 기업 규모별 공개 통계를 같은 기준으로 비교하고, 각 수치에서 지표 정의·조사 기간·원출처를 확인할 수 있게 설계하는 시각화다.

## Overview

소상공인용 AI 회계 패키지의 출시 검토 영상에서 재무·회계 분야의 AI 사용률은 직원 1~4명 기업 **5.9%**, 직원 250명 이상 기업 **20.5%**로 표시된다. 표시값 차이는 **14.6%p**다. 중간 구간의 값이 없어 규모 전반의 추세는 판단하기 어렵다.

영상은 Claude Skills로 발표 자료를 생성하고, 5.9%를 기업 규모 기준·조사 기간·출처 링크가 담긴 근거 표와 연결한다. 실습에서는 같은 레코드로 범주형 막대 차트와 근거 표를 구성하고, 원자료를 확인하기 전까지 표시값의 해석 범위를 기록한다.

## Learning Path

- [ ] [[tech/data/firm-size-statistics-visualization/README|학습 경로]]에서 사례와 활용 범위를 파악한다.
- [ ] [[tech/data/firm-size-statistics-visualization/01-overview|Overview]]에서 비교 기준과 차트·근거 표 연결을 익힌다.
- [ ] [[tech/data/firm-size-statistics-visualization/02-ecosystem|Ecosystem]]에서 발표 자료·보고서·대시보드의 용도를 비교한다.
- [ ] [[tech/data/firm-size-statistics-visualization/03-references|References]]에서 원자료 확인 항목을 정리한다.
- [ ] [[tech/data/firm-size-statistics-visualization/04-learning/01-getting-started|시작하기]]에서 두 표시값을 CSV에 옮기고 차이를 계산한다.
- [ ] [[tech/data/firm-size-statistics-visualization/04-learning/02-deep-dive|심화 학습]]에서 결측과 비교 조건을 검증한다.
- [ ] [[tech/data/firm-size-statistics-visualization/05-projects|Projects]]에서 출시 검토 슬라이드와 재사용 템플릿을 설계한다.
- [ ] [[tech/data/firm-size-statistics-visualization/cheatsheet|Cheatsheet]]로 차트와 근거 표를 점검한다.

## When To Use

- 조사 기준을 대조할 수 있는 규모별 사용률을 발표나 보고서에서 비교할 때
- 독자가 개별 수치의 지표 정의와 조사 기간을 원자료까지 따라가야 할 때

## When Not To Use

- 두 끝 구간의 값으로 전체 규모의 단조 증가나 규모의 인과 효과를 판단할 때
- 사용률만으로 목표 고객의 구매 의향, 지불 의사 또는 출시 타당성을 판단할 때
- 지표 정의, 조사 기간, 모집단 또는 분모가 서로 다른 비율을 같은 기준의 통계로 비교할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Data]]
- [[tech/data/marketing-fundamentals/README|마케팅 기초]] · 목표 고객 정의와 시장 가설 검증

## Sources

- 사례의 표시값과 시연 내용은 제공된 dossier의 영상 요약을 따른다. 영상 URL과 수치가 실린 원본 통계표 URL은 제공 자료에서 확인할 수 없다.
- 미국 인구조사국 공개 통계 탐색용 공식 페이지. https://www.census.gov/data.html
- Anthropic의 Claude Skills 기능 설명. https://support.claude.com/en/articles/12512176-what-are-skills
