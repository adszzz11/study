---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.352 개요

## What

Claude Code CLI 및 연결 환경의 릴리스다. 리뷰는 branch별, diff는 repository별, MCP 권한은 호출 인자별로 범위를 지정할 수 있다.

## Why

Stacked PR의 상위 branch에서 발견한 문제가 하위 branch에서 유입됐을 수 있다. Finding이 유입 branch의 PR에 붙으면 그 branch에서 수정하고 상위 PR에 반영하기 쉽다. MCP에서는 하나의 tool이 여러 repository에 접근할 수 있으므로 tool 이름만으로는 대상별 접근 정책을 표현하기 어렵다.

중단 시점도 중요하다. 시작된 명령이나 편집에 Esc를 누르면 이를 사용자 거부로 전달해 작업이 반복될 수 있었다. 새 메시지가 connector 작업을 끊을 때 이메일 발송 같은 동작이 반복되는 문제도 수정됐다. 대화 이력, 작업 상태, 최종 출력은 각각 확인해야 한다.

## 핵심 변경

| 영역 | 변경과 적용 조건 |
|---|---|
| 리뷰와 diff | `/code-review --stack`은 현재 branch와 그 아래 branch를 검토한다. `--comment`는 finding을 해당 PR에 남긴다. `/diff`는 `/add-dir`로 추가한 repository와 여러 repository를 가진 폴더에서 시작한 세션을 지원한다. |
| MCP와 plugin | MCP 인자 하나에 `deny`·`ask`를 적용할 수 있다. 관리형 `pluginRedirects`는 검증된 marketplace 사본으로 이전하면서 활성화 상태와 비밀이 아닌 옵션을 유지한다. 실험적 XAA는 제거됐으며 해당 MCP 서버는 `/mcp`의 일반 OAuth를 사용한다. |
| Sandbox | macOS의 `sandbox.network.allowLocalPorts`는 지정한 localhost 포트에 연결을 허용한다. macOS·Linux에서 허용된 host로 향하는 Node `fetch`나 `https`가 실패하면 `NODE_USE_ENV_PROXY=1`로 재시도할 수 있다. Auto mode에서 안전 검사가 재귀 삭제를 차단하면 `ask` 프롬프트는 재시도가 허용된 뒤 열린다. |
| 세션 복구 | Headless·SDK·cloud에서 대화 이력이 유실되는 재개 경로와 `claude --bg --resume <id>` 사본을 첫 turn 전에 재시작할 때의 유실이 수정됐다. Workflow agent는 usage limit 이후 멈춘 지점에서 이어갈 수 있다. 미저장 세션의 백그라운드 전환이 실패하면 열린 상태에서 이유를 표시한다. Compaction 중 전체 tool call 목록의 반복 저장으로 transcript가 커지던 문제도 수정됐다. |
| 백그라운드와 hook | Bedrock·Vertex·Foundry 또는 telemetry가 꺼진 환경에서는 subagent 메시지가 도착하면 1분을 넘긴 명령이 백그라운드로 이동할 수 있다. `claude -p`와 self-hosted runner는 이 변경에서 제외된다. 이동 시 `PostToolUse`는 출력 없는 성공 이벤트를 받는다. |
| 모델과 gateway | Claude apps gateway의 `/model`은 제공되는 Opus·Sonnet·Haiku 버전을 표시한다. `ANTHROPIC_BASE_URL` gateway가 최신 모델을 거부하면 `Default`·`opus`·`sonnet`은 이전 모델로 내려간다. `claude --agent`의 모델 계열 선택에도 Claude API·Bedrock·Vertex·Foundry에서 fallback이 적용된다. |
| 속도와 관측성 | Anthropic 관리형 Google Cloud Claude Models의 `/fast`는 Opus 5.5와 릴리스 노트에서 최신으로 지칭한 Fable에 적용된다. Claude Desktop은 제외되며 거부 시 표준 속도로 돌아간다. `OTEL_LOG_TOOL_NAMES`는 `tool`·`skill_activated`·`plugin_loaded` 이벤트에 MCP tool·skill·plugin 이름을 기록하며 tool 입력은 포함하지 않는다. |

## 업그레이드에 영향이 있는 변경

- **Self-hosted runner 로그**는 `may be severed`와 `NOT reaching the child`를 제거했다. `WARNING` 줄에서 `NOT delivered` 또는 `never acked`를 감시한다.
- **Self-hosted runner의 `EnterWorktree`**는 workspace trust가 있어도 submodule이나 세션 시작 범위에 없던 repository를 거부한다. 릴리스가 안내하는 대안은 `cd` 또는 wrapper에 `--add-dir <path>`를 적용하는 것이다.
- **구독 프록시**에서 custom certificate나 TLS 설정을 쓰는 Pro·Max·Ultra의 일부 요청은 `/v1/messages/` 하위 경로로 간다. 릴리스는 2027년 1월 5일 또는 그 이후 프록시나 custom CA를 쓰는 모든 유료 구독으로 확대한다고 예고했다. 프록시 규칙은 `/v1/messages` prefix를 매칭한다.

[[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
