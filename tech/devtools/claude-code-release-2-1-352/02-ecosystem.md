---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 실행 환경과 도구 비교

| 대상 | v2.1.352에서 관찰할 변경 | 검증 기준 |
|---|---|---|
| Claude Code CLI | Stacked review, 여러 repository의 `/diff`, `/mcp`의 일반 OAuth | Finding의 branch 귀속, diff 탭의 repository, 로그인 경로 |
| `claude -p`와 SDK | Headless·SDK 대화 재개 개선. `claude -p`에서 최종 응답이 비거나 끝부분만 남는 문제 수정. Rust 프로젝트의 `/claude-api`는 Anthropic SDK for Rust 사용 | 여러 단락이 모두 남는지, 빈 메시지나 작업 보고 후에도 이전 지시가 이어지는지 |
| VS Code·Claude Desktop·Remote Control·웹 | VS Code Manual mode와 편집 상태 복구 개선. Remote Control·VS Code·Desktop의 MCP 이벤트 구독에서 30분 종료 제거. 웹의 중단된 clone과 대기 중인 MCP 입력 폼 복구 개선 | 창 전환이나 재접속 후 편집 상태, 대기 입력, 이벤트 구독 유지 |
| Claude API·Bedrock·Vertex·Foundry·gateway | `claude --agent`의 모델 계열 fallback. Gateway가 한 번에 보내는 tool 입력에서 필수 인자가 누락되던 문제 수정 | 동일한 모델 계열로 요청했을 때 실제 모델 ID와 인자가 온전히 전달되는지 |
| GitHub Copilot | GitHub가 안내하는 별도의 AI coding agent | 같은 테스트 PR과 작업으로 finding 귀속, 인자별 승인 정책, 재접속 후 상태를 각각 비교한다. 기능 동등성은 이번 릴리스 자료로 판정할 수 없다. |

Claude apps gateway의 모델 기본값을 이전 버전으로 유지하려면 Opus는 `ANTHROPIC_DEFAULT_OPUS_MODEL`, Sonnet은 `ANTHROPIC_DEFAULT_SONNET_MODEL`로 지정한다. 모델 버전 fallback과 `/fast`의 표준 속도 전환은 로그의 서로 다른 항목으로 기록한다.

[[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
