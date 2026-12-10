---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 항목 | 빠른 참조 |
| --- | --- |
| 변경 파일 | `skills/.system/skill-installer/SKILL.md` 30행 |
| 설치 후 안내 | 예시. “설치했습니다. 다음 턴부터 이 skill을 사용할 수 있습니다.” |
| 동작 근거 | 커밋 설명에 따르면 Codex runtime이 턴 사이에 skill catalog를 갱신한다. |
| 검증 기록 | `git diff --check` 수행, 실행 테스트 생략 |
| Bundled copy | 관련 변경 `openai/codex#29768` |

## 실습 체크리스트

- [ ] 턴 1에서 설치 성공을 확인했다.
- [ ] 설치 응답에 다음 사용자 턴이라는 시점이 드러난다.
- [ ] 같은 대화의 턴 2에서 skill 작업을 요청하고 사용 근거를 기록했다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
