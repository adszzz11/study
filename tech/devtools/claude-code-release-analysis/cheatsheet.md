---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

## 명령과 단축키

| 명령·입력 | v2.1.347 동작 |
|---|---|
| `/code-review` | Graphite·git-town 스택에서 대상을 생략하면 현재 브랜치만 검토한다. |
| `/code-review origin/main...HEAD plus uncommitted changes` | 공식 릴리스 노트의 전체 스택 및 미커밋 변경 포함 예시다. |
| `/eval-builder` | 유료 플랜 베타에서 과거 PR로 `REVIEW.md` 변경을 평가한다. |
| `Ctrl+X Y` / `Ctrl+X O` | 터미널 승인 프롬프트에서 각각 항상 허용, 한 번 허용을 선택한다. |
| `/rewind` / `--rewind-files` | 제거된 메시지가 시작한 에이전트를 정리한다. CLI 파일 복원에서 사용 가능한 백업이 없어 복원된 파일이 없으면 종료 코드는 `1`이다. |
| `/clear` | 원인 불명의 gateway `400` 복구 과정에서 꺼진 선택적 API 기능의 세션 상태를 초기화한다. |
| `/logout` / `claude auth logout` | 지원 서버에 최근 MCP 로그인 폐기를 요청하고 폐기할 수 없었던 로그인을 경고한다. |

## 업그레이드 체크

- [ ] 별도 `CLAUDE_CONFIG_DIR`에서 필요한 전역 지침을 명시적으로 가져오고 `rules` 연결을 확인한다.
- [ ] 사내 신뢰 root·intermediate 인증서의 CA 표시 및 용도 제한을 확인한다.
- [ ] 직접 Bash 호출과 `xargs` 경유 호출의 승인 결과를 비교한다. SDK·Actions에서는 shell 구문을 포함한 읽기 전용 명령의 권한도 확인한다.
- [ ] MCP skill 베타는 관리 설정 `disableDirectMcpSkills=false`와 지원 클라이언트를 확인한다. MCP tasks 중지는 `CLAUDE_CODE_DISABLE_MCP_TASKS=1`로 검증한다.
- [ ] Self-hosted runner의 `--environment-secret-file`, `GET /healthz`의 `connected`·`last_error`, 중첩 런타임 버전을 확인한다.
- [ ] `claude_code.llm_request`에서 `gen_ai.request.model`의 `[1m]` 제거, `gen_ai.response.id`의 메시지 ID 전환 및 실패 시 생략을 반영한다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
