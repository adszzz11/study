---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — 프리릴리스 검증

| 확인 항목 | 기록하거나 확보할 값 |
|---|---|
| 릴리스 식별 | `openai/codex` · `rust-v0.181.0-alpha.3` |
| 소스 연결 | `a1b1b55`는 표시된 짧은 커밋 식별자. 전체 해시는 별도로 확인. |
| 태깅 기록 | `codex-cli-alpha-release` · `22 Dec 22:56`. 날짜·시간 정규화 전 연도와 시간대 확보. |
| 자산 수와 목록 | 표시 수 `2`, 목록 `unavailable`. 파일명, 플랫폼, 체크섬은 목록 확보 후 확인. |
| 버전 차이 | 기준 태그, 대상 태그, diff 확보. 비교 실패 시 변경 건수는 `null`. |
| CLI 채택 | 설치 정보와 실행 환경을 기록하고 기준·대상 버전에 같은 검증 절차 적용. |

[[tech/devtools/codex-rust-alpha-release/README|릴리스와 검증 범위]]

## Sources

- [GitHub Release · openai/codex · rust-v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3)
