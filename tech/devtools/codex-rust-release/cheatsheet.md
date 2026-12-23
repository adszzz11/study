---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Rust v0.180.0 Cheatsheet

## CLI 옵션

| 옵션 또는 제어 | 적용 경로 | 확인할 내용 |
| --- | --- | --- |
| `--effort` | `exec`, `review` | reasoning effort 지원 값 |
| `--verbosity` | 로컬 `exec`, `review` | 응답의 상세도 |
| `--reasoning-summary` | 로컬 `exec`, `review` | reasoning summary 설정 |
| `--service-tier` | `exec`의 새 로컬 대화 | 새 대화에서 적용한 tier |
| `--approvals-reviewer` | 로컬 `exec` | managed policy가 적용된 reviewer |
| `--web-search` | 로컬 `exec` | 웹 검색 설정 |
| memory 읽기 제어 | 로컬 `exec` | 설치 버전에서 제공하는 옵션명과 지원 값 |

```sh
codex --version
codex exec --help
codex review --help
```

## 증상별 확인 지점

| 상황 | 우선 확인 |
| --- | --- |
| MCP 작업이 오래 걸림 | TUI 또는 `codex exec` 진행 표시, 이후 최종 결과 |
| Cloud 스레드를 다시 열었음 | 확인된 메시지의 개수, 중단된 입력의 보존 |
| 긴 대화에 새 입력을 제출함 | pre-turn compaction과 새 입력 처리 |
| 화면에 일부 기록만 남아 있음 | `/export` 결과의 순서와 메시지 개수 |
| reviewer가 예상과 다름 | 명시적 reviewer 선택, 관리 정책, `workspace-write` 기본값 적용 조건 |
| Linux 동시 실행 확인 | 파일 접근 테스트 결과와 사용 중인 mount의 유지 여부 |

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/03-references|변경 근거]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
