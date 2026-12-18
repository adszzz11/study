---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquid Glass와 Material 3 Expressive 비교 dossier

> **한 줄 정의**: Liquid Glass와 Material 3 Expressive는 영상 「2027 UI/UX 트렌드 미리보기」에서 서로 다른 사진을 배경으로 한 잠금 화면 두 장으로 나란히 소개된 UI 디자인 접근이다.

## Overview

영상에는 빨간 자동차 사진과 잔디에 누운 강아지 사진을 사용한 잠금 화면이 등장한다. 제공된 요약에는 각 화면이 어느 디자인에 해당하는지 나오지 않는다. 같은 사진과 크롭 위에 같은 시각을 표시하고 경계 처리만 바꾸면, 배경의 영향을 통제하면서 시각을 읽는 데 걸리는 시간과 사진의 가시성을 비교할 수 있다.

## Learning Path

- [ ] [[tech/devtools/liquid-glass-material-expressive/01-overview|Overview]]에서 사진 위 UI를 세 레이어로 나눈다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/02-ecosystem|Ecosystem]]에서 비교 기준과 경계 처리 대안을 정리한다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/03-references|References]]에서 영상의 근거와 공식 참고 자료를 확인한다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/04-learning/01-getting-started|시작하기]]에서 사진 두 장으로 시안 여섯 개를 만든다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/04-learning/02-deep-dive|심화]]에서 읽기 시간, 오독, 사진 가시성을 기록한다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/05-projects|Projects]]에서 잠금 화면이나 사진 헤더에 실험을 적용한다.
- [ ] [[tech/devtools/liquid-glass-material-expressive/cheatsheet|Cheatsheet]]로 조건과 기록 항목을 점검한다.

## When To Use

- 사진 배경 위에 시각, 제목, 주요 버튼처럼 빠르게 읽어야 하는 정보를 배치할 때
- 배경 이미지와 정보 배치를 고정하고 `scrim`의 유무나 단색 `surface`의 효과를 평가할 때

## When Not To Use

- 플랫폼별 API, OS 지원 범위, 성능이나 마이그레이션 비용으로 기술을 선택해야 할 때는 공식 문서와 대상 기기에서의 검증이 필요하다.
- 사진과 레이아웃이 모두 다른 두 화면만으로 디자인의 가독성 우위를 판단해야 하는 경우에는 통제된 비교 시안을 먼저 만든다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/web-design-guidelines/README|Web Design Guidelines]] — 웹 UI의 가독성과 접근성 검증

## Sources

- 제공된 영상 요약 「2027 UI/UX 트렌드 미리보기」의 비교 구간 00:24, 00:29. 원본 URL 미제공.
- 플랫폼별 설계 맥락을 살펴볼 공식 자료. [Apple Developer · Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) · [Google Material Design · Building with M3 Expressive](https://m3.material.io/blog/building-with-m3-expressive)
