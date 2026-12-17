---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex 0.179.0 릴리스 분석

> **한 줄 정의**: `rust-v0.179.0`은 Codex의 터미널 UI(TUI)에서 대화와 Cloud 작업을 관리하는 기능을 확장하고, 연결 복구·실행 권한·요청 비용을 다듬은 릴리스다.

## Overview

- **TUI**에서 초안을 보존한 채 사이드바를 숨기고, transcript에서 텍스트를 복사하거나 링크를 열고 개별 명령 기록을 펼칠 수 있다.
- **Cloud**는 multi-backend 지원을 기본 활성화했다. Agents overview의 작업 고정과 재연결 후 중복·부분 응답 처리도 개선했다.
- **MCP**의 일시적인 HTTP 초기화 실패는 이후 턴에서 재시도한다. **App-server**는 새 TUI 세션의 권한을 결정하며, 샌드박스 밖 명령 재시도에는 별도 승인이 필요하다.
- **성능과 플랫폼** 측면에서 Responses HTTP 연결을 재사용하고 TUI 시작 오버헤드를 줄였다. Linux ARM64 번들에는 정적 링크된 `ripgrep`이 포함된다.

## Learning Path

- [ ] [[tech/devtools/codex-179-release/01-overview|Overview]]에서 릴리스 변경을 기능별로 파악한다.
- [ ] [[tech/devtools/codex-179-release/02-ecosystem|Ecosystem]]에서 TUI 경로와 수동 대안을 비교한다.
- [ ] [[tech/devtools/codex-179-release/03-references|References]]에서 변경 근거를 찾는다.
- [ ] [[tech/devtools/codex-179-release/04-learning/01-getting-started|시작하기]]에서 초안과 transcript를 다룬다.
- [ ] [[tech/devtools/codex-179-release/04-learning/02-deep-dive|Deep dive]]에서 Cloud·MCP 복구, 권한, 성능을 점검한다.
- [ ] [[tech/devtools/codex-179-release/05-projects|Projects]]에서 팀 파일럿과 업그레이드 검증을 설계한다.
- [ ] [[tech/devtools/codex-179-release/cheatsheet|Cheatsheet]]로 단축키와 확인 항목을 복습한다.

## When To Use

- 여러 Cloud 작업을 터미널에서 오가며, 대화와 관련 실행 기록을 다시 찾아볼 때.
- MCP 서버의 일시적 시작 장애가 후속 턴에서 복구되는지 확인할 때.
- 업그레이드 전후의 승인 이벤트, TUI 시작 시간, 플랫폼별 동작을 비교할 때.

## When Not To Use

- 한 번 실행하고 끝나는 비대화형 작업에는 TUI 탐색과 pin 기능을 평가할 필요가 적다.
- 공유 섹션이 없는 환경에서 팀 전체가 같은 pin 상태를 봐야 한다면 별도의 공유 작업 목록이 필요하다.
- 속도 개선 폭이나 다른 제품과의 성능 차이를 수치로 판단하려면 동일 조건의 별도 벤치마크가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/openai-codex-agent/README|OpenAI Codex]]

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
