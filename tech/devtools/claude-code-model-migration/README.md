---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.354 모델 전환과 실행 안정성

> **한 줄 정의**: Claude Code v2.1.354는 Opus·Sonnet 5.6을 도입하면서 provider별 모델 선택 규칙과 agent 실행, 구조화 출력, worktree 보존 동작을 정비한 릴리스다.

## Overview

- Opus·Sonnet 5.6은 대부분의 환경에서 각 모델 계열의 기본값이 된다. 계정에 저장한 5.5 선택은 이동하며 설정에 고정한 model ID는 유지된다. 5.6의 effort는 `medium`에서 시작하고 기존 auto-compact window는 이관되지 않는다.
- Enterprise의 모델 허용 상태와 세션 기본값은 각각 확인한다. Gateway allowlist, quota, Bedrock endpoint·region, fast mode, 데이터 보존 조건도 모델 전환 결과에 영향을 준다.
- `claude -p`에서는 JSON Schema 출력, 종료 상태, background 결과 수집을 각각 확인한다. Worktree를 사용하는 agent는 재개와 세션 삭제 전후에 변경이 어느 checkout에 남는지 확인한다.

## Learning Path

- [ ] [[tech/devtools/claude-code-model-migration/README|학습 범위 확인]]
- [ ] [[tech/devtools/claude-code-model-migration/01-overview|Overview]]에서 모델 전환과 실행 변경을 파악한다.
- [ ] [[tech/devtools/claude-code-model-migration/02-ecosystem|Ecosystem]]에서 내 provider에 적용되는 조건을 찾는다.
- [ ] [[tech/devtools/claude-code-model-migration/03-references|References]]에서 확인할 릴리스 항목을 찾는다.
- [ ] [[tech/devtools/claude-code-model-migration/04-learning/01-getting-started|시작하기]]에서 새 세션의 모델과 설정을 비교한다.
- [ ] [[tech/devtools/claude-code-model-migration/04-learning/02-deep-dive|Deep dive]]에서 headless 종료 조건과 worktree 격리를 검증한다.
- [ ] [[tech/devtools/claude-code-model-migration/05-projects|Projects]]에서 팀 환경의 전환 및 회귀 점검을 설계한다.
- [ ] [[tech/devtools/claude-code-model-migration/cheatsheet|Cheatsheet]]에 나온 명령과 설정으로 점검을 반복한다.

## When To Use

- Claude Code를 v2.1.354로 올리기 전에 provider별 모델 접근 권한, quota, 데이터 보존 조건을 확인할 때.
- `claude -p` 또는 workflow agent의 성공 판정, background 종료, worktree 보존을 회귀 검증할 때.

## When Not To Use

- 작업별 모델 품질, 지연시간, 세션당 비용을 결정하는 벤치마크가 필요할 때. 릴리스의 context와 단가는 비교 실측값을 제공하지 않는다.
- 조직의 ZDR 적용이나 현재 region의 모델 가용성을 확정해야 할 때. 조직 승인과 provider의 실제 배포·quota 상태를 확인한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-release-2-1-353/README|Claude Code v2.1.353]]

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
