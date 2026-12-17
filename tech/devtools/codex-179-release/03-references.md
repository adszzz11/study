---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/codex-179-release/README|릴리스 분석]]

| 자료 | 읽을 위치 | 확인할 내용 |
|---|---|---|
| GitHub Release | New Features, Bug Fixes | TUI 조작, Cloud pin, 재연결 복구, MCP 재시도, 승인 변경 |
| GitHub Release | Documentation, Chores | `$openai-docs`의 모델 마이그레이션과 prompting 안내 갱신, 시작 오버헤드와 HTTP 연결, Linux ARM64 번들 |
| GitHub Release | Changelog | 각 변경의 PR 번호. [[tech/devtools/codex-179-release/01-overview|Overview]] 표의 번호로 관련 항목을 찾는다. |
| GitHub Compare | `rust-v0.178.0...rust-v0.179.0` | 이전 릴리스 태그부터의 전체 변경 범위 |

Cloud 응답 복구를 읽을 때는 부분 응답 폐기와 이력 지연에 따른 재시도를 각각 확인한다. 성능 항목에서 말하는 비용은 TUI 시작과 HTTP 연결 설정의 오버헤드다.

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
- [0.178.0 → 0.179.0 전체 변경 비교](https://github.com/openai/codex/compare/rust-v0.178.0...rust-v0.179.0)
- [Cloud 재연결 시 부분 응답 처리 #67796](https://github.com/openai/codex/pull/67796)
- [Cloud 이력 지연 시 복구 재시도 #68277](https://github.com/openai/codex/pull/68277)
- [MCP HTTP 초기화 재시도 #67948](https://github.com/openai/codex/pull/67948)
