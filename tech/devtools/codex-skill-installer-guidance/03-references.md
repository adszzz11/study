---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# References

| 근거 | 읽을 위치 | 확인할 내용 |
| --- | --- | --- |
| 직접 변경 | 커밋의 `skills/.system/skill-installer/SKILL.md` diff | 30행의 재시작 안내가 다음 사용자 턴 안내로 교체됐다. |
| 변경 배경 | 커밋 메시지의 `Why` | Codex가 턴 사이에 skill catalog를 갱신한다는 설명이 있다. |
| 검증 기록 | 커밋 메시지의 `Validation` | `git diff --check`를 기록했고 지시문 변경에 대한 실행 테스트는 생략했다. |
| 대응 사본 | 커밋 메시지의 `Related` | Codex bundled copy의 관련 PR 번호를 확인할 수 있다. |

커밋은 카탈로그의 내부 갱신 방식, 설치한 턴에서의 사용 가능 여부, 배포 버전을 명시하지 않는다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- 위 diff와 커밋 메시지의 원문. [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
- 커밋에서 참조한 bundled copy 관련 변경. [openai/codex PR #29768 · Codex bundled copy](https://github.com/openai/codex/pull/29768)
