---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem — 영상의 네 주제와 배치 대안

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## 영상 속 표현

| 주제 | 자료 속 표현 | 설계 질문 |
| --- | --- | --- |
| Generative UI | 잎과 꽃 위에 반투명 시계 숫자가 나타난다. | 이미지에 겹친 시간 정보를 어떻게 읽게 할까? |
| Agentic UX | 토글, 슬라이더, 날씨 아이콘이 함께 등장한다. | 상태 정보와 조작 요소를 어떻게 구분할까? |
| Liquid Glass vs Material 3 Expressive | 빨간 자동차와 잔디에 누운 강아지를 각각 배경으로 한 잠금 화면이 나온다. | 배경 이미지가 바뀔 때 잠금 화면 정보는 어떻게 보이는가? |
| Calm Design & Craft | 컬러 카드 위에 반투명 음악 재생 바와 탐색 메뉴가 놓인다. | 사용자가 재생과 탐색에 필요한 정보와 controls를 어떤 순서로 알아보는가? |

비교 범위는 dossier가 묘사한 화면 구성이다. Agentic UX의 실제 동작이나 두 디자인 시스템의 세부 동작·성능을 판단하려면 추가 자료가 필요하다.

## 같은 화면의 구현 대안

| 대안 | 배치 효과 | 비교할 조건 |
| --- | --- | --- |
| 반투명 overlay | 카드 색이 surface에 비쳐 콘텐츠와 controls가 시각적으로 이어진다. | 밝은 카드와 명암이 크게 갈리는 카드의 합성 대비 |
| 불투명 overlay | controls 뒤의 배경색이 일정하다. | 카드에서 덮이는 영역과 overlay 경계의 식별성 |
| 카드 바깥 고정 영역 | 레이아웃에 공간을 확보해 카드와 조작 영역을 따로 배치한다. | 좁은 화면의 콘텐츠 공간과 스크롤 중 controls 접근성 |

카드 콘텐츠, 버튼 크기, 라벨, 과업을 동일하게 두고 표면·배치만 바꾼다. 비교 절차는 [[tech/devtools/calm-design-craft/04-learning/02-deep-dive|심화 실습]]에서 확인한다.

## Sources

- 「2027 UI/UX 트렌드 미리보기」 요약. 제공된 dossier에 원본 URL 없음.
- W3C의 조작 요소 식별과 비텍스트 대비 기준. <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
