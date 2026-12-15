---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 자료를 읽는 순서

1. 공식 릴리스에서 `regression in 2.1.347`이 붙은 항목과 `Self-hosted runner` 아래의 `breaking` 항목을 확인한다. 각각 기존 장애의 수정 여부와 업데이트 전 호환성 점검에 사용한다.
2. Hook 문서에서 `UserPromptSubmit` 입력과 출력 규약을 읽고, MCP 문서는 HTTP 연결과 서버 구성 확인에 사용한다.
3. CLI reference에서 설치 환경의 실행 옵션을 확인한다. 버전별 동작은 해당 태그의 릴리스 노트를 기준으로 읽는다.

## Sources

- Anthropic 공식 v2.1.348 릴리스. GitHub API의 게시 시각은 2026-12-15 20:07 UTC다. [GitHub](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
- Hook 이벤트와 입출력 계약. [Claude Code Hooks reference](https://code.claude.com/docs/en/hooks)
- MCP 서버 연결과 HTTP transport 설정. [Claude Code MCP](https://code.claude.com/docs/en/mcp)
- CLI 명령과 플래그. [Claude Code CLI reference](https://code.claude.com/docs/en/cli-reference)
