---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/orwell-writing-principles/README|조지 오웰의 글쓰기 원칙]]

| 접근법 | 검토 범위 | 적용 예와 판단 기준 |
| --- | --- | --- |
| 오웰의 원칙 | 문장의 상투어, 장황함, 불분명한 주체 | 장애 보고서에서 “조치 완료”를 실제 조치와 관찰 결과로 풀어 쓴다. |
| Plain Language | 독자가 정보를 찾고 이해하고 사용할 수 있는지 | 설정 안내의 첫 화면에서 대상 독자와 사전 조건을 찾고, 실행 순서를 따라갈 수 있는지 확인한다. |
| Controlled Language | 정해진 어휘와 구문이 일관된 해석을 돕는지 | Runbook에서 `restart`와 `reset`의 동작을 Glossary에 정의하고 절차 전체에서 같은 뜻으로 쓴다. |
| 편집 Linter | 자동으로 찾을 수 있는 문장 패턴과 용어 불일치 | Vale로 금지 표현이나 용어 변형을 표시한다. 빠진 조건과 단정의 근거는 사람이 검토한다. |

예를 들어 새 Runbook에서는 Plain Language 관점에서 사전 조건과 실행 절차의 배치를 검토한다. 용어집을 기준으로 명령을 설명하고, 각 문장에서 주체와 조건을 확인한다. Linter 결과는 반복 점검에 활용한다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
- ISO 24495-1:2023, *Plain language — Part 1: Governing principles and guidelines*. <https://www.iso.org/standard/78907.html>
- ASD-STE100, 기술 문서용 Controlled Language의 사례. <https://www.asd-ste100.org/>
- Vale, prose linter 문서. <https://vale.sh/docs/>
