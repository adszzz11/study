---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/codex-179-release/README|릴리스 분석]]

| 작업 | 0.179.0의 경로 | 수동 대안 | 선택 기준 |
|---|---|---|---|
| 진행 중인 Cloud 작업 다시 열기 | Agents overview에서 Cloud 작업 pin | 목록에서 매번 스레드 선택 | 자주 돌아가는 작업을 고정한다. 공유 섹션을 쓸 수 없으면 device-local pin을 사용한다. |
| 대화와 실행 기록 참조 | Transcript 선택 모드에서 복사·링크 열기, 개별 명령 펼치기 | 터미널 스크롤백이나 브라우저에서 확인 | 대화와 명령의 관계가 중요하면 transcript에서 함께 확인한다. |
| 생성한 파일 확인 | macOS·Linux TUI 사이드바에서 파일을 열거나 파일 관리자에 표시 | 파일 관리자에서 직접 경로 탐색 | 여러 파일을 반복해 확인하면 사이드바에서 바로 접근할 수 있다. |
| MCP 서버 로그인 | `/mcp login`의 서버 이름 자동 완성 | 서버 이름 직접 입력 | 구성된 서버 이름을 찾는 데 자동 완성을 활용하고 로그인과 도구 호출의 결과를 각각 확인한다. |

비교 범위는 Codex 내부 작업 경로와 수동 대안이다. 팀에서 실제로 쓰는 작업 경로의 검증 계획은 [[tech/devtools/codex-179-release/05-projects|Projects]]에 있다.

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
