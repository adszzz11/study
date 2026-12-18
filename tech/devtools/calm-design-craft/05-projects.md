---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects — 음악 탐색과 Component 검증

[[tech/devtools/calm-design-craft/README|Calm Design & Craft]]

## 음악 탐색 프로토타입

- **구현** — 밝기와 채도가 다른 앨범 카드, mini player, 탐색 메뉴를 배치한다. 카드가 바뀌어도 현재 재생 상태와 탐색 위치 표시를 유지한다.
- **검증** — 카드 탐색 중 재생 버튼 찾기와 현재 위치 말하기를 요청한다. 반투명·불투명 overlay와 카드 밖 고정 영역을 비교하면서 탐색 시간, 위치 정답 여부, 오조작을 기록한다.
- **결과물** — 세 변형을 전환할 수 있는 프로토타입과 배치를 선택한 근거를 남긴다.

## Component 검증 화면

- **구현** — 같은 카드 배경에 재생 바와 탐색 메뉴를 나란히 배치한다. 밝은·어두운·명암 혼합 배경과 공통 surface tokens를 바꿀 수 있게 한다.
- **검증** — 재생·일시정지, 탐색 기본·현재 위치, 키보드 focus를 재현한다. 같은 token 변경이 두 component에서 라벨·아이콘·focus 식별성에 어떤 차이를 만드는지 확인한다.
- **결과물** — 배경과 상태별 대비 측정값, 식별이 어려웠던 조합, 수정한 token이나 상태 표식을 기록한다. [[tech/devtools/calm-design-craft/04-learning/02-deep-dive|측정 및 비교 절차]]

## Sources

- 「2027 UI/UX 트렌드 미리보기」의 재생 바·탐색 장면. 제공된 dossier에 원본 URL 없음.
- W3C의 비텍스트 대비와 키보드 focus 기준. <https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html> · <https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html>
