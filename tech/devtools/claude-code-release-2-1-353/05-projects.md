---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 구현 범위 | 완료 기준 |
| --- | --- | --- |
| CLI 자동화 응답 어댑터 | 원본 `claude -p` JSON을 보관하고 최종 답변, `earlier_results`, `structured_output`을 읽는다. Schema를 요청한 실행은 이전 답변 필드와 별도로 schema 결과를 검사한다. | 단일 turn과 background 후속 turn fixture를 모두 처리한다. Schema 결과 누락을 감지하고 원본 응답에서 원인을 조사할 수 있다. |
| 조직용 MCP 연동 검증 | 읽기 전용 테스트 서버에 Skills와 app-only 도구를 구성한다. 모델에 표시되는 도구, `$.mcp.call` 결과, 서버 재시작 전후 호출 기록을 수집한다. | App-only 가시성, tool list 갱신, HTTP 재연결을 확인한다. 테스트 식별자별 서버 실행 횟수로 중복 호출을 확인한다. |
| 관리형 환경 업그레이드 점검 | `claude doctor`, custom gateway 인증, sandbox 승인, workflow 재개, self-hosted runner의 Git 읽기 호환성을 테스트한다. | 적용 정책과 관찰 결과를 기록한다. Proxy의 `401` 여부, split index 및 submodule 검색 영향을 환경별로 확인한다. |

## 결과 기록 예시

| 항목 | 기록할 값 |
| --- | --- |
| 환경 | Claude Code 버전, 실행 경로, provider, MCP transport |
| 입력 | 시나리오 ID, schema 또는 적용한 정책 |
| 관찰 | 종료 코드, 결과 필드, 승인 동작, 요청별 실행 횟수 |
| 판정 | 기대값과 차이, 원본 JSON 또는 테스트 로그 위치 |

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
