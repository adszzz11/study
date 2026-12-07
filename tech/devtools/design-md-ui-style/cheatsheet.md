---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 질문 | DESIGN.md에서 찾을 내용 |
| --- | --- |
| 어떤 값을 쓰는가? | 색상 코드, 서체 또는 간격 값 |
| 어디에 쓰는가? | `text`, `surface`, `primary-action` 등 역할과 적용 조건 |
| 예외에서는 어떻게 보이는가? | 오류 메시지, 비활성 버튼 등 상태와 예시 |
| 어디에서 바꾸는가? | 값의 수정 위치와 CSS custom property 또는 design token 이름 |

## 검토 체크리스트

- [ ] 저장과 취소가 나란히 있어도 기본 동작을 고를 수 있다.
- [ ] 같은 값이 여러 역할에 쓰이면 각각의 적용 조건이 적혀 있다.
- [ ] 오류 메시지에 오류 원인이나 수정 방법이 텍스트로 표시된다.
- [ ] 두 번째 화면에서도 같은 역할에 같은 규칙을 적용할 수 있다.
- [ ] 강조색 변경 후 활성 기본 버튼과 취소·오류·비활성 요소를 각각 확인했다.

## Sources

- CSS custom properties 적용 방식. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties

[[tech/devtools/design-md-ui-style/README|학습 경로]]
