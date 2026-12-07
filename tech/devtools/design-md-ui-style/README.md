---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# DESIGN.md를 활용한 UI 스타일 정의

> **한 줄 정의**: `DESIGN.md`는 UI에 적용할 색상과 스타일을 문서로 명시하고, 화면을 만들거나 검토할 때 기준으로 삼는 방식이다.

## Overview

- **Markdown**에 스타일 값, 각 값의 역할과 적용 조건, 화면과 상태별 예시를 함께 기록한다.
- **화면 시안**으로 저장·취소처럼 함께 놓이는 요소의 우선순위와 오류·비활성 상태의 표현을 검토한다.
- **Design tokens / CSS custom properties**로 여러 화면이 같은 역할의 값을 참조하게 할 수 있다.
- 같은 역할의 요소를 두 화면 이상에서 비교하고, 강조색 변경이 의도한 요소에 반영되는지 확인한다.

## Learning Path

- [ ] [[tech/devtools/design-md-ui-style/01-overview|Overview]] — 값, 역할, 적용 사례의 관계 이해하기
- [ ] [[tech/devtools/design-md-ui-style/02-ecosystem|Ecosystem]] — Markdown, 시안, 구현 값 관리 방식 비교하기
- [ ] [[tech/devtools/design-md-ui-style/03-references|References]] — 영상 사례와 보충 자료 확인하기
- [ ] [[tech/devtools/design-md-ui-style/04-learning/01-getting-started|시작하기]] — 저장 화면의 스타일 규칙 작성하기
- [ ] [[tech/devtools/design-md-ui-style/04-learning/02-deep-dive|Deep Dive]] — 두 번째 화면에 적용하고 변경 범위 추적하기
- [ ] [[tech/devtools/design-md-ui-style/05-projects|Projects]] — 신규 UI, 기존 UI 정리, 코드 연동에 적용하기
- [ ] [[tech/devtools/design-md-ui-style/cheatsheet|Cheatsheet]] — 화면을 검토할 때 점검 항목 참고하기

## When To Use

- 새 화면을 만들 때 어떤 버튼이 `primary-action`인지 팀과 같은 기준으로 판단하고 싶을 때
- 화면마다 달라진 색상이나 상태 표현을 검토하고, 유지해야 할 차이를 설명할 때
- CSS custom property의 변경이 어느 화면과 요소에 영향을 주는지 추적할 때

## When Not To Use

- 탐색 단계에서 레이아웃과 사용자 흐름을 빠르게 비교하는 것이 우선일 때
- 디자인 규칙이 기존 design system에 이미 기록되어 있고, 문서 사본을 따로 관리해야 할 때
- 배포 전에 실제 화면의 대비, 키보드 포커스, 상태 전환을 검증해야 할 때. 이 작업에는 렌더링된 UI와 동작 테스트가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/awsome-design/README|awesome-design-md]] — 공개 `DESIGN.md` 예시 모음

## Sources

- 「Orca가 1위에 오른 주간 GitHub TOP 10」 dossier 요약, `00:24`·`00:29`. 원본 URL은 제공 자료에 없다.
- Google DESIGN.md 공개 문서. https://github.com/google-labs-code/design.md
- MDN CSS custom properties 가이드. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties
