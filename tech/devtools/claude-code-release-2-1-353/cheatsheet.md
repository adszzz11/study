---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 명령 또는 설정 | 확인할 동작 |
| --- | --- |
| `claude --version` · `claude doctor` | 버전과 환경 진단. `doctor`는 Claude in Chrome을 비활성화한 조직 정책과 적용되는 sandbox 경고도 표시한다. |
| `claude -p --output-format json` | Background work가 후속 turn을 시작하면 `earlier_results`에서 이전 답변 확인 |
| `--json-schema '<schema>'` | Background 또는 다른 세션 메시지로 시작한 후속 turn의 `structured_output` 검증 |
| `Ctrl+X D` · `/permissions` | 차단 요청을 거부하고 다음 프롬프트로 이동. Foreground에서는 사이트 `always allow` 삭제가 즉시 적용 |
| `/resume` · `/rewind` | 대화를 재개하고 대화별 파일 변경 추적 |
| `$.mcp.call`의 `{ asApp: true }` | 모델에 표시되지 않는 app-only 도구를 Mod에서 호출 |
| `mcp_tool`의 `onFailure: "continue"` | 서버의 연결이나 세션이 끊겨 hook이 동작을 차단하는 상황에서 계속 진행하도록 설정 |
| `claude install <version>` | 지정 버전 설치. Native install의 release channel 회귀 처리와 별도로 적용 |

```text
증상                    확인 지점
proxy 401               x-api-key 설정 출처
Invalid session ID      HTTP MCP 서버 재시작 후 재연결
stdio 진단 누락          연결된 MCP 서버의 stderr와 debug log
재시작 후 산출물 중복     workflow agent별 실행 횟수
Git 읽기 실패            workspace trust와 split index 여부
```

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
