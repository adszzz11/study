---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 상태와 전환 명시하기

새 목록 화면에서 loading, empty, error를 정의할 때 조회 결과와 다음 행동을 함께 적는다.

| 조건 | 화면 | 다음 행동 |
|---|---|---|
| 최초 조회 요청 진행 중 | Loading 표시 | 응답을 기다린다. |
| 조회 성공, 결과 0개 | Empty 안내 | 목록에 추가할 수 있는 경우 추가 동작을 제공한다. |
| 조회 실패 | Error 안내와 재시도 버튼 | 재시도를 누르면 다시 loading 상태로 전환한다. |
| 조회 성공, 결과 1개 이상 | 목록 표시 | 목록에서 항목을 선택한다. |

## 공용 구현과 검증 연결하기

- **Design token**은 실제 정의 위치를 참조한다. 예를 들어 필드 사이에 폼 간격 token을 사용한다는 조건을 문서에 적고 값은 token 정의에서 관리한다.
- **자동 검증**으로 판별할 수 있는 항목을 고른다. 프로젝트의 스타일 규칙에서 고정 간격 값의 사용을 판별할 수 있다면 lint에 연결하고, 요청 중 버튼이 disabled인지 확인할 수 있다면 상호작용 테스트에 연결한다.
- **화면 리뷰**에서는 오류 메시지가 수정 방법을 안내하는지, empty 상태에서 사용자가 다음 행동을 찾을 수 있는지 확인한다.

## 예외와 적용 시점 관리하기

규칙을 바꿀 때 PR에 적용 대상, 재현 방법, 기존 화면의 전환 시점을 함께 남긴다. 예를 들어 새 폼과 이번에 수정하는 폼에는 필드별 오류 규칙을 적용하고, 나머지 폼은 해당 화면의 다음 수정 때 적용한다. 하나의 오류가 여러 입력값의 조합에서 발생한다면 메시지를 폼 상단에 표시하는 예외도 문서에 적는다. 리뷰에서는 재현한 케이스가 해당 예외에 들어가는지 확인한다.

## Related Notes

- [[tech/devtools/design-rules-management/README|학습 경로]]

## Sources

- Token 표현 · [Design Tokens Format Module 2025.10](https://www.designtokens.org/TR/2025.10/format/)
- Component 상태 재현 · [Storybook · How to write stories](https://storybook.js.org/docs/writing-stories)
