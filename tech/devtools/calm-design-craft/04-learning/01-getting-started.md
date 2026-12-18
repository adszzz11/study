---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 카드 위에 재생 바와 탐색 메뉴 만들기

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## 레이어 재현

1. HTML에서 컬러 카드 안에 재생 바와 `nav`를 배치한다. 재생은 `button`으로, 탐색은 실제 목적지 또는 문서 내 섹션으로 연결되는 `a`로 만든다.
2. 재생 바와 `nav`에 같은 `.control-surface`를 적용한다. CSS에서 surface 배경색에만 alpha를 주고 전경은 별도 색으로 둔다.
3. JavaScript로 모의 재생을 전환한다. 버튼 텍스트를 ‘재생’과 ‘일시정지’로, 별도 상태 텍스트를 ‘일시정지 중’과 ‘재생 중’으로 갱신한다.
4. 문서 내 섹션을 탐색하는 경우 현재 링크 하나에 `aria-current="location"`을 적용한다. 밑줄이나 굵기 변화로 현재 위치를 표시하고 키보드 focus 윤곽을 따로 확인한다.

```css
:root {
  --control-surface-rgb: 17 24 39;
  --control-surface-alpha: 0.82;
  --control-foreground: #fff;
}

.control-surface {
  background-color: rgb(var(--control-surface-rgb) / var(--control-surface-alpha));
  color: var(--control-foreground);
}

.control-surface :is(button, a):focus-visible {
  outline: 2px solid currentColor;
  outline-offset: 3px;
}

.control-surface a[aria-current="location"] {
  font-weight: 700;
  text-decoration: underline;
}
```

토큰 값과 윤곽 두께는 실습 시작값이다. 버튼의 기본 스타일과 링크 색도 함께 확인한다.

## 첫 확인

- 카드 배경을 밝은 단색, 어두운 단색, 밝고 어두운 부분이 섞인 이미지로 바꾼다.
- 아이콘, 라벨, 필요한 조작 영역의 경계가 가장 흐려지는 배경을 기록한다.
- Tab과 Shift+Tab으로 조작 순서를 확인한다. Enter 또는 Space로 재생 버튼을 작동시키고, Enter로 탐색 링크를 따라간다.
- 다음 단계에서 색과 alpha를 하나씩 바꾸며 측정한다. [[tech/devtools/calm-design-craft/04-learning/02-deep-dive|심화 실습]]

## Sources

- MDN의 배경색 alpha와 요소 `opacity` 설명. <https://developer.mozilla.org/en-US/docs/Web/CSS/opacity>
- MDN의 현재 탐색 항목 표시 규칙. <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current>
