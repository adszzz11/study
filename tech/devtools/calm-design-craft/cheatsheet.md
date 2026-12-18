---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — 배경 위 Controls 점검

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

| 확인할 것 | 빠른 점검 |
| --- | --- |
| 레이어 | 카드 → surface → controls 순서로 배치한다. alpha는 surface 배경색에 준다. |
| 배경 변형 | 밝은 카드, 어두운 카드, 명암 혼합 카드를 번갈아 넣는다. |
| 텍스트 대비 | 합성 배경에서 일반 텍스트 4.5:1, 큰 텍스트 3:1을 확인한다. |
| 비텍스트 대비 | 활성 controls와 상태를 식별하는 데 필요한 표식은 인접 색과 3:1을 확인한다. |
| 상태 | 재생 상태와 다음 동작을 확인한다. 현재 탐색 위치에는 화면 표식과 `aria-current`를 사용한다. |
| 키보드 | Tab과 Shift+Tab 순서, focus 윤곽, 고정 UI에 가려지는 위치를 확인한다. |
| 배치 비교 | 같은 과업에서 탐색 시간, 현재 위치 정답 여부, 오조작 횟수를 기록한다. |

```text
카드 / 배치 / 조작 요소 / 상태 / 합성 대비 / focus 가시성
과업 / 시작~첫 식별 시간 / 현재 위치 정답 여부 / 오조작 횟수
```

배경에 따라 식별이 어려우면 surface 색과 alpha를 한 번에 하나씩 조정한 뒤 세 배경에서 다시 측정한다. 카드의 필수 정보가 가려지면 카드 밖 고정 영역도 비교한다.

## Sources

- W3C의 대비와 focus 기준. <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html> · <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html> · <https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html>
- MDN의 현재 항목과 배경 alpha 설명. <https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Reference/Attributes/aria-current> · <https://developer.mozilla.org/en-US/docs/Web/CSS/opacity>
