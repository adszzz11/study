---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 두 번째 화면에 적용하기

알림 구독 편집 화면을 추가한다. 설정 화면의 저장 버튼과 구독 편집 화면의 변경 적용 버튼은 모두 편집 내용을 확정하므로 같은 역할을 쓴다. 상세 화면에 삭제 버튼이 생기면 어떤 동작인지 먼저 분류한 뒤, 위험 동작의 표현이 필요한지 규칙을 검토한다. 선택이 갈린 이유를 문서에 적으면 다음 화면에서도 같은 조건을 판단할 수 있다.

## CSS 참조 연결하기

이 실습에서는 CSS에서 값을 수정한다. `DESIGN.md`의 값은 검토할 때 대조하고, 변경 시 함께 갱신한다. 시작하기 예시의 활성·비활성 버튼에 다음처럼 연결한다.

```css
:root {
  --color-primary-action: #1d4ed8;
  --color-on-primary-action: #ffffff;
  --color-disabled-surface: #e2e8f0;
  --color-disabled-text: #475569;
}

.button--primary {
  background-color: var(--color-primary-action);
  color: var(--color-on-primary-action);
}

.button--primary:disabled {
  background-color: var(--color-disabled-surface);
  color: var(--color-disabled-text);
}
```

## 강조색 변경 검토

| 확인할 요소 | `--color-primary-action`을 `#4338CA`로 바꿨을 때 |
| --- | --- |
| 설정 저장, 구독 변경 적용 | 활성 버튼 배경이 모두 바뀌고 라벨이 읽힌다. |
| 취소, 오류 메시지, 비활성 저장 | 해당 역할과 상태의 규칙에 따라 기존 표현을 유지한다. |

활성 버튼 하나만 빠지면 하드코딩된 색상값이나 다른 변수 참조를 찾는다. 취소까지 바뀌면 스타일 선언과 클래스가 어떤 역할을 연결하는지 대조한다. 변경이 끝나면 문서 값과 실제 화면을 다시 확인한다.

## Sources

- CSS custom properties와 `var()` 참조. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties
- Design Tokens Community Group. https://www.w3.org/community/design-tokens/

[[tech/devtools/design-md-ui-style/README|학습 경로]]
