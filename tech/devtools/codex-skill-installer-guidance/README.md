---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Skill Installer의 설치 후 안내와 턴 간 카탈로그 갱신

> **한 줄 정의**: `openai/skills`의 커밋 `49f948f`는 Codex Skill Installer가 설치한 skill을 사용자의 다음 턴부터 쓸 수 있다고 안내하도록 `SKILL.md` 한 줄을 바꿨다.

## Overview

Codex는 턴 사이에 skill catalog를 갱신한다. 기존 설치 후 안내는 이 동작이 도입되기 전에 작성돼, 설치가 성공해도 사용자에게 Codex를 재시작하라고 했다. 새 지시문은 설치를 마친 턴에서 다음 사용자 턴의 사용 가능 시점을 알리도록 한다.

공개 diff에는 Markdown의 지시문 변경 한 줄이 있고, 턴 간 갱신은 커밋 설명에 근거한다. 설치 성공, 안내 정확성, 다음 턴에서의 실제 사용 여부는 각각 확인할 수 있다.

## Learning Path

- [ ] [[tech/devtools/codex-skill-installer-guidance/01-overview|Overview]]에서 변경된 지시문과 runtime 동작 구분하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/02-ecosystem|Ecosystem]]에서 변경 전후 안내와 bundled copy 비교하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/03-references|References]]에서 diff와 커밋 설명의 근거 확인하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/04-learning/01-getting-started|시작하기]]에서 설치와 첫 사용을 두 턴으로 실습하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/04-learning/02-deep-dive|Deep Dive]]에서 안내와 skill 사용 결과를 따로 판정하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/05-projects|Projects]]에서 회귀 점검과 수용 점검 설계하기
- [ ] [[tech/devtools/codex-skill-installer-guidance/cheatsheet|Cheatsheet]]에서 파일 경로와 검증 기준 복습하기

## When To Use

- Skill Installer가 설치 완료 후 어떤 행동을 안내해야 하는지 검토할 때
- 같은 Codex 대화에서 설치 턴과 첫 사용 턴을 구분해 점검할 때
- 원본 installer와 Codex bundled copy가 같은 사용 가능 시점을 안내하는지 비교할 때

## When Not To Use

- 특정 Codex 릴리스에 이 지시문이 포함됐는지 판단할 때는 해당 릴리스의 소스를 확인한다.
- 같은 턴에서 새 skill이 사용 가능한지, 카탈로그를 내부적으로 어떻게 갱신하는지 판단할 때는 runtime 코드나 관찰 기록이 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills 생태계]] — `SKILL.md`와 skill 패키지 구조

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
