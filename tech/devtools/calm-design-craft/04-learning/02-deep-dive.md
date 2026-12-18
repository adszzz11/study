---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 — 합성 대비와 과업 비교

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## 배경과 상태의 조합

1. 컨트롤 위치를 고정하고 밝은 카드, 어두운 카드, 명암 차가 큰 카드를 번갈아 적용한다.
2. 한 번에 surface 색 또는 alpha 하나만 바꾼다. 브라우저 개발자 도구의 색상 선택기나 렌더링 캡처에서 전경과 바로 아래의 합성 배경색을 확인한다. 이미지가 깔리면 라벨과 아이콘 주변 여러 지점 중 대비가 가장 낮은 조합을 기록한다.
3. 재생·일시정지, 탐색 기본·현재 위치, 키보드 focus를 확인한다. 현재 항목에 focus가 놓인 상태도 포함한다. 색 변화 외에 라벨, 아이콘 형태, 윤곽으로 상태를 식별할 수 있는지 확인한다.
4. 일반 텍스트는 4.5:1, 큰 텍스트는 3:1을 적용한다. 활성 조작 요소나 상태를 알아보는 데 필요한 비텍스트 표식은 인접 색과 3:1을 확인한다. focus는 보이는지, 고정 영역에 가려지는지도 직접 확인한다.

| 배경 | Component / 상태 | Surface 색 / alpha | 전경 / 합성 배경 | 최저 대비 | 조치 |
| --- | --- | --- | --- | --- | --- |
| 밝음 · 어두움 · 명암 혼합 | 재생 바 또는 탐색 메뉴 | 실제 값 | 실제 값 | 측정값 | 조정할 항목 |

## 과업으로 배치 비교

반투명 overlay, 불투명 overlay, 카드 밖 고정 영역에서 ‘재생을 시작하고 일시정지하기’와 ‘현재 탐색 위치를 말한 뒤 지정된 항목으로 이동하기’를 수행한다. 참가자별 변형 제시 순서를 바꿔 연습 효과를 줄인다.

| 기록 항목 | 측정 방법 |
| --- | --- |
| 재생 버튼 탐색 시간 | 화면 제시부터 올바른 재생 버튼을 처음 가리키거나 focus할 때까지의 시간 |
| 현재 위치 식별 | 이동하기 전에 말한 위치가 현재 항목과 일치하는지 기록 |
| 오조작 | 목표와 다른 controls를 활성화한 횟수 |
| 관찰 메모 | 가려진 카드 정보, 보이지 않은 focus, 혼동한 상태나 라벨을 기록 |

대비 기준과 focus 조건을 먼저 확인하고, 이를 만족한 변형은 과업 기록과 카드 정보가 보이는 범위를 함께 보고 판단한다.

## Sources

- W3C의 텍스트 및 비텍스트 대비 기준. <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html> · <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html>
- W3C의 키보드 focus 표시와 가림 기준. <https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html> · <https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html>
