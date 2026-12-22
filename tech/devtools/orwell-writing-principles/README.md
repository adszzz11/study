---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 조지 오웰의 글쓰기 원칙

> **한 줄 정의**: 익숙한 표현과 불필요한 말을 걷어 내고, 독자가 누가 무엇을 했으며 어떤 근거가 있는지 파악할 수 있도록 문장을 고치는 편집 기준이다.

## Overview

George Orwell은 1946년 에세이 *Politics and the English Language*에서 상투적 표현과 모호한 언어가 생각을 흐리고 감추는 방식을 비판하며 글쓰기 규칙 여섯 가지를 제시했다. 이 스터디는 그 규칙을 장애 보고서, Runbook, API 문서의 편집에 적용한다.

편집 전에 문장이 전달해야 할 사건과 근거를 확인한다. 문장을 고친 뒤에는 주체, 조건, 확실성, 수치가 유지됐는지 대조한다.

## Learning Path

- [ ] [[tech/devtools/orwell-writing-principles/01-overview|Overview]]에서 여섯 규칙과 편집 예시를 읽는다.
- [ ] [[tech/devtools/orwell-writing-principles/02-ecosystem|Ecosystem]]에서 Plain Language, Controlled Language, Linter의 쓰임을 비교한다.
- [ ] [[tech/devtools/orwell-writing-principles/03-references|References]]에서 에세이 말미의 규칙을 원문과 대조한다.
- [ ] [[tech/devtools/orwell-writing-principles/04-learning/01-getting-started|시작하기]]에서 사실, 가설, 결정을 표시하고 한 문단을 고친다.
- [ ] [[tech/devtools/orwell-writing-principles/04-learning/02-deep-dive|심화]]에서 실행 조건과 용어가 보존됐는지 검증한다.
- [ ] [[tech/devtools/orwell-writing-principles/05-projects|Projects]]에서 실제 문서 한 절을 골라 독자에게 검증받는다.
- [ ] [[tech/devtools/orwell-writing-principles/cheatsheet|Cheatsheet]]를 문서 리뷰에 적용한다.

## When To Use

- 장애 보고서에서 발생한 사건, 추정 원인, 관찰 결과를 구분할 때.
- Runbook에서 누가 어떤 조건에 무슨 조치를 해야 하는지 명확히 할 때.
- API 문서에서 독자가 용어의 의미와 요청의 효과를 함께 이해해야 할 때.

## When Not To Use

- 문학적 효과를 위해 비유와 리듬을 살려야 할 때.
- API 필드명, 오류 코드, 규격 문구처럼 정확한 표현을 인용해야 할 때.
- 원인이나 행위자가 조사 중이라 문장 수정만으로 빈칸을 채울 수 없을 때. 확인된 사실과 남은 질문을 기록한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/git/README|Git]]으로 Markdown 수정 전후를 비교할 수 있다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
- 여섯 규칙의 문구와 순서를 대조한 에세이 전문. [Computing in Context 전사본](https://github.com/denten-courses/computing-context/blob/master/experiments/3-experiment/orwell.txt)
