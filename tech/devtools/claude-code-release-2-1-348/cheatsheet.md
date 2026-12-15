---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 명령·설정 | 확인할 때 |
|---|---|
| `claude --version` | 실행 중인 CLI 버전 확인 |
| `/compact` → 재개 → `/rewind` | Compaction 전후 checkpoint를 실제 파일로 대조 |
| `/tasks` | 재개하기 전에 중지한 작업이 다시 시작했는지 확인 |
| `UserPromptSubmit` → `attachments` | 첨부 유무, 항목 수, 이미지별 파일 경로 확인 |
| `CLAUDE_CODE_RESTORE_CONFIG_FROM_BACKUP=1` | `claude -p`에서 손상된 `~/.claude.json`을 최신 정상 백업에서 복원 |
| `--fork-session` / `--allow-account-switch` | `claude -p`에서 계정 전환을 의도할 때 |
| `OTEL_LOG_TOOL_DETAILS=0` | Claude 로그인 상태의 비용·토큰·API 요청 데이터에서 제3자 플러그인과 skill 이름 제외 |
| `CLAUDE.md` | 엄격한 프로젝트 규칙 저장 |
| `Shift+Left` / `Ctrl+]` | Fullscreen의 빈 프롬프트에서 선택 커서 표시 / 커서 아래 링크 열기 |

## 증상별 확인

- **MCP 도구가 안 보임** → 짧은 단절 전후의 도구 목록과 대표 호출 결과를 비교한다.
- **Gateway 요청 실패** → beta header를 지목하는 `403`인지, 세션 도중 `400`·`422`로 같은 요청이 반복되는지 확인한다.
- **Rewind 뒤 파일 내용이 다름** → 기대하는 checkpoint의 파일 내용과 실제 내용을 비교한다. 원격 세션은 재접속 후 다시 비교한다.
- **Runner diff 실패 또는 false edit** → workspace trust, filter, partial clone, symlink, Git wrapper부터 확인한다.
- **Runner에서 nested model access를 사용할 수 없음** → server-managed settings 또는 Anthropic-managed Git 적용 여부를 확인한다.

전체 경로는 [[tech/devtools/claude-code-release-2-1-348/README|Claude Code v2.1.348]]에서 확인할 수 있다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
