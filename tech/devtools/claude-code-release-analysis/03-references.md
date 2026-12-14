---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

공식 태그가 공개된 시각은 2026년 12월 15일 04:55 KST다. 이 노트의 동작 설명과 지원 범위는 해당 태그를 기준으로 한다.

| 확인할 내용 | 릴리스 노트에서 찾을 표현 |
|---|---|
| 리뷰 평가, 대상 범위, finding 라벨 | `/eval-builder`, `/code-review`, `Important` |
| 호환성 변경 | `Changed (breaking)`, `CLAUDE_CONFIG_DIR`, `xargs`, `TLS` |
| IDE와 세션 수정 | `/compact`, `/rewind`, `--rewind-files`, `[VSCode]` |
| MCP와 회사 로그인 | `disableDirectMcpSkills`, `MCP tasks`, `inferenceIdpOidc` |
| 인프라와 관측성 | `unexplained 400`, `claude_code.llm_request`, `Self-hosted runner` |

릴리스 노트는 변경점과 지원 조건을 제공한다. [[tech/devtools/claude-code-release-analysis/04-learning/02-deep-dive|Deep Dive]]의 절차와 [[tech/devtools/claude-code-release-analysis/05-projects|Projects]]의 완료 기준은 팀 환경에서 확인하기 위한 실습 설계다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
