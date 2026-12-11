---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

| 확인 대상 | 명령·설정 | 기대 동작 |
|---|---|---|
| 대화 취소·요약 | `/compact` → Esc, `/rewind` → Summarize from here | 취소 후 새 입력을 처리한다. 이전 요약보다 앞선 메시지부터 다시 요약할 때 이력을 보존한다. |
| 공유 worktree | `claude agents`, `git worktree list`, `git diff` | 세션 삭제 후 다른 세션이 사용 중인 worktree와 미커밋 변경을 보존한다. |
| CLI 실패 | `claude -p` + `--output-format text` 또는 `json` | Skill·custom command의 prompt 구성 실패 시 종료 코드 `1`. |
| Transcript | `claude purge` | 읽을 수 없는 transcript 폴더를 표시하고 종료 코드 `1`. |
| Linux sandbox | `sandbox.bwrapPath`·`sandbox.socatPath` | 시스템 바이너리가 기본이다. 관리형 설정으로 다른 바이너리를 지정할 수 있다. |
| macOS sandbox | `sandbox.allowNewRepositories` | 활성화하면 프로젝트 안 Git 저장소 clone·생성을 허용한다. |
| MCP | `claude mcp get <name>`, `anthropic/maxResultSizeChars` | Secret은 `[REDACTED]`. 기본 50,000자 초과 백그라운드 결과는 파일로 저장한다. |
| 실패 trace | Span status `error`, `error.type` | 실패 turn 집계와 경보를 대조한다. |
| Trace 기록 | `OTEL_LOG_TOOL_DETAILS`, `OTEL_LOG_SYSTEM_PROMPTS` | 각각 모델에 제공한 도구 이름과 terminal·SDK의 custom 및 appended system prompt를 기록한다. Prompt 설정은 기본 off다. |
| Gateway | `CLAUDE_CODE_ATTRIBUTION_HEADER=0` | `metadata.user_id`에서 `cc_entrypoint`를 생략한다. |
| Runner 대기 | `/metrics`의 `claude_code_self_hosted_runner_session_queue_wait_seconds` | 세션이 runner 배정을 기다린 시간이다. |

세션 삭제, 승인 또는 Rewind 전후에 같은 worktree에서 실행한다.

```sh
git worktree list --porcelain
git branch --show-current
git status --short
git diff
git diff --cached
```

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
