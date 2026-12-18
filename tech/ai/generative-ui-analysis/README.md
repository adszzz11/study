---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Generative UI의 생성 범위와 인터페이스 설계

> **한 줄 정의**: Generative UI는 사용자 맥락이나 의도를 입력으로 받아 화면의 콘텐츠, 컴포넌트 구성 또는 배치를 실행 시점에 생성하는 인터페이스 설계 방식이다.

## Overview

「2027 UI/UX 트렌드 미리보기」의 00:07에는 잎과 꽃 위로 반투명한 시계 숫자가 나타난다. 제공된 장면 설명에서 확인할 수 있는 것은 배경과 시간 정보가 합성된 결과다. 같은 화면을 고정 레이아웃으로도 만들 수 있으므로 장면만으로는 입력, 생성 범위, 구현 방식을 판별하기 어렵다.

이 노트에서는 **배경이 달라져도 시간을 빠르게 읽을 수 있는 시계 화면**을 설계한다. 꽃이 중앙을 채우면 숫자 위치를 옮기는 후보를, 화면 전체가 복잡하면 숫자 뒤에 대비 보정 레이어를 넣는 후보를 비교한다.

- **입력** — 시스템 시간, 화면 크기, 배경 이미지의 밝기와 복잡도, 사용자 표시 설정
- **구성** — 허용된 컴포넌트와 배치 후보를 정의하는 `UI Spec`, 입력에 따른 후보 선택 규칙
- **렌더링** — `Clock`, 배경, 대비 보정 레이어를 합성하고 시간 갱신과 배치 재계산을 독립적으로 처리
- **검증** — 합성 후 대비, 잘림과 겹침, 읽기 시간과 오독, fallback 작동 여부를 확인

## Learning Path

- [ ] [[tech/ai/generative-ui-analysis/01-overview|Overview]] — 장면 해석, 생성 범위, 렌더링 흐름
- [ ] [[tech/ai/generative-ui-analysis/02-ecosystem|Ecosystem]] — 고정형과 규칙 기반 적응, Agentic UX, 디자인 시스템 비교
- [ ] [[tech/ai/generative-ui-analysis/03-references|References]] — 장면 설명과 보완 자료 확인
- [ ] [[tech/ai/generative-ui-analysis/04-learning/01-getting-started|시작하기]] — 고정형과 적응형 시계 비교
- [ ] [[tech/ai/generative-ui-analysis/04-learning/02-deep-dive|심화]] — 검증과 fallback, 읽기와 탐색 시간 측정
- [ ] [[tech/ai/generative-ui-analysis/05-projects|Projects]] — 적응형 잠금 화면과 날씨가 포함된 시계 설계
- [ ] [[tech/ai/generative-ui-analysis/cheatsheet|Cheatsheet]] — 구현과 검증 체크리스트

## When To Use

- 배경이나 화면 크기가 달라질 때 같은 배치로는 시간이나 날짜를 읽기 어려운 경우
- 반드시 표시할 정보와 바꿔도 되는 요소를 정의하고, 허용된 후보를 화면에 표시하기 전에 검증할 수 있는 경우
- 동일한 입력에서 고정형과 적응형을 비교해 가독성과 위치 예측 가능성의 변화를 확인할 수 있는 경우

## When Not To Use

- 고정 위치와 대비 보정만으로 대상 배경과 화면 크기에서 충분히 읽히는 경우
- 시간처럼 자주 찾는 정보의 위치가 바뀔 때 생기는 탐색 비용이 대비 개선 효과보다 큰 경우
- 후보의 잘림이나 겹침을 검사하거나, 모든 후보가 실패했을 때 시간과 날짜를 유지할 기본 화면을 제공하기 어려운 경우

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/answer-me-with-html/README|Answer me with HTML]] — 구조화된 입력과 렌더러를 분리하는 사례

## Sources

- 제공 dossier의 「2027 UI/UX 트렌드 미리보기」 00:07 장면 설명. 원본 URL 미제공.
- W3C WCAG 2.2, Understanding Contrast (Minimum). <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
- Vercel AI SDK, Generative User Interfaces. <https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces>
