---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

1. 피사체 위치와 밝기가 다른 사진 A와 B를 고른다. 예를 들어 자동차 사진과 강아지 사진에서 시각이 놓일 영역의 밝기와 디테일을 확인한다.
2. 동일한 프레임 크기를 만들고 사진별 크롭을 확정한다. 시각 문자, 글꼴, 크기, 색상과 위치를 일치시켜 두 사진의 직접 오버레이 시안을 비교한다.
3. 각 사진의 프레임을 복제하고, 시각 뒤의 같은 영역에 반투명 `scrim`과 단색 `surface`를 각각 추가한다. 처리별 영역과 색상, `scrim`의 불투명도는 두 사진에서 동일하게 적용한다.
4. 같은 크기로 내보낸 여섯 시안에서 글자가 묻히는 위치와 피사체가 가려지는 면적을 메모한다.

```text
A: A-direct  A-scrim  A-surface
B: B-direct  B-scrim  B-surface
고정: 프레임 크기, 사진별 크롭, 시각 내용·색·크기·위치
변경: 사진 A/B, 시각 뒤의 경계 처리
```

동일 사진 안에서는 경계 처리 차이를 비교하고, 동일한 처리에서는 사진이 바뀌었을 때 관찰이 유지되는지 확인한다. 다음 단계는 [[tech/devtools/liquid-glass-material-expressive/04-learning/02-deep-dive|심화 실습]]이다.

[[tech/devtools/liquid-glass-material-expressive/README|학습 경로]]

## Sources

- 제공된 영상 요약 「2027 UI/UX 트렌드 미리보기」의 비교 구간 00:24, 00:29. 원본 URL 미제공.
- 밝기와 대비 점검 참고. [W3C · Understanding SC 1.4.3 Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
