---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 과제 | 수행 내용 | 완료 기준 |
| --- | --- | --- |
| 설치 후 안내 회귀 점검 | 설치에 성공한 응답들을 비교한다. 다른 표현의 응답도 평가 대상에 넣는다. | 다음 사용자 턴을 명시하고 재시작을 요구하지 않는지를 기준으로 응답별 결과를 기록했다. |
| 설치부터 첫 사용까지 수용 점검 | 한 대화에서 설치와 첫 사용을 각각 한 턴에 실행한다. | 설치 결과, 안내 원문, 다음 턴의 사용 근거를 한 기록에서 추적할 수 있다. 불일치가 있으면 확인이 필요한 단계를 표시했다. |
| 원본과 bundled copy 비교 | 두 사본에 접근할 수 있는 환경에서 해당 ref의 설치 후 지시문을 나란히 읽는다. | 두 사본의 ref와 문구, 약속하는 사용 가능 시점, 배포 상태의 확인 여부를 표에 기록했다. |

회귀 점검에는 [[tech/devtools/codex-skill-installer-guidance/04-learning/02-deep-dive|판정 기준]]을, 수용 점검에는 [[tech/devtools/codex-skill-installer-guidance/04-learning/01-getting-started|실습 기록 양식]]을 사용할 수 있다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
- 대응 사본을 찾을 때 참고하는 변경. [openai/codex PR #29768 · Codex bundled copy](https://github.com/openai/codex/pull/29768)
