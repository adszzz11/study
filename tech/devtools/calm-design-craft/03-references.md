---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# References — 영상 장면과 구현 기준

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## 영상 단서

- 「2027 UI/UX 트렌드 미리보기」 00:32 및 00:37. 컬러 카드 위에 반투명 음악 재생 바와 탐색 메뉴가 보인다. 제공된 dossier에 원본 URL이 없다.
- Content → Surface → Controls 모델은 장면을 실습용으로 해석한 것이다. 사용자가 더 빨리 찾거나 실수 없이 조작하는지는 과업으로 검증한다.

## Sources

- **WCAG 2.2 · Contrast (Minimum)** — 일반 텍스트는 4.5:1, 큰 텍스트는 3:1 기준으로 합성 배경과 비교한다. <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
- **WCAG 2.2 · Non-text Contrast** — 활성 UI component나 상태를 식별하는 데 필요한 시각 정보는 인접 색과 3:1 기준으로 비교한다. <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
- **WCAG 2.2 · Focus Visible 및 Focus Not Obscured (Minimum)** — 키보드 focus가 보이고, focus된 component 전체가 작성자가 만든 콘텐츠에 가려지는 경우가 없는지 확인한다. <https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html> · <https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html>
- **MDN · opacity** — 요소 전체에 적용되는 `opacity`와 배경색에 alpha를 주는 방식의 차이를 확인한다. <https://developer.mozilla.org/en-US/docs/Web/CSS/opacity>
- **MDN · aria-current** — 탐색 집합에서 현재 항목을 보조 기술에 전달하는 방법을 확인한다. <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current>
