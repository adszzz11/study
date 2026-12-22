---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

ASD-STE-100은 영어 기술 문서에 적용하는 Controlled Natural Language(CNL) 표준이다. 학습할 때는 어휘를 다루는 **Dictionary**와 표현 방식을 다루는 **Writing Rules**로 나누어 살펴볼 수 있다. 공식 적용 범위와 세부 조항은 사용할 판본의 원문에서 확인한다.

## Why

- 같은 부품을 여러 이름으로 부르면 독자가 앞뒤 단계에서 동일한 대상을 추적하기 어렵다.
- 조건과 동작이 떨어져 있으면 조건이 현재 단계에만 적용되는지 후속 단계까지 적용되는지 판단하기 어렵다.
- 원문 용어를 일관되게 유지하면 번역 검토에서 표현 차이가 실제 의미 차이인지 판단하기 쉬워진다.

## 특징

| 구성 | 검토할 것 | 적용 질문 |
|---|---|---|
| Dictionary | 허용 어휘, 품사, 의미 | 이 단어를 현재 문맥의 품사와 의미로 쓸 수 있는가? |
| Writing Rules | 문장 구조와 작업 지시 | 작업 대상, 동작, 조건, 순서가 명확히 연결되는가? |
| Technical Names / Technical Verbs | 분야별 명칭과 동작 표현 | 표준의 허용 기준을 충족하는가? 용어집에서 같은 대상으로 관리하는가? |

문장 단위로 수정하고 앞뒤 단계까지 읽으며 검증한다. 문장을 나눌 때 선행 조건이 빠지거나 적용 범위가 달라지면 독자가 다른 작업을 수행할 수 있다.

## Related Notes

- [[tech/devtools/asd-ste-100/README|ASD-STE-100 학습 경로]]

## Sources

- [ASD-STE100 공식 사이트](https://www.asd-ste100.org/)
- 원문에서 확인할 항목은 [[tech/devtools/asd-ste-100/03-references|References]]에 정리했다.
