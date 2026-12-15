---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.348의 세션 복구, 권한 처리, 실행 환경 변경

> **한 줄 정의**: Claude Code v2.1.348은 세션 재개와 코드 되감기의 상태 오류를 수정하고, hook·gateway·MCP 연동과 self-hosted runner의 실행 정책을 조정한 릴리스다.

## Overview

- **세션 복구** — `/compact` 직후 재개해도 이전 파일 백업을 유지한다. 사용자가 중지한 백그라운드 작업의 재시작과 cloud·Remote Control에서 저장되지 않은 rewind가 완료로 표시되던 문제도 수정했다.
- **권한과 자동 실행** — auto mode에서 계획 승인 직후 단계가 차단되거나 권한 hook에 언급된 파일의 첫 편집이 거부되던 문제를 수정했다. `claude -p`에는 managed hook 실패 경고와 손상된 설정의 opt-in 백업 복구가 추가됐다.
- **외부 연동** — v2.1.347에서 발생한 HTTP MCP 도구 유실, beta header 관련 gateway·proxy의 `403`, auto mode의 과다 재전송을 수정했다.
- **Self-hosted runner** — workspace trust가 없는 Git 읽기와 `--nested-model-access`의 동작이 바뀌었다. Git filter, wrapper, partial clone과 server-managed settings를 사용하는 팀은 적용 전에 작업 흐름을 검증한다.

## Learning Path

- [ ] [[tech/devtools/claude-code-release-2-1-348/01-overview|Overview]] — 상태 전환별 결함과 변경점 파악
- [ ] [[tech/devtools/claude-code-release-2-1-348/02-ecosystem|Ecosystem]] — 터미널, 배치, IDE, 원격 실행 환경 비교
- [ ] [[tech/devtools/claude-code-release-2-1-348/03-references|References]] — 공식 릴리스와 관련 문서 확인
- [ ] [[tech/devtools/claude-code-release-2-1-348/04-learning/01-getting-started|시작하기]] — 첨부 hook, 세션 재개와 rewind 확인
- [ ] [[tech/devtools/claude-code-release-2-1-348/04-learning/02-deep-dive|심화 실습]] — MCP, gateway, runner 검증
- [ ] [[tech/devtools/claude-code-release-2-1-348/05-projects|Projects]] — 배치, 통합, runner 검증의 완료 기준 정하기
- [ ] [[tech/devtools/claude-code-release-2-1-348/cheatsheet|Cheatsheet]] — 명령과 증상별 확인 지점 복습

## When To Use

- v2.1.347에서 단절 후 HTTP MCP 도구가 사라지거나 gateway·proxy 때문에 최신 모델 요청이 실패했을 때
- `/compact` 직후 세션을 재개하거나 cloud·Remote Control에서 파일을 되감는 흐름을 운영할 때
- `claude -p`의 hook 경고, 계정 전환, 설정 복구 동작을 배포 전에 점검할 때

## When Not To Use

- Server-managed settings 또는 Anthropic-managed Git 환경에서 nested model access가 필수라면 v2.1.348 적용을 보류한다.
- Workspace trust가 없는 runner에서 custom Git filter나 Git wrapper에 의존한다면 대표 저장소의 diff와 clone 준비를 검증할 때까지 일괄 적용을 보류한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code 설정]]
- [[tech/ai/model-context-protocol-mcp/README|Model Context Protocol (MCP)]]

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
