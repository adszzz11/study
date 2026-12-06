---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 기존 서비스의 폼 일관성 개선

- **입력** — 로그인과 계정 설정 화면의 제출 버튼 상태와 오류 위치를 비교한 기록
- **구현** — `DESIGN.md`에 제출 중 disabled 조건, 필드 오류 위치, 여러 필드에 걸친 오류의 예외를 기록한다. 이번에 수정하는 화면에 반영한다.
- **검증** — 느린 응답, 필드 검증 실패, 폼 전체 오류를 재현하고 두 화면의 적용 전후를 비교한다.
- **완료 기준** — 리뷰어가 각 화면의 의도된 예외, 이번 PR에서 수정할 항목, 다음 수정 때 반영할 항목을 구별할 수 있다.

## 새 목록 화면의 구현·리뷰 기준 공유

- **입력** — 조회 성공과 실패를 각각 재현할 수 있는 데이터 또는 fixture
- **구현** — 구현 전에 loading, empty, error 규칙을 적는다. 사람이나 coding agent에게 작업을 맡길 때 `DESIGN.md` 경로와 적용할 규칙을 요청에 포함한다.
- **검증** — 느린 응답, 빈 결과, 오류를 각각 재현한다. 오류 뒤 재시도가 loading을 거쳐 목록 또는 empty 상태로 이어지는지 확인한다.
- **완료 기준** — 상태별 화면과 다음 행동이 문서에 적힌 조건과 일치한다. 안내 문구나 재시도 동작에서 해석이 갈린 조건은 문서에 반영한다.

## Related Notes

- [[tech/devtools/design-rules-management/README|학습 경로]]

## Sources

- Component 상태 예제 작성 · [Storybook · How to write stories](https://storybook.js.org/docs/writing-stories)
