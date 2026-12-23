---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 릴리스 참고 자료

| 자료 | 읽을 항목 |
| --- | --- |
| 릴리스 노트 | New Features에서 CLI·MCP·TUI, Bug Fixes에서 기록·Cloud·Linux, Documentation에서 OpenTelemetry와 app-server 확인 |
| 전체 Changelog | v0.179.0 대비 변경을 검토하고 릴리스 요약을 개별 PR에 연결 |
| 설치된 CLI의 도움말 | 리뷰 및 실행 옵션의 지원 값과 설치 버전의 명령 형식 확인 |

## 변경별 읽을 거리

- 호출별 옵션의 적용 범위는 `--service-tier`의 새 로컬 대화 항목부터 확인한다. [Service tier 변경](https://github.com/openai/codex/pull/68914)
- MCP 작업의 진행 업데이트와 app-server 클라이언트 문서를 함께 읽는다. [진행 상황과 클라이언트 문서 변경](https://github.com/openai/codex/pull/68972)
- 대화 복구는 pre-turn compaction, Cloud 입력 재조정, 부분 로딩 상태에서의 export를 각각 추적한다. [Compaction](https://github.com/openai/codex/pull/68618) · [Cloud 재연결](https://github.com/openai/codex/pull/68767) · [Export](https://github.com/openai/codex/pull/68976)
- 관리 환경의 기본 reviewer 변경과 명시적 설정의 관계를 살펴본다. [자동 승인 검토 변경](https://github.com/openai/codex/pull/68884)

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/04-learning/01-getting-started|첫 실습]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
- [v0.179.0…v0.180.0 전체 변경 비교](https://github.com/openai/codex/compare/rust-v0.179.0...rust-v0.180.0)
