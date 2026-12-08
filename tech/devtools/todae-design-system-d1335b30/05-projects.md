---
date: 2026-09-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | Todae 적용 후보 | 완료 기준 |
|---|---|---|
| 사내 관리 콘솔 | `App shell`, `Nav`, `Filter bar`, `Data table`, `Pagination`, `EmptyState` | 필터·정렬·페이지 상태가 조회 조건과 일치한다. 빈 결과에서 사용자가 필터를 수정할 수 있다. |
| 브랜드 테마를 적용한 설정 화면 | `Card`, `Tabs`, `Field`, `Switch`, `ErrorMessage`, DTCG tokens, CSS layers | 토큰 변경이 여러 부품에 일관되게 반영되고 키보드로 값 변경부터 저장까지 마칠 수 있다. |
| AI 대화 인터페이스 | `Conversation`, `Message`, `Attachment`, `Chat composer mentions`, `Citations`, `Tool call` | 메시지 모델이 멘션·첨부·인용·도구 호출을 표현하며 대화 화면에서 각 항목을 식별할 수 있다. |
| 업무 보드 | `Kanban`, `Reorder`, `useLaneDrag`, `useReorder` | 카드의 열 이동과 순서 변경이 저장되고, 저장 실패 후 화면이 저장된 상태와 다시 일치한다. |

## 확인 시나리오

- 관리 콘솔에서 3페이지로 이동한 뒤 결과가 줄어드는 필터를 적용한다. 필터를 초기화한 뒤 조회와 페이지 표시도 함께 확인한다.
- 설정 화면에서 같은 테마를 적용한 부품 두 개를 비교하고, 키보드로 값을 여러 번 바꾼 뒤 저장 실패 상황을 실행한다.
- AI 대화에서 인용이 있는 답변과 도구 호출 결과가 별도 항목으로 구분되는지 확인한다.
- 업무 보드에서 카드를 다른 열로 옮겨 새로고침한다. 저장 실패를 재현한 뒤 화면의 열과 순서를 서버에 저장된 상태와 비교한다.

[[tech/devtools/todae-design-system-d1335b30/README|Todae 디자인 시스템 기반]]

## Sources

- [Todae 한국어 랜딩 페이지](https://todae.omsoo.design/ko)
