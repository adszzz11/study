---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 출처를 확인할 수 없는 수치의 표시

> **한 줄 정의**: 차트에 표시할 수치의 출처와 조사 조건을 확인할 수 없을 때, 해당 범주에 물음표(`?`) 같은 기호를 두어 근거 확인 상태를 드러내는 방식이다.

## Overview

Claude Skills로 소상공인용 AI 회계 패키지의 출시 검토 자료를 만드는 시연에서 재무·회계 분야의 AI 사용률은 직원 1~4명 기업 5.9%, 직원 250명 이상 기업 20.5%로 표시됐다. 제공된 영상 요약은 5.9%가 기업 규모 기준, 조사 기간, 미국 인구조사국 링크가 담긴 근거 표와 연결됐다고 설명한다. 20.5%의 근거 표 연결 여부와 조사 조건은 요약에서 확인할 수 없다.

두 값을 같은 형식으로 그리면 같은 기준으로 비교할 수 있다는 인상을 준다. 출처를 확보하지 못한 항목은 범주를 유지하고 `?`로 표시해 숫자나 막대 길이로 크기를 전달하지 않는다. 각 값의 원문을 확인한 뒤에는 비교 조건을 점검하고, AI 사용률이 제품 수요나 출시 권고를 어디까지 뒷받침하는지 따로 검토한다.

## Learning Path

- [ ] [[tech/data/unverified-metric-display/01-overview|Overview]] — 사례와 근거 확인 상태를 이해한다.
- [ ] [[tech/data/unverified-metric-display/02-ecosystem|Ecosystem]] — 독자와 배포 목적에 맞는 표시 방식을 고른다.
- [ ] [[tech/data/unverified-metric-display/03-references|References]] — 원문 확보와 대조에 필요한 항목을 확인한다.
- [ ] [[tech/data/unverified-metric-display/04-learning/01-getting-started|시작하기]] — 근거 표를 만들고 별도 예제로 `?`를 표시한다.
- [ ] [[tech/data/unverified-metric-display/04-learning/02-deep-dive|Deep Dive]] — 비교 조건과 보고서 주장의 범위를 점검한다.
- [ ] [[tech/data/unverified-metric-display/05-projects|Projects]] — 출시 검토 슬라이드와 차트 내보내기를 검증한다.
- [ ] [[tech/data/unverified-metric-display/cheatsheet|Cheatsheet]] — 공유 직전에 표기, 집계, 근거를 확인한다.

## When To Use

- 출처를 확보하지 못한 범주도 독자에게 비교 대상으로 보여줘야 할 때
- 검증이 진행 중인 차트에서 근거 상태를 범례와 근거 표로 전달할 때
- 이미지로 발췌될 수 있는 슬라이드에서 숫자가 비어 있는 이유를 함께 보여줘야 할 때

## When Not To Use

- 원문 대조와 비교 조건 확인을 마쳐 수치를 함께 제시할 수 있을 때
- 조사에서 값을 미공개했거나 지표가 해당되지 않아 그 상태를 직접 표시해야 할 때
- 근거를 확보한 수치만 요구하는 보고서에서 제외 항목과 사유를 표로 명시할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Data]]
- [[tech/data/marketing-fundamentals/README|마케팅 기초]] — 사용 현황을 제품 수요 검증으로 이어갈 때 참고한다.

## Sources

- 제공된 영상 요약 — 사례에 사용한 자료. 영상 URL과 화면에 표시된 조사 원문 URL은 제공되지 않았다.
- 미국 인구조사국 Business Trends and Outlook Survey — 조사 자료를 찾는 출발점. 시연된 값의 원문은 별도 확인이 필요하다. https://www.census.gov/programs-surveys/btos.html
- W3C WAI Complex Images — 차트를 내보낼 때 사용할 텍스트 설명 작성 지침. https://www.w3.org/WAI/tutorials/images/complex/
