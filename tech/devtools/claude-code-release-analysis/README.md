---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.347 릴리스 분석

> **한 줄 정의**: Claude Code v2.1.347은 코드 리뷰 평가, 세션 연속성, 실행 권한, MCP 및 엔터프라이즈 운영을 개선하고 기존 자동화에 영향을 주는 호환성 변경을 포함한 릴리스다.

## Overview

`/compact` 직후 새 요청이 이전 작업을 계속하라는 지시로 처리되고, `/rewind`로 제거한 메시지가 시작한 에이전트가 남아 실행되며, VS Code에서 코드 되돌리기가 저장 전 편집까지 지우는 문제가 수정됐다. 세션을 이어가거나 되돌린 뒤에는 대화, subagent, 에디터 버퍼의 상태를 각각 확인할 수 있다.

| 영역 | 핵심 변경 | 적용 전 확인할 항목 |
|---|---|---|
| 리뷰 | 유료 플랜의 `/eval-builder` 베타로 과거 PR에서 `REVIEW.md` 변경을 평가 | 같은 PR과 diff로 비교했는가? 스택의 검토 범위를 명시했는가? |
| 권한·설정 | `xargs` 경유 Bash 권한, `CLAUDE_CONFIG_DIR`의 전역 지침 로딩, TLS 인증서 조건 변경 | CI에서 승인 없이 완료되는가? 기존 지침과 사내 CA 체인이 여전히 유효한가? |
| 운영 | MCP tasks 지원 확대, gateway `400` 복구 방식 및 OpenTelemetry 속성 변경 | 실제 사용하는 클라이언트에서 동작하는가? 대시보드가 새 필드를 처리하는가? |

## Learning Path

- [ ] [[tech/devtools/claude-code-release-analysis/01-overview|Overview]] · 변경 배경과 주요 동작 파악
- [ ] [[tech/devtools/claude-code-release-analysis/02-ecosystem|Ecosystem]] · CLI, IDE, CI, cloud 실행 경로 비교
- [ ] [[tech/devtools/claude-code-release-analysis/03-references|References]] · 공식 릴리스 노트에서 검증할 항목 찾기
- [ ] [[tech/devtools/claude-code-release-analysis/04-learning/01-getting-started|시작하기]] · 리뷰 범위와 규칙 변경 효과 비교
- [ ] [[tech/devtools/claude-code-release-analysis/04-learning/02-deep-dive|Deep Dive]] · 권한, 세션 복원, MCP 동작 검증
- [ ] [[tech/devtools/claude-code-release-analysis/05-projects|Projects]] · 팀 리뷰, CI 업그레이드, 운영 대시보드 적용
- [ ] [[tech/devtools/claude-code-release-analysis/cheatsheet|Cheatsheet]] · 명령과 호환성 변경 빠른 확인

## When To Use

- Graphite 또는 git-town 스택에서 리뷰 범위를 고정하고 팀의 `REVIEW.md` 규칙을 조정할 때
- `claude -p`, Agent SDK, GitHub Actions 또는 self-hosted runner를 v2.1.347로 올리기 전에 staging에서 검증할 때
- VS Code에서 세션 재개, rewind, 저장 전 편집 보존을 점검할 때

## When Not To Use

- 여러 coding agent의 리뷰 품질이나 성능을 비교하려는 경우에는 동일한 PR과 평가 기준으로 수집한 측정 자료가 필요하다.
- 유료 플랜 베타를 사용할 수 없는 환경에서는 `/eval-builder` 실습 대신 같은 diff에 대한 수동 리뷰 비교를 사용한다.
- 무인 실행에서 MCP 제공 skill 베타가 필수라면 `claude -p`는 지원 범위 밖이다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code Setup]] · 실행 환경, 지침, 권한과 MCP 기본 구성

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
