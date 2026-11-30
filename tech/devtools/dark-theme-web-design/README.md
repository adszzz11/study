---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 다크 테마 웹 디자인

> **한 줄 정의**: 다크 테마 웹 디자인은 어두운 배경과 표면 위에서 텍스트, 컨트롤, 상호작용 상태를 읽고 구분할 수 있도록 색상과 시각적 위계를 설계하는 방식이다.

## Overview

영상 「미국 디자이너들이 뽑은 디자이너 TOP 3」의 00:08에 등장하는 어두운 Linear 페이지를 출발점으로 삼는다. 화면 캡처에서 확인되는 것은 전반적인 명도 인상까지다. 실습에서는 페이지와 카드의 경계, 본문과 보조 정보의 읽는 순서, 선택과 키보드 포커스의 구분을 직접 설계하고 검증한다.

- **HTML**로 콘텐츠 구조와 버튼·입력창의 의미를 정의한다.
- **CSS Custom Properties**로 표면, 텍스트, 경계선, 상태 색상을 semantic design token으로 관리한다.
- **CSS 상태 선택자**로 `:hover`와 `:focus-visible`을 구현하고 선택 상태와 함께 확인한다.
- **브라우저 개발자 도구와 키보드 탐색**으로 실제 배경 위의 대비와 상태 표시를 검증한다.

## Learning Path

- [ ] [[tech/devtools/dark-theme-web-design/README#Overview|개요]]에서 실습 목표를 확인한다.
- [ ] [[tech/devtools/dark-theme-web-design/01-overview|Overview]]에서 표면, 콘텐츠, 상호작용, 피드백의 역할을 정리한다.
- [ ] [[tech/devtools/dark-theme-web-design/02-ecosystem|Ecosystem]]에서 단일 테마와 병행 지원의 비용을 비교한다.
- [ ] [[tech/devtools/dark-theme-web-design/03-references|References]]에서 대비와 키보드 포커스 기준을 확인한다.
- [ ] [[tech/devtools/dark-theme-web-design/04-learning/01-getting-started|시작하기]]에서 카드와 메뉴를 만들고 상태 겹침을 재현한다.
- [ ] [[tech/devtools/dark-theme-web-design/04-learning/02-deep-dive|심화]]에서 표면별 대비와 테마 우선순위를 검증한다.
- [ ] [[tech/devtools/dark-theme-web-design/05-projects|Projects]]에서 이슈 목록 또는 라이트·다크 비교 페이지를 구현한다.
- [ ] [[tech/devtools/dark-theme-web-design/cheatsheet|Cheatsheet]]로 구현과 검증을 마무리한다.

## When To Use

- 어두운 시각 정체성이 필요한 사이트에서 여러 표면과 상호작용 상태의 위계를 설계할 때
- 라이트·다크 테마에 같은 컴포넌트를 재사용하고 각 테마의 대비를 관리할 때
- 메뉴, 입력창, 선택된 행이 한 화면에 놓이는 UI의 키보드 사용성을 점검할 때

## When Not To Use

- 제품 요구사항이 밝은 테마로 고정되어 있고 다크 테마를 제공할 필요가 없을 때
- 초기 시안에서 사용자 흐름이나 정보 구조를 먼저 검증해야 할 때
- 테마별 상태와 대비를 검증할 수 없어 기존 테마 유지가 적합할 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/web-design-guidelines/README|Web Design Guidelines]]에서 semantic HTML과 접근성의 기본 원칙을 함께 확인한다.

## Sources

- 제공 dossier의 영상 「미국 디자이너들이 뽑은 디자이너 TOP 3」 00:08 장면 요약. 원본 URL 미제공.
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
