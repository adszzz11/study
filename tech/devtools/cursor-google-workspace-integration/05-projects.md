---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

| 프로젝트 | 입력과 결과물 | 완료 기준 |
|---|---|---|
| 변경 요청을 구현 브리프로 정리 | Gmail 요청 스레드와 Drive 요구사항 문서를 읽고 구현 항목과 미결 질문을 작성한다. | 각 요구사항에 원본 링크나 식별자가 붙어 있고, 자료가 충돌하는 항목은 양쪽 근거와 함께 미결 질문에 남긴다. |
| 검토 회의 준비 메모 | Calendar 검토 일정과 관련 Drive 문서로 안건과 사전 확인 사항을 정리한다. | 일정의 제목·시각·참석자를 대조해 올바른 회의로 연결한다. 확인된 사실과 회의에서 결정할 항목을 따로 표시한다. |
| 릴리스 검토용 슬라이드 초안 | 확정된 변경 사항과 근거 자료로 슬라이드별 제목·핵심 문장·출처를 작성한다. | 발표 범위가 원본과 일치한다. Slides 생성 기능을 확인해 파일을 만들었다면 생성된 파일의 내용과 출처도 대조한다. |

```text
구현 항목: <작업과 기대 결과>
근거: <Gmail 스레드 또는 Drive 문서 링크와 근거 문장>
미결 질문: <충돌한 내용과 결정에 필요한 정보>
```

플러그인에서 필요한 동작을 검증할 수 없다면 Workspace 앱에서 테스트 원본을 확인해 같은 결과물을 작성한다.

## Sources

- 제공 자료의 영상 「Orca가 1위에 오른 주간 GitHub TOP 10」 00:10. 원본 URL은 자료에 포함되어 있지 않다.
- Calendar API 개요. https://developers.google.com/workspace/calendar/api/guides/overview
- Slides API 개요. https://developers.google.com/workspace/slides/api/guides/overview
