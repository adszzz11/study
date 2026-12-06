---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 | 답하기 좋은 질문 | 적용 시 고려점 |
|---|---|---|
| `DESIGN.md` | 이 오류 상태에 어떤 규칙을 적용하는가? | 조건과 예외를 읽고 같은 사례를 재현할 수 있어야 한다. 문서와 구현이 바뀌면 함께 검토한다. |
| 기존 화면 참조 | 비슷한 화면은 현재 어떻게 동작하는가? | 실제 동작을 바로 볼 수 있다. 두 화면이 다르면 어떤 동작을 공통 기준으로 삼을지 합의해야 한다. |
| 공용 component·design token | 합의한 값과 동작을 어디에서 재사용하는가? | 구현의 반복을 줄인다. component 또는 token을 선택하는 조건은 문서에 적는다. |
| `diagram-design` | 화면, 서버, 데이터베이스는 어떻게 연결되는가? | 제공 영상에서는 앱 구조를 HTML 파일 하나에 담는 예시로 소개된다. 구조를 보면서 화면 규칙을 적용할 위치를 찾을 수 있다. |

폼의 오류를 예로 들면 기존 화면 두 개에서 차이를 관찰하고, `DESIGN.md`에 표시 조건을 기록한 다음, 공용 입력 component에서 동작을 재사용할 수 있다. Storybook을 쓰는 프로젝트에서는 field error와 form error를 각각 story로 만들어 화면 리뷰에서 재현할 수 있다.

## Related Notes

- [[tech/devtools/design-rules-management/README|학습 경로]]

## Sources

- 제공 dossier의 영상 「12월 6일 GitHub 주간 스타 TOP 5」 (diagram-design 소개, 원본 URL 미확인)
- 공용 component 상태 재현 · [Storybook · How to write stories](https://storybook.js.org/docs/writing-stories)
