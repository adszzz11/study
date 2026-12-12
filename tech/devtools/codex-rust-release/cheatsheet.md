---
date: 2026-12-13
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 확인할 질문 | 확인 방법 |
|---|---|
| 대상 버전은? | `0.177.4` · `rust-v0.177.4` · 짧은 SHA `50c90d2` |
| GitHub Changelog 범위는? | `rust-v0.177.3...rust-v0.177.4` |
| `223 commits`는 어떤 수치인가? | 수집 시점에 표시된 릴리스 이후 `main`의 commit 수 |
| 실제 설치 파일은? | 파일명, OS, CPU architecture, 패키지 형식, 공식 checksum 또는 서명 자료 확인 |

```sh
git rev-parse --verify 'rust-v0.177.4^{commit}'
git log --oneline rust-v0.177.3..rust-v0.177.4
git diff --stat rust-v0.177.3 rust-v0.177.4
```

재현 기록에는 전체 SHA, 실제 사용한 asset, 실행 환경, 검증 결과를 남긴다.

[[tech/devtools/codex-rust-release/README|릴리스 분석으로 돌아가기]]

## Sources

- [Release 0.177.4 · openai/codex · GitHub](https://github.com/openai/codex/releases/tag/rust-v0.177.4)
