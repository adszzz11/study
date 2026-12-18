---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# References

GitHub의 v2.1.353 릴리스 노트는 2026년 12월 19일 KST에 공개됐다. 아래 키워드를 원문의 `What's changed`에서 검색하면 적용 조건을 확인할 수 있다.

| 확인할 주제 | 원문에서 찾을 키워드 | 함께 읽을 내용 |
| --- | --- | --- |
| JSON 결과 | `earlier_results`, `structured_output`, `fallback model` | Background work로 시작한 turn과 다른 세션의 메시지로 시작한 turn의 적용 범위 |
| 세션과 파일 | `/rewind`, `no checkpoints`, `finished out of order` | 세션별 파일 변경과 재개한 workflow의 agent 실행 순서 |
| MCP | `asApp`, `Invalid session ID`, `tool list`, `stderr` | 모델 가시성, HTTP 재연결, local `stdio` 진단 |
| 권한 | `ctrl+x d`, `autoMode.hard_deny`, `onFailure` | 프롬프트 거부, 모델에 표시되는 규칙, hook 장애 처리 |
| 운영 호환성 | `x-api-key`, `split index`, `January 6, 2027` | Gateway 인증, workspace trust가 없는 Git 읽기, native install과 release channel |

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
