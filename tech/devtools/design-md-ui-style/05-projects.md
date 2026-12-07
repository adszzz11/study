---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 적용 방법 | 완료 기준 |
| --- | --- | --- |
| 신규 모바일 UI | 목록·상세 화면을 만들고 텍스트, 배경, 기본 동작을 `DESIGN.md`에 기록한다. 목록의 추가 버튼과 상세의 저장 버튼이 각 화면의 우선 동작인지 판단한다. | 두 화면에 같은 역할 규칙을 적용하고 각각의 비활성 상태를 설명할 수 있다. |
| 기존 UI 스타일 정리 | 화면별 버튼과 입력 필드의 값을 수집하고 역할과 상태별로 묶는다. | 같은 역할인데 표현이 다른 사례에 대해 값을 통일할지, 조건을 추가할지 결정한다. |
| 코드와 스타일 문서 연결 | 각 역할에 해당하는 CSS custom property 또는 design token 이름과 수정 위치를 적는다. | 강조색 변경 전후 두 화면을 비교해 변경 대상과 기존 표현이 유지되는 대상을 확인한다. |

## 검토에 남길 기록

- **규칙** · 역할, 적용 조건, 대표 화면과 예외 상태.
- **구현** · 값의 수정 위치와 사용 중인 변수명 또는 토큰명.
- **결과** · 변경 전후 화면에서 확인한 요소, 관찰한 차이, 규칙을 보완한 이유.

## Sources

- CSS 구현에서 값을 공유하는 방법. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties
- Design Tokens Community Group 자료. https://www.w3.org/community/design-tokens/

[[tech/devtools/design-md-ui-style/README|학습 경로]]
