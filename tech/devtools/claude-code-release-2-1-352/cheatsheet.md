---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.352 Cheatsheet

| 목적 | 명령 또는 설정 |
|---|---|
| 버전 확인 | `claude --version` |
| Stacked branch 리뷰 | `/code-review --stack` |
| 해당 branch PR에 finding 게시 | `/code-review --stack --comment` |
| 세션에 추가된 repository의 diff 보기 | `/add-dir` 후 `/diff`의 repository 탭 선택 |
| MCP 서버 로그인 | `/mcp`의 OAuth |
| MCP 정책을 repository 인자에 적용 | `deny` 또는 `ask` 배열에 `mcp__github__create_pull_request(repo:acme*)` 추가 |
| 관리형 marketplace 사본으로 plugin 이전 | `pluginRedirects` |
| macOS sandbox에서 localhost 포트 허용 | `sandbox.network.allowLocalPorts` |
| 허용된 host로 향하는 Node 네트워크 호출 재시도 | `NODE_USE_ENV_PROXY=1` |
| 기존 세션을 백그라운드 사본으로 재개 | `claude --bg --resume <id>` |
| 모든 백그라운드 작업 비활성화 | `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1` |
| Claude apps gateway의 모델 목록 보기 | `/model` |
| 기존 Opus·Sonnet 모델 유지 | `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` |
| 지원 환경에서 빠른 실행 요청 | `/fast` |
| OTel에 MCP tool·skill·plugin 이름 기록 | `OTEL_LOG_TOOL_NAMES` |

- `PostToolUse`의 출력 없는 성공을 받은 뒤에는 백그라운드 작업의 종료와 최종 출력을 별도로 확인한다.
- Self-hosted runner는 `WARNING` 줄의 `NOT delivered` 또는 `never acked`를 감시한다. `EnterWorktree`가 거부하는 경로에는 `cd` 또는 wrapper의 `--add-dir <path>` 대안을 검토한다.
- 구독 프록시는 `/v1/messages` prefix를 매칭한다. 릴리스가 예고한 전체 유료 구독 확대 시점은 2027년 1월 5일 또는 그 이후다.

[[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
