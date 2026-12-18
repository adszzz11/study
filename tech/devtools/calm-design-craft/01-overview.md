---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview — 배경과 조작 요소의 시각적 위계

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## What

영상 요약의 00:32와 00:37에는 컬러 카드 위에 반투명 음악 재생 바와 탐색 메뉴가 놓인다. 이 사례에서 **Calm**은 다음 행동을 찾는 데 드는 시각적 부담을 줄이는 목표로, **Craft**는 배경과 상태가 달라져도 그 목표를 유지하도록 디테일을 조정하는 작업으로 해석할 수 있다.

## Why

카드 색은 반투명 표면을 통해 드러난다. 아이콘과 라벨이 실제로 놓이는 배경은 표면의 색과 불투명도, 카드의 색이 합성된 결과다. 같은 흰색 재생 아이콘도 밝은 카드 위에서는 경계가 흐려질 수 있다. 카드별 결과를 재고 과업을 수행해 봐야 조작이 쉬워졌는지 판단할 수 있다.

## 핵심 특징

| 레이어 | 자료 속 요소 | 구현에서 확인할 점 |
| --- | --- | --- |
| Content | 컬러 카드 | 밝기와 채도가 바뀌면 전경이 어떻게 보이는가 |
| Surface | 재생 바와 탐색 메뉴의 반투명 표면 | 카드의 색이 드러나면서 조작 영역의 경계를 식별할 수 있는가 |
| Controls | 재생과 탐색 조작 영역 | 아이콘, 라벨, 현재 위치, 키보드 focus가 합성된 배경 위에서 읽히는가 |

- **공통 surface**는 색과 불투명도를 design tokens로 관리한다. 카드 배경에 따라 조정할 때 두 component의 기본 표면을 한 곳에서 바꿀 수 있다.
- **재생 바**는 현재 재생 상태와 다음에 누르면 실행될 동작을 표시한다. 재생 중일 때는 상태를 ‘재생 중’으로, 버튼 동작을 ‘일시정지’로 표시할 수 있다.
- **탐색 메뉴**는 현재 위치와 이동 가능한 링크를 구분한다. 현재 항목의 표식과 키보드 focus 윤곽을 함께 확인한다.

## Sources

- 「2027 UI/UX 트렌드 미리보기」, 00:32 및 00:37. 제공된 dossier에 원본 URL 없음.
- MDN의 CSS custom properties 가이드. <https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties>
