---
date: 2026-09-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Todae 디자인 시스템 기반

> **한 줄 정의**: Todae는 네이티브 HTML 기반의 접근성 있는 컴포넌트, headless hooks, DTCG tokens를 제공해 팀이 포크 없이 자체 디자인 시스템을 구축하도록 돕는 UI 기반이다.

## Overview

공통 마크업과 동작은 Components로 조합한다. 기존 마크업을 유지해야 하는 화면에서는 Utilities의 headless hooks로 필요한 동작을 가져온다. 디자인 규칙은 Foundations의 DTCG tokens와 CSS layers에서 살피고, 제품 데이터가 관여하는 흐름은 Recipes를 복사해 앱에서 조정한다. Playground에서는 테마 변경이 여러 컴포넌트에 미치는 영향을 확인할 수 있다.

## Learning Path

- [ ] [[tech/devtools/todae-design-system-d1335b30/01-overview|Overview]] — Foundations, Components, Utilities, Recipes, Tools의 역할을 파악한다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/02-ecosystem|Ecosystem]] — 화면별로 재사용 범위와 팀의 책임을 정한다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/03-references|References]] — 공식 랜딩 페이지에서 확인한 정보와 추가 조사 항목을 살핀다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/04-learning/01-getting-started|시작하기]] — 설정 화면을 조합하고 테마와 키보드 흐름을 확인한다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/04-learning/02-deep-dive|심화 학습]] — Combobox 동작을 비교하고 필터와 테이블을 연결한다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/05-projects|Projects]] — 프로젝트를 하나 골라 완료 기준을 검증한다.
- [ ] [[tech/devtools/todae-design-system-d1335b30/cheatsheet|Cheatsheet]] — 구현 중 필요한 계층과 검증 항목을 빠르게 찾는다.

## When To Use

- 여러 화면에 공통 부품을 적용하면서 팀의 브랜드 스타일을 관리할 때.
- 제품 고유의 마크업에 포커스 이동이나 선택 동작을 일부 재사용해야 할 때.
- 관리 콘솔이나 대화 화면처럼 여러 UI 부품을 연결하는 흐름의 출발점이 필요할 때.

## When Not To Use

- 필요한 UI가 기본 HTML 요소 몇 개로 충분하거나 기존 디자인 시스템이 요구사항을 이미 충족할 때.
- 팀이 복사한 recipe의 제품별 수정과 이후 유지보수를 맡기 어려울 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/astryx-design-system/README|Astryx 디자인 시스템]]

## Sources

- [Todae 한국어 랜딩 페이지](https://todae.omsoo.design/ko)
