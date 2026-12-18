---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Generative UI와 인접 접근 비교

| 접근 | dossier에 묘사된 장면 또는 비교 조건 | 시계 화면에서의 역할 |
| --- | --- | --- |
| Generative UI | 잎과 꽃 위로 반투명한 시계 숫자가 나타난다. | 입력에 따라 스타일, 위치, 정보 구성 중 무엇을 실행 시점에 정할지 결정한다. |
| Agentic UX | 토글, 슬라이더, 날씨 아이콘이 등장한다. | 사용자의 요청을 화면 설정 변경으로 해석하는 흐름을 설계할 수 있다. 설정을 바꾸는 행동과 변경된 화면을 구성하는 단계에는 각각 제약을 둔다. |
| Liquid Glass / Material 3 Expressive | 빨간 자동차와 잔디에 누운 강아지를 배경으로 한 잠금 화면이 각각 나온다. | 색, 형태, 레이어의 시각적 일관성을 검토하는 관점을 제공한다. 반투명 표면을 쓰는 경우 배경별 대비도 확인한다. |
| Calm Design & Craft | 컬러 카드 위에 반투명 음악 재생 바와 탐색 메뉴가 표시된다. | 화면 변화 빈도와 강조 강도를 조절한다. 현재 위치에서 충분히 잘 읽히면 위치를 유지할 수 있다. |
| 고정 레이아웃 | 비교 실습용 기준 화면이다. | 위치와 스타일을 유지해 배경 변화만으로 가독성이 얼마나 달라지는지 보여준다. |
| 규칙 기반 적응 | 밝기, 복잡도, 화면 폭을 기준으로 사전 정의된 후보를 선택한다. | 입력에서 선택 결과를 재현할 수 있는 구현이다. 스타일 변경과 배치 변경의 효과를 각각 측정하기 좋다. |

## 실행 시점에 선택하는 방식

배경 분석으로 충분한 시계 화면은 규칙 기반 후보 선택으로 구현할 수 있다. 자유로운 사용자 요청을 해석해야 하는 경우에는 모델이 구조화된 결과를 반환하고, 앱이 등록된 컴포넌트에 매핑하는 방식도 검토할 수 있다. Vercel AI SDK는 tool 결과를 React 컴포넌트로 표현하는 사례를 제공하고, A2UI는 에이전트가 전달한 선언적 UI를 클라이언트의 컴포넌트로 해석하는 접근을 보여준다.

- [[tech/ai/generative-ui-analysis/README|학습 경로]]

## Sources

- 제공 dossier의 장면별 설명. 원본 URL 미제공.
- Vercel AI SDK, Generative User Interfaces. <https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces>
- A2UI 프로젝트. <https://github.com/google/A2UI>
- Apple Human Interface Guidelines, Materials. <https://developer.apple.com/design/human-interface-guidelines/materials>
