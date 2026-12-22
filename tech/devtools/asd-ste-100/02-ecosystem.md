---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 방식 | 제어 대상 | 선택 기준 |
|---|---|---|
| ASD-STE-100 | 영어 기술 문서의 어휘·의미·문장 표현 | 공통 언어 규칙으로 지시문을 작성하고 검토해야 할 때 |
| Plain Language | 독자가 정보를 찾고 이해하고 사용할 수 있는지 | 사용자 안내에서 독자와 목적에 맞춰 표현을 유연하게 조정할 때 |
| 제품별 style guide와 termbase | 부품명, UI 용어, 문체 | 팀과 제품 변형 간 공식 명칭을 통일할 때 |
| DITA | 콘텐츠 구조·재사용·배포 | 여러 매뉴얼에서 절차를 재사용할 때. 개별 문장의 작성 기준으로 STE를 병행할 수 있다. |
| Vale 같은 prose linter | 구성한 어휘·표현 패턴 | 작성기나 CI에서 반복되는 문서 문제를 자동으로 표시할 때 |

제품별 termbase에 대표 명칭과 기존 변형을 기록하면 linter의 입력으로 사용할 수 있다. DITA에서는 재사용한 단계가 각 제품 맥락에서 같은 선행 조건을 갖는지 검토한다. 검사 도구의 STE 지원 범위는 내장 규칙, 사용자 설정, 적용 판본을 확인한 뒤 판단한다.

## Related Notes

- [[tech/devtools/asd-ste-100/README|ASD-STE-100 학습 경로]]

## Sources

- [ASD-STE100 공식 사이트](https://www.asd-ste100.org/)
- [PlainLanguage.gov 가이드라인](https://www.plainlanguage.gov/guidelines/)
- [OASIS DITA Technical Committee](https://www.oasis-open.org/committees/dita/)
- [Vale 문서](https://vale.sh/docs/)
- 원문에서 확인할 항목은 [[tech/devtools/asd-ste-100/03-references|References]]에 정리했다.
