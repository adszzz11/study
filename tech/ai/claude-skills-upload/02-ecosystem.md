---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

같은 출시 검토 덱을 만들 때, 근거 표와 차트의 규칙을 어디에 두고 누가 검토할지 비교한다.

| 방식 | 적합한 상황 | 운영 및 검토 부담 |
| --- | --- | --- |
| **Claude Skills 업로드** | 여러 출시안을 같은 규칙으로 반복 검토할 때 | 업로드 후 새 주제에서도 출처 연결과 `?` 표기가 재현되는지 확인한다. |
| **Claude에 매번 프롬프트 입력** | 일회성이거나 비교 기준이 자주 바뀔 때 | 조사 조건, 근거 표 열, 누락 처리 규칙을 요청마다 명시한다. |
| **Spreadsheet와 슬라이드 템플릿** | 여러 검토자가 수치와 원자료를 직접 대조할 때 | 수치를 바꾸면 근거 표, 차트, 요약이 함께 갱신됐는지 확인한다. |

예를 들어 같은 표를 두 차례 시장 조사에 반복 적용하려면 Skills 방식의 재현성을 시험한다. 두 조사에서 모집단과 산정 기준이 크게 다르면 각 요청에서 조건을 명시하는 방식도 적합하다. 수치가 자주 정정되고 여러 사람이 산식을 확인해야 한다면 Spreadsheet에 근거를 모으고 슬라이드와 동기화한다.

[[tech/ai/claude-skills-upload/README|학습 홈]]

## Sources

- 제공 dossier의 Skills 시연과 대안 비교. 영상 URL 미확인.
- Claude Skills 공식 개요. <https://support.claude.com/en/articles/12512176-what-are-skills>
