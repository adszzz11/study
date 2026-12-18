---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## 실행 방식과 통합 경로 비교

| 비교 대상 | 선택 기준 | v2.1.353에서 확인할 차이 |
| --- | --- | --- |
| 대화형 CLI · `claude -p` · SDK | 터미널에서 승인을 직접 처리할 때는 대화형 CLI, 자동화가 출력이나 SDK 결과를 소비할 때는 `claude -p` 또는 SDK | 대화형 CLI에서 `Ctrl+X D`로 거부할 수 있다. `claude -p` JSON에 조건부 `earlier_results`가 추가됐다. `claude -p`와 SDK에는 fallback 응답의 빈 결과 수정이 적용된다. |
| Built-in `WebSearch`·`WebFetch` · MCP 검색·fetch | 기본 제공 도구를 쓸지 조직이 구성한 MCP 도구를 쓸지 결정한다. | Auto mode에서 설정으로 built-in 도구를 거부하면 MCP 검색·fetch가 사용되지 않던 문제가 수정됐다. |
| HTTP MCP · Local `stdio` MCP | HTTP 서버의 연결과 세션을 관리하거나, 로컬 프로세스로 서버를 실행한다. | HTTP는 reconnect, tool list 갱신, 특정 인증 오류 뒤 중복 호출을 점검한다. `stdio`는 연결된 서버의 `stderr`가 debug log에 남는지 점검한다. |
| Foreground · Cloud · Remote Control | 현재 터미널에서 승인과 실행을 관찰하거나, 다른 기기 및 재시작 이후의 실행을 관찰한다. | Foreground에서 사이트 허용 삭제가 즉시 반영된다. Cloud와 Remote Control은 workflow 재개가 개선됐고 Remote Control은 연결 전에 열린 차단 프롬프트가 전달된다. |
| Bedrock·Vertex·Foundry · Custom gateway | Provider별 모델과 운영 환경, gateway의 인증과 managed policy를 확인한다. | Bedrock·Vertex·Foundry는 auto-compact와 중단 상태 수정 대상이다. Gateway는 `x-api-key` 전달과 managed `sandbox.autoAllowBashIfSandboxed` 활성화 시 승인 동작을 확인한다. |

- 같은 배포 환경에서도 JSON 응답, 권한 프롬프트, MCP 연결은 각각 별도로 측정한다.
- 비교 범위는 릴리스 노트에서 확인할 수 있는 Claude Code 실행 방식과 통합 경로다.

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
