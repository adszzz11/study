---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.346의 세션 일관성, 실행 경계, 관측성

> **한 줄 정의**: Claude Code v2.1.346은 세션 중단·재개와 편집 중 상태 보존을 개선하고, sandbox·자동화·OpenTelemetry의 동작을 바꾼 릴리스다.

## Overview

- **세션 일관성** · 백그라운드 세션 삭제 후 공유 worktree를 보존하고, 터미널 승인 시 사용자가 편집한 VS Code diff를 유지한다. Cloud와 self-hosted 세션에서는 Stop 이후 이전 메시지와 자체 주기의 `/loop`가 다시 동작하던 문제를 수정했다.
- **실행 경계** · Linux sandbox는 시스템 `bwrap`과 `socat`을 선택한다. `claude -p`의 `text`·`json` 출력에서는 skill이나 custom command의 prompt 구성 실패가 종료 코드 `1`로 전달된다.
- **관측성** · 실패한 turn의 OpenTelemetry span status가 `error`로 기록된다. Self-hosted runner는 큐 대기 시간과 환경 secret 만료 신호를 제공한다.

## Learning Path

- [ ] [[tech/devtools/claude-code-release-2-1-346/01-overview|Overview]]에서 저장소, 대화, 실행 상태의 변경 범위를 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/02-ecosystem|Ecosystem]]에서 팀이 사용하는 실행 환경을 찾는다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/03-references|References]]에서 릴리스 원문과 적용 조건을 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/04-learning/01-getting-started|시작하기]]에서 중단·요약·편집 보존을 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/04-learning/02-deep-dive|Deep Dive]]에서 종료 코드, trace, MCP, sandbox를 점검한다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/05-projects|Projects]]에서 팀 환경에 맞는 검증을 수행한다.
- [ ] [[tech/devtools/claude-code-release-2-1-346/cheatsheet|Cheatsheet]]를 업그레이드 점검에 활용한다.

## When To Use

- 여러 Claude Code 세션이나 사용자가 같은 프로젝트를 편집할 때 세션 삭제, 승인, Rewind의 범위를 확인할 때.
- Linux sandbox나 `claude -p` 기반 CI의 업그레이드 전후 동작을 비교할 때.
- OpenTelemetry 경보와 self-hosted runner의 대기 시간, 자격 증명 문제를 점검할 때.

## When Not To Use

- 여러 버전의 누적 변경을 검토할 때는 현재 배포 버전부터 목표 버전까지의 릴리스 노트가 필요하다.
- 제품 도입을 위해 GitHub Copilot과 가격, 배포 방식, 성능을 비교할 때는 각 제품의 공식 문서와 별도 평가가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code 설정]]

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
