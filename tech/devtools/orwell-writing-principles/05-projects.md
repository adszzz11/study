---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/orwell-writing-principles/README|조지 오웰의 글쓰기 원칙]]

| 프로젝트 | 산출물 | 검증 방법 |
| --- | --- | --- |
| 장애 보고서 재편집 | 관찰 사실, 원인 가설, 대응, 결과가 드러나는 보고서 | 독자가 원인의 확정 여부와 실제 조치 순서를 보고서만 읽고 설명한다. |
| Runbook 한 절 개선 | 발동 조건, 담당 역할, 실행 단계, 성공 확인, 중단 조건을 담은 절차 | 동료에게 정상 사례 하나와 중단 사례 하나를 주고, 각각 실행 여부와 근거 문장을 확인한다. |
| API 문서 용어 정리 | `timeout`, `retry`, `idempotency`를 정의한 Glossary와 요청 예시 | 독자가 응답을 받지 못했을 때 재시도 가능한 조건과 같은 키로 다시 요청했을 때의 효과를 설명한다. |

프로젝트 하나를 골라 수정 전 초안, 수정본, 검증 사례와 예상 판단을 준비한다. 동료가 실제로 내린 판단을 예상과 비교하고, 다른 판단을 유도한 문장을 다시 고친다.

## 작업 도구

- Markdown으로 문서를 편집하고 Git diff로 변경 전후의 의미를 대조한다.
- Glossary에 용어와 정의를 기록해 API 문서와 Runbook에서 일관되게 사용한다.
- Linter로 반복 표현과 용어 불일치를 찾아 편집할 문장을 좁힌다.
- 동료 리뷰와 실무 시나리오를 통해 주체, 조건, 근거가 유지되는지 확인한다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
- Vale, prose linter 문서. <https://vale.sh/docs/>
