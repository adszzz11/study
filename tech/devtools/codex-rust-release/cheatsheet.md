---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet · 릴리스 식별과 Git 명령

[[tech/devtools/codex-rust-release/README|학습 경로]]

| 항목 | 값 |
|---|---|
| 저장소 | `openai/codex` |
| 태그 | `rust-v0.177.3` |
| 릴리스 제목 | `Release 0.177.3` |
| 표시된 short commit hash | `58a34cd` |
| 태깅 표시 | `andrewgu-oai` · `11 Dec 21:28` |
| Assets | `Assets 2` 표시 · 파일 목록 미확인 |

태그가 있는 로컬 저장소에서 실행한다. `BASE_TAG`에는 실제 사용 버전의 태그를 넣는다.

```bash
git rev-parse --verify 'refs/tags/rust-v0.177.3^{commit}'

BASE_TAG='실제-기준-태그'
git log --oneline "${BASE_TAG}..rust-v0.177.3"
git diff --stat "${BASE_TAG}" rust-v0.177.3
```

- **소스 지점 대조**는 전체 hash 앞부분을 표시값 `58a34cd`와 비교한다.
- **변경 검토**에는 기준 태그, diff, 테스트 결과를 남긴다.
- **배포 검증**에는 파일명과 확인 가능한 checksum 또는 서명 검증 결과를 남긴다.

## Sources

- [GitHub · Release 0.177.3 · openai/codex](https://github.com/openai/codex/releases/tag/rust-v0.177.3)
