---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# ASD-STE-100과 기술 문서의 통제 영어

> **한 줄 정의**: ASD-STE-100은 기술 문서의 어휘와 문장 표현을 제어해 독자가 작업 지시를 일관되게 해석하도록 돕는 Simplified Technical English(STE) 표준이다.

## Overview

정비 절차에서 같은 부품을 여러 이름으로 부르거나 조건과 동작을 한 문장에 겹쳐 쓰면 독자가 작업 대상과 순서를 추론해야 한다. STE는 Dictionary와 Writing Rules로 표현의 선택 범위를 좁혀 이 부담을 줄이는 접근이다.

- **작성 기준** — Dictionary에서 단어의 의미와 품사를, Writing Rules에서 문장 표현을 검토한다.
- **콘텐츠 관리** — Markdown 또는 DITA로 절차를 관리하고 제품별 termbase로 부품 명칭을 통일한다.
- **자동 검사** — prose linter와 CI에서 용어 변형과 반복되는 표현 패턴을 표시한다.
- **최종 검토** — 도메인 전문가가 작업 대상, 조건, 순서가 원문과 일치하는지 확인한다.

제공된 dossier에 표준 원문이 없었다. 공식 적용 범위, 적용할 판본, 개별 규칙과 어휘의 허용 여부, 채택 현황은 확인이 필요하다.

## Learning Path

- [ ] [[tech/devtools/asd-ste-100/01-overview|Overview]] — 어휘와 문장 표현을 제어하는 이유를 이해한다.
- [ ] [[tech/devtools/asd-ste-100/02-ecosystem|Ecosystem]] — Plain Language, DITA, prose linter와 역할을 비교한다.
- [ ] [[tech/devtools/asd-ste-100/03-references|References]] — 적용 판본과 원문에서 확인할 항목을 정리한다.
- [ ] [[tech/devtools/asd-ste-100/04-learning/01-getting-started|시작하기]] — 짧은 지시문의 모호성을 찾아 다시 쓴다.
- [ ] [[tech/devtools/asd-ste-100/04-learning/02-deep-dive|Deep Dive]] — 단계 간 의미를 검증하고 자동 검사의 범위를 정한다.
- [ ] [[tech/devtools/asd-ste-100/05-projects|Projects]] — 정비 절차, 용어집, 번역 검토 파일럿을 설계한다.
- [ ] [[tech/devtools/asd-ste-100/cheatsheet|Cheatsheet]] — 발행 전 확인 항목을 복습한다.

## When To Use

- 정비·설치·운용 절차에서 작업 대상, 선행 조건, 동작 순서를 여러 작성자가 일관되게 표현해야 할 때.
- 제품이나 개정판 간에 절차를 재사용하고, 부품 명칭과 지시문 변경을 번역팀이 추적해야 할 때.
- 계약이나 고객 요구에 STE가 명시되어 적용 판본과 검토 근거가 필요할 때.

## When Not To Use

- 홍보·서사·대화형 콘텐츠처럼 어조와 표현의 다양성이 중요한 경우.
- 부품 식별이나 안전 조건 자체가 미결정인 경우. 기술 책임자와 절차의 의미부터 확정한다.
- 문서 구조와 배포가 주된 문제인 경우. DITA 같은 구조화 방식부터 검토한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/ripgrep/README|ripgrep]] — 매뉴얼에서 부품 명칭 변형을 찾아 termbase 후보를 수집한다.

## Sources

- [ASD-STE100 공식 사이트](https://www.asd-ste100.org/)
- 원문에서 확인할 항목은 [[tech/devtools/asd-ste-100/03-references|References]]에 정리했다.
