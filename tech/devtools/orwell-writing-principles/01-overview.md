---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/orwell-writing-principles/README|조지 오웰의 글쓰기 원칙]]

## What

George Orwell은 *Politics and the English Language*에서 정치적 언어의 상투성과 모호함을 다룬다. 에세이 말미의 여섯 규칙은 표현을 고를 때 적용할 수 있는 기준이다. 아래 규칙은 원문 순서에 따른 한국어 요약이며, 예시는 기술 문서에 적용한 것이다.

## Why

“대응이 적절히 이루어졌다”에는 대응이 있었다는 사실과 적절했다는 평가가 섞여 있다. “운영팀은 오류율이 기준을 넘자 배포를 되돌렸다”는 주체, 발동 조건, 행동을 드러낸다. 대응을 평가하려면 복구 시간이나 오류율 변화도 확인해야 한다.

## 핵심 특징

| 순서 | 원칙 | 기술 문서에서의 적용 |
| --- | --- | --- |
| 1 | 인쇄물에서 익숙하게 접하는 비유와 직유, 그 밖의 수사적 표현을 피한다. | “병목을 해소했다”에서 실제 변경이 중요하면 “요청마다 하던 조회를 배치당 한 번 수행하도록 바꿨다”로 쓴다. |
| 2 | 짧은 단어로 뜻을 전할 수 있으면 짧은 단어를 쓴다. | “구성 변경을 수행한다”를 “설정을 바꾼다”로 쓴다. 중지, 종료, 삭제는 각각의 동작에 맞춰 고른다. |
| 3 | 뺄 수 있는 단어는 뺀다. | “현재 시점에서 재시도가 가능하다”를 “지금 재시도할 수 있다”로 쓴다. 시간, 범위, 예외, 확실성을 바꾸는 말은 남긴다. |
| 4 | 능동태를 쓸 수 있으면 능동태를 쓴다. | 주체를 확인했다면 “운영팀이 배포를 취소했다”로 쓴다. 모르면 확인된 사건과 조사 중인 정보를 적는다. |
| 5 | 일상 영어로 같은 뜻을 전할 수 있으면 외국어 표현, 과학 용어, jargon을 피한다. | 한국어 기술 문서에서는 일상어로 뜻을 설명한다. `idempotency key`처럼 API 계약에 쓰이는 용어는 유지하고 효과를 첫 등장에 설명한다. |
| 6 | 앞선 규칙을 따르다가 표현이 심하게 어색해지면 규칙을 어긴다. | “백업에 실패했거나 복원 검증을 통과하지 못한 경우에는 배포하지 않는다”처럼 판단 기준이 분명한 조건문을 유지한다. |

“캐시 만료가 지연의 원인일 수 있다”에서 “일 수 있다”를 빼면 가설이 확정된 원인으로 바뀐다. 수정 전후에 독자가 같은 판단을 내릴 수 있는지 확인한다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/) · [전문 전사본](https://github.com/denten-courses/computing-context/blob/master/experiments/3-experiment/orwell.txt)
