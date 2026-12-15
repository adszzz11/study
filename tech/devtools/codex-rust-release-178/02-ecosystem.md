---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

릴리스 자료에서 확인할 수 있는 비교 범위는 Codex 내부의 실행 경로와 클라이언트 통합 방식이다.

| 비교 축 | 선택지 | 적용 기준 |
|---|---|---|
| 대화 환경 | 로컬 TUI / Cloud chat | 로컬 대화에서는 `/statusline`에서 custom MCP footer를 선택한다. Windows의 실험적 `/agents` 통합에서 Cloud chat을 열고 `$`로 업로드한 skill, 내장 ChatGPT skill, 설치한 plugin의 skill을 선택할 수 있다. |
| 작업 실행 | TUI `/goal` / `codex exec --json` | 사람이 실행 도중 방향을 조정해야 하면 TUI의 `Tab` steer를 사용한다. 프로그램이 중간 활동과 warning을 수집하고 활성 Goal 이후 최종 결과를 기다려야 하면 CLI를 사용한다. |
| 대화 이어가기 | `codex exec resume` / `codex exec fork` | 같은 대화를 계속할 때는 `resume`, 원래 흐름에서 분기할 때는 `fork`를 사용한다. 두 경로 모두 override가 없으면 저장된 모델 설정을 유지하며 piped stdin은 명시적 prompt 뒤에 붙는다. |
| 이력 상세 읽기 | 초기 응답에 상세 포함 / 요청 시 로드 | 모든 상세가 곧바로 필요한 UI는 초기 응답에 포함하는 구성을 검토한다. 목록 탐색이 주 흐름이면 turn metadata를 먼저 표시하고 열린 항목의 이미지·tool output을 조회한다. |
| 검색 통합 | Search MCP / native web search | 로컬 CLI thread에서 Search MCP를 선호하는 opt-in이 있다. 해당 thread에서 Search MCP를 쓸 수 없으면 native web search로 fallback한다. |

외부 코딩 도구까지 비교하려면 동일한 작업과 성공 기준으로 기능, 실행 시간, 비용을 따로 측정한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/pull/66907
- https://github.com/openai/codex/pull/66701

