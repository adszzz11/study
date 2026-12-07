---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

`DESIGN.md`는 UI에서 어떤 값을 어디에 적용하는지 설명하는 Markdown 문서다. 예를 들어 강조색과 함께 “설정 편집 화면에서 변경 사항을 확정하는 저장 버튼에 적용한다”라고 적으면 새 화면에서 같은 역할을 찾을 수 있다.

## Why

- 색상 견본은 색을 고르는 데 쓰인다. 사용 조건을 함께 적으면 저장과 취소가 나란히 있을 때 어느 버튼을 강조할지 판단할 수 있다.
- 같은 역할의 버튼이 화면마다 다르게 보이면 문서와 구현을 대조한다. 기존 규칙으로 판단할 수 있으면 구현을 맞추고, 화면의 요구가 기존 규칙에 담기지 않았으면 적용 조건을 보완한다.

## 핵심 특징

| 층 | 기록할 내용 | 검토 질문 |
| --- | --- | --- |
| 스타일 값 | 색상값, 필요에 따라 서체와 간격 | 구현에 쓸 값을 정확히 찾을 수 있는가? |
| 의미와 적용 규칙 | `text`, `surface`, `primary-action`의 역할과 적용 범위 | 색이 바뀐 뒤에도 어느 요소에 적용할지 판단할 수 있는가? |
| 화면과 상태 예시 | 저장·취소, 입력 오류, 비활성 버튼 | 기본과 예외 상태에서 어떤 표현을 선택할지 알 수 있는가? |

이 세 층은 dossier를 바탕으로 구성한 실습용 구조다. 구현을 연결할 때는 `primary-action` 옆에 `--color-primary-action`처럼 실제 참조 이름을 적고, 값의 수정 위치를 정한다.

## Sources

- 영상 요약은 `00:24`·`00:29`를 색상과 스타일 예시의 참고 시점으로 제시한다. 색상값, 문서 구조, 적용 코드, schema와 자동화 동작은 요약에서 확인할 수 없다. 원본 URL은 제공되지 않았다.
- CSS에서 이름으로 값을 선언하고 참조하는 방식은 MDN 가이드를 참고한다. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties

[[tech/devtools/design-md-ui-style/README|학습 경로]]
