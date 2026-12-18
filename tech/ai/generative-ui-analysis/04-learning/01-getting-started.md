---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 시계의 스타일과 위치 비교

## 1. 기준 화면 만들기

HTML/CSS와 JavaScript로 배경, `Clock`, 날짜를 표시한다. 밝은 배경, 어두운 배경, 꽃과 잎이 화면 전반을 채우는 복잡한 배경을 준비한다. 기기 간 비교에서는 같은 시간과 날짜를 테스트 입력으로 고정하고, 실제 동작에서는 시스템 시간을 읽는다.

## 2. 변경 범위를 넓혀 비교하기

| 버전 | 바꾸는 요소 | 남길 기록 |
| --- | --- | --- |
| 고정형 | 배경만 교체 | 날짜 또는 숫자가 읽기 어려워진 영역 |
| 스타일 적응형 | 고정 위치에서 글자 색, 투명도, 대비 보정 레이어 선택 | 스타일 변경으로 읽기 쉬워진 사례 |
| 배치 적응형 | 스타일 적응에 상단 중앙, 화면 중앙 등 위치 후보 추가 | 위치 이동이 필요했던 배경과 이동 후 탐색 시간 |

다음 JSON은 스타일과 위치의 후보 공간을 제한하는 명세 예시다. `opacity` 값은 실험값이며, 실제로 선택하기 전에 합성 후 대비를 검사한다.

```json
{
  "component": "Clock",
  "anchor": "top-center",
  "fontSizePx": 48,
  "color": "#FFFFFF",
  "opacity": 0.9,
  "scrim": "dark",
  "showDate": true
}
```

## 3. Fallback 확인하기

- 폭이 좁은 화면과 배경 전반에 세부 요소가 많은 화면을 테스트한다.
- 모든 후보가 잘림, 겹침 또는 대비 검사를 통과하지 못하는 조건을 만들어 fallback을 확인한다.
- 기본 화면에서 시간과 날짜가 보이는지 확인한다. 필요하면 불투명한 배경 패널을 사용하고, 좁은 폭에서는 검증된 작은 글자 크기와 세로 배치를 적용한다.

- [[tech/ai/generative-ui-analysis/README|학습 경로]]
- [[tech/ai/generative-ui-analysis/04-learning/02-deep-dive|심화 · 검증과 측정]]

## Sources

- 제공 dossier의 시계 화면 실습 제안. 원본 URL 미제공.
- W3C WCAG 2.2, Understanding Contrast (Minimum). <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
