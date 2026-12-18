---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 빠른 조회 | 값 또는 처리 |
|---|---|
| 릴리스 식별 | `openai/codex` · `rust-v0.180.0-alpha.9` · `32720cb` |
| 릴리스 본문 | `Release 0.180.0-alpha.9` |
| 태그 지정 주체 표시 | `codex-cli-alpha-release tagged this` |
| 표시 시각 | `18 Dec 22:34`, 연도·시간대 미확인 |
| 자산 | 표시 개수 `2`, 파일 목록 로딩 오류 |
| 비교 UI | 로딩 오류와 `No results found`를 함께 보존 |
| 중복 태그 | 저장소와 태그가 같으면 1건으로 집계 |
| 변경 사항 검증 | 기준 버전과 전체 SHA를 확인하고 diff 또는 상세 노트를 읽는다. |
| 설치 검증 | 대상 OS·CPU의 자산과 공식 설치 자료를 확인하고 실제로 실행한다. |
| 호환성 검증 | 기준 버전과 평가 버전에서 동일 작업을 재현하고 결과를 비교한다. |

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [openai/codex · rust-v0.180.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.9)
