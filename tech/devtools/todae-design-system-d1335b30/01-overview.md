---
date: 2026-09-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Todae 개요

## What

Todae는 네이티브 HTML을 바탕으로 한 단일 루트 컴포넌트, headless hooks, 디자인 토큰, 복사용 recipes를 문서화한 UI 기반이다. 문서가 제시하는 이름 변경, 스타일링, 확장 방식을 활용하면 화면마다 필요한 재사용 범위를 정할 수 있다.

## Why

버튼의 브랜드 색상, 팝오버를 닫을 때의 포커스 복귀, 필터가 바뀔 때의 페이지 초기화는 서로 다른 이유로 바뀐다. 브랜드 색상은 여러 부품이 공유하는 토큰에 두고, 포커스 흐름은 컴포넌트나 hook의 동작으로 살핀다. 페이지 초기화는 조회와 화면 상태에 영향을 주므로 recipe를 적용한 앱에서 정책을 정한다.

## 구성과 특징

| 구성 | 문서에 나온 예 | 적용 관점 |
|---|---|---|
| Foundations | 조합, DTCG tokens, CSS layers, 네이티브 플랫폼, A2UI 사용 가이드 | 공통 시각 규칙과 부품 조합 방식을 정한다. |
| Components | `Button`, `Field`, `Dialog`, `Table`, `Conversation` | 단일 루트 부품을 조합한다. 랜딩 예제에서는 `Card`, `Tabs`, `Field`, `Switch`로 설정 화면을 보여준다. |
| Utilities | `useControlledState`, `useRovingFocus`, `useFocusHandoff`, `useModalLayer`, `useCombobox`, 날짜·시간·숫자 포맷 및 파싱 | 필요한 동작만 선택하고 앱에서 상태 소유권과 키보드·포커스 흐름을 검증한다. |
| Recipes | `Data table`, `Filter bar`, `Command palette`, `Kanban`, `Message parts`, `Tool call` | 예제를 복사한 뒤 데이터 모델, 권한, 저장 정책을 앱 코드에 반영한다. |
| Tools | Playground, MCP 서버 문서 항목 | Playground에서 여러 부품에 테마를 적용해 본다. |

수집본에는 MIT 라이선스와 버전 `0.13.0`이 표시된다. 문서 페이지 수는 Foundations 7개, Components 58개, Utilities 35개, Recipes 24개, Tools 2개다.

[[tech/devtools/todae-design-system-d1335b30/README|Todae 디자인 시스템 기반]]

## Sources

- [Todae 한국어 랜딩 페이지](https://todae.omsoo.design/ko)
