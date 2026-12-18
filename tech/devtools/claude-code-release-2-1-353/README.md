---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.353의 세션 신뢰성, 권한 제어, MCP 확장

> **한 줄 정의**: Claude Code v2.1.353은 MCP 서버의 Skills를 정식 제공하고, 여러 turn에 걸친 자동화 결과와 세션 복구, sandbox 및 권한 제어의 일관성을 개선한 릴리스다.

## Overview

- **CLI·SDK** — Background work가 후속 turn을 시작하면 `claude -p`의 JSON에 이전 답변이 `earlier_results`로 담긴다. 후속 turn의 `structured_output` 누락과 fallback model 전환 중 빈 결과도 수정됐다.
- **MCP·Mods** — 서버 제공 Skills가 GA에 도달했다. Mods에서 app-only 도구를 호출할 수 있고 HTTP 재연결과 tool list 갱신이 개선됐다.
- **세션·파일** — Cloud와 Remote Control의 workflow가 재시작 뒤 이어질 수 있다. 체크포인트가 없는 대화로 `/resume`한 뒤 `/rewind`가 이전 대화의 파일을 건드리는 문제를 수정했다.
- **권한·sandbox** — 차단 프롬프트를 거부하고 다음 요청으로 넘어갈 수 있다. Auto mode에 표시되는 차단 규칙과 MCP hook 장애 시 동작도 바뀌었다.

## Learning Path

- [ ] [[tech/devtools/claude-code-release-2-1-353/01-overview|Overview]]에서 결과 전달, 세션 복구, 권한 변경을 파악한다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/02-ecosystem|Ecosystem]]에서 실행 방식과 통합 경로를 비교한다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/03-references|References]]에서 변경의 적용 조건을 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/04-learning/01-getting-started|시작하기]]에서 단일 turn JSON 기준선을 만든다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/04-learning/02-deep-dive|Deep Dive]]에서 후속 turn, MCP 재연결, 파일 복구를 실습한다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/05-projects|Projects]]에서 팀 환경에 맞는 검증 과제를 고른다.
- [ ] [[tech/devtools/claude-code-release-2-1-353/cheatsheet|Cheatsheet]]에서 명령과 판정 기준을 찾아본다.

## When To Use

- `claude -p` 또는 SDK 결과를 CI나 내부 서비스에서 소비하고 있으며, background work나 model fallback이 발생하는 환경을 테스트할 때.
- MCP Skills를 배포하거나 Mod에서 app-only 도구를 호출하고, HTTP MCP 서버의 연결 복구를 점검할 때.
- 팀이 Remote Control, sandbox 정책, custom gateway 또는 self-hosted runner를 운영하며 v2.1.353 업그레이드 영향을 검토할 때.

## When Not To Use

- 외부 코딩 도구를 기능, 비용, 성능 기준으로 선정할 때는 후보별 공식 자료와 동일 조건의 평가 결과가 필요하다.
- Custom gateway나 managed policy의 운영 변경을 승인할 때는 실제 배포 환경의 인증, sandbox 승인, runner 호환성 검증 결과가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-dynamic-workflows/README|Claude Dynamic Workflows]]
- [[tech/devtools/claude-mod/README|Claude Mod]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
