---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

영상은 Generative UI, Agentic UX, Liquid Glass vs Material 3 Expressive, Calm Design & Craft를 차례로 다룬다. 비교 구간에는 빨간 자동차와 잔디에 누운 강아지 사진을 배경으로 사용한 잠금 화면이 등장한다. 제공 요약에서 확인할 수 있는 비교 구간의 시점은 00:24와 00:29이며, 각 사진과 디자인의 대응은 확인할 수 없다.

## Why

화면을 켠 직후 시각을 읽는 과업을 두 사례에 공통으로 적용할 수 있다. 피사체 위치나 글자 뒤의 밝기·색·텍스처가 다르면, 같은 글자도 다르게 읽힌다. 경계 처리의 효과를 보려면 한 사진 안에서 크롭과 시각 배치를 고정한 채 처리만 바꾼다.

## 핵심 특징

| 분석 단위 | 살펴볼 요소 | 실습에서 확인할 점 |
|---|---|---|
| 배경 레이어 | 사진, 크롭, 피사체 위치, 글자 뒤의 밝기와 디테일 | 같은 사진이라도 크롭이 바뀌면 글자 뒤 영역이 달라진다. |
| 정보 레이어 | `typography`, 크기, 글자색, 위치 | 시간이 실제로 놓인 위치에서 숫자마다 읽히는지 확인한다. |
| 경계 처리 | 직접 오버레이, `scrim`, 단색 `surface` | 시각이 읽히는 정도와 사진의 피사체가 가려지는 정도를 함께 기록한다. |

요약 속 반투명 시계 숫자는 Generative UI 구간, 반투명 음악 재생 바는 Calm Design & Craft 구간에 나온다. 잠금 화면 비교 구간의 투명도, `blur`, 렌더링 방식, `design token`과 컴포넌트 규칙은 요약에 기재되어 있지 않다.

[[tech/devtools/liquid-glass-material-expressive/README|학습 경로]]

## Sources

- 제공된 영상 요약 「2027 UI/UX 트렌드 미리보기」의 비교 구간 00:24, 00:29. 원본 URL 미제공.
- 플랫폼별 설계 맥락을 살펴볼 공식 자료. [Apple Developer · Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) · [Google Material Design · Building with M3 Expressive](https://m3.material.io/blog/building-with-m3-expressive)
