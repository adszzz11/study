---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 설정 편집 화면에서 규칙 찾기

1. 텍스트, 배경, 저장 버튼에서 사용하는 색을 찾는다. 같은 색을 다른 역할에 쓰는 경우 적용 조건을 역할별로 적는다.
2. 저장과 취소를 나란히 배치하고, 어느 쪽에 강조색을 적용하는지 문장으로 설명한다.
3. 잘못된 입력과 저장 불가 상태를 각각 만들어, 사용자에게 표시할 문구와 버튼 표현을 적는다.

## DESIGN.md 작성 예시

다음 값과 변수명은 실습용이다. 실제 프로젝트에서는 화면에서 확인한 값과 코드 참조 이름으로 바꾼다.

```markdown
# 설정 편집 UI 스타일

| 역할 | 실습 값 | CSS 참조 | 적용 조건 |
| --- | --- | --- | --- |
| text | #0F172A | --color-text | 일반 텍스트와 취소 버튼 라벨 |
| surface | #FFFFFF | --color-surface | 화면 배경과 기본 버튼 표면 |
| primary-action | #1D4ED8 | --color-primary-action | 변경을 확정하는 활성 저장 버튼 배경 |
| on-primary-action | #FFFFFF | --color-on-primary-action | 활성 저장 버튼 라벨 |
| error | #B91C1C | --color-error | 입력 오류 메시지 |
| disabled-surface | #E2E8F0 | --color-disabled-surface | 비활성 저장 버튼 배경 |
| disabled-text | #475569 | --color-disabled-text | 비활성 저장 버튼 라벨 |

- 취소에는 기본 버튼 표면과 테두리를 적용한다.
- 입력값이 잘못되면 필드 아래에 오류 원인과 수정 방법을 텍스트로 표시한다.
- 필수 값이 빠져 저장할 수 없으면 저장 버튼을 비활성화하고 이유를 안내한다.
```

## 확인

- [ ] 문서만 읽고 저장과 취소 버튼에 적용할 스타일을 고를 수 있다.
- [ ] 값이 같은 `surface`와 `on-primary-action`의 적용 조건을 각각 설명할 수 있다.
- [ ] 입력 오류 시 색상과 메시지를 함께 확인할 수 있다.

## Sources

- CSS 변수 이름과 참조 방식. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties

[[tech/devtools/design-md-ui-style/README|학습 경로]]
