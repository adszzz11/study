---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Calm Design & Craft — 배경과 조작 요소의 시각적 위계

> **한 줄 정의**: Calm Design & Craft는 콘텐츠의 분위기를 살리면서도 사용자가 필요한 정보와 조작 요소를 쉽게 찾도록 시각적 위계와 인터랙션의 세부를 다듬는 UI 설계 관점이다.

## Overview

「2027 UI/UX 트렌드 미리보기」의 Calm Design & Craft 구간(00:32, 00:37)에는 컬러 카드 위에 반투명 음악 재생 바와 탐색 메뉴가 나온다. 이 화면을 출발점으로 카드의 색이 바뀔 때도 재생 상태와 현재 탐색 위치를 알아볼 수 있는지 살펴본다. 제공된 영상 요약은 화면 구성을 설명하며, 가독성과 사용성은 실습에서 검증한다.

- **HTML / CSS**로 컬러 카드, surface, controls를 구성한다.
- **CSS custom properties**로 surface 색과 불투명도, 전경 색을 조절한다.
- **JavaScript**로 재생·탐색 상태를 전환하고 화면 표시와 접근 가능한 이름을 동기화한다.
- **브라우저 개발자 도구와 키보드**로 합성 대비, focus 가시성, 조작 순서를 확인한다.

## Learning Path

- [ ] [[tech/devtools/calm-design-craft/01-overview|Overview]]에서 Content → Surface → Controls 구조를 이해한다.
- [ ] [[tech/devtools/calm-design-craft/02-ecosystem|Ecosystem]]에서 영상의 네 주제와 구현 대안 세 가지를 비교한다.
- [ ] [[tech/devtools/calm-design-craft/03-references|References]]에서 영상 요약과 실습에 적용할 기준을 확인한다.
- [ ] [[tech/devtools/calm-design-craft/04-learning/01-getting-started|시작하기]]에서 반투명 surface와 상태 전환을 재현한다.
- [ ] [[tech/devtools/calm-design-craft/04-learning/02-deep-dive|심화 실습]]에서 합성 대비와 과업 수행을 비교한다.
- [ ] [[tech/devtools/calm-design-craft/05-projects|Projects]]에서 음악 탐색과 component 검증을 실습한다.
- [ ] [[tech/devtools/calm-design-craft/cheatsheet|Cheatsheet]]로 배경·대비·상태·focus를 점검한다.

## When To Use

- 앨범 아트나 컬러 카드가 화면의 분위기를 만들고, 재생·탐색 controls가 같은 화면에 있어야 할 때.
- 여러 카드에 같은 component를 재사용하며 밝기와 채도가 바뀌어도 조작 상태의 식별성을 유지해야 할 때.

## When Not To Use

- 배경 변화가 커서 허용할 카드 범위에서 필요한 대비를 유지하기 어려우면 불투명 overlay를 검토한다.
- 좁은 화면에서 overlay가 카드의 핵심 정보나 키보드 focus를 가리면 카드 밖 고정 영역을 검토한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/web-design-guidelines/README|Web Design Guidelines]]

## Sources

- 「2027 UI/UX 트렌드 미리보기」, 00:32 및 00:37. 제공된 dossier에 원본 URL 없음.
- W3C의 텍스트 및 비텍스트 대비 기준. <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html> · <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
