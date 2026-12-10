---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 비교 대상 | 설치 후 안내 | 확인 근거 |
| --- | --- | --- |
| `openai/skills` 변경 전 | Codex를 재시작하라고 안내한다. | diff에서 삭제된 고정 문구 |
| `openai/skills` 변경 후 | 사용자의 다음 턴에 새 skill을 사용할 수 있다고 안내한다. | diff에 추가된 지시문과 턴 사이의 catalog 갱신을 설명하는 커밋 메시지 |
| Codex bundled copy | Codex에 포함된 installer에서 대응 문구를 확인할 수 있다. | 커밋 설명이 관련 PR로 `openai/codex#29768`을 지목한다. |

두 사본을 비교할 때는 각각의 ref와 `SKILL.md` 문구를 기록한다. 특정 배포본에 적용됐는지는 해당 릴리스에 포함된 사본에서 확인한다. 이 비교는 커밋이 가리키는 두 사본을 다루며, 다른 제품을 비교할 설치·갱신 자료는 제공된 출처에 없다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
- 관련 변경의 위치. [openai/codex PR #29768 · Codex bundled copy](https://github.com/openai/codex/pull/29768)
