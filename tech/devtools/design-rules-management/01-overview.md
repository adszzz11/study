---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

`DESIGN.md`는 버튼, 입력 필드, 화면 상태처럼 프로젝트에서 반복되는 디자인 결정을 Markdown으로 기록한다. 구현 요청이나 코드 리뷰에서 관련 규칙을 직접 참조할 수 있다.

## Why

로그인 화면은 오류를 입력 필드 아래에 표시하고 계정 설정 화면은 폼 상단에 표시한다면, 다음 화면의 구현자는 어느 쪽을 따라야 할지 판단해야 한다. “일관된 오류 처리를 한다”는 문장만으로는 리뷰 결과도 달라질 수 있다. “한 필드의 검증 오류는 해당 필드 바로 아래에 표시한다”라고 쓰면 오류를 재현해 표시 위치를 확인할 수 있다.

## 핵심 특징

| 구성 | 담을 내용 | 폼 규칙 예시 |
|---|---|---|
| 적용 범위 | 화면, component, 변경 유형 | 새 폼과 이번에 수정하는 기존 폼에 적용한다. |
| 공통 값 | 색, 간격, typography의 기준 | 필드 사이 간격에는 공용 폼 간격 token을 사용한다. |
| Component 규칙 | 반복 요소의 역할과 배치 | 폼의 기본 제출 동작에 primary button을 사용한다. |
| 상태별 동작 | loading, empty, error, disabled의 조건과 전환 | 제출 요청 중에는 제출 버튼을 disabled로 표시한다. |
| 예외와 검증 | 예외 조건과 리뷰에서 재현할 사례 | 여러 필드에 걸친 오류는 폼 상단에 표시한다. |

```text
규칙 확인 → 구현 → 리뷰 → 규칙 또는 구현 갱신
```

공용 component나 design token을 사용한다면 문서에 선택 조건과 해당 구현의 위치를 적는다. 규칙을 고칠 때는 적용 대상과 전환 시점도 기록해, 기존 화면의 차이가 합의된 예외인지 확인할 수 있게 한다.

## Related Notes

- [[tech/devtools/design-rules-management/README|학습 경로]]

## Sources

- 제공 dossier의 영상 「12월 6일 GitHub 주간 스타 TOP 5」 00:15 (원본 URL 미확인)
- 공개 DESIGN.md 작성 예시 · [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
