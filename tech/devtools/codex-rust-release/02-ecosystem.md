---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex 실행 경로 비교

| 실행 경로 | 적합한 상황 | v0.180.0에서 확인할 변화 |
| --- | --- | --- |
| `codex exec` | 배치 작업과 CI에서 실행 조건 명시 | `--effort`와 로컬 호출 옵션. 장기 MCP task 진행 표시 |
| `codex review` | 지정한 diff에서 코드 리뷰 수행 | `--effort`와 로컬 리뷰의 `--verbosity`, `--reasoning-summary` |
| Codex TUI | 사람이 진행 상황과 대화 기록을 확인 | MCP task 진행 표시, 활성 턴 중 세션 탐색, split view 파일 링크, `/export` |
| app-server | 자체 클라이언트에서 작업 상태 표시 | MCP 진행 업데이트 수신 문서. Embedded app server용 SQLite 저장소와 서버의 시작·복구 책임 변경 |
| Cloud 스레드 재연결 | 연결이 끊긴 원격 대화 이어가기 | 확인된 메시지의 재전송 방지와 검토할 중단 입력의 보존 |

같은 MCP 작업을 세 경로에서 관찰할 때는 TUI와 `codex exec`에서 사용자에게 보이는 표시를 기록하고, app-server에서는 수신 업데이트와 최종 결과를 각각 확인한다. Cloud 재연결은 별도의 세션 복구 시나리오로 점검한다.

GitHub Copilot은 릴리스 페이지의 탐색 메뉴에서 언급된다. 위 표의 비교 범위는 릴리스에 동작이 명시된 Codex 실행 경로다.

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/05-projects|적용 프로젝트]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
