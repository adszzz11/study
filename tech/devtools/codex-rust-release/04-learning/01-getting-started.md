---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 릴리스 식별 정보 추출

1. 수집본 헤더에서 저장소, 태그, commit 표시, 릴리스 제목을 찾아 각각의 필드에 옮긴다.
2. 태그를 버전 참조 이름으로, commit 표시를 코드 리비전의 짧은 식별자로, 제목을 화면 표시값으로 기록한다.
3. 같은 태그와 commit 표시가 반복되면 저장소와 태그를 기준으로 한 건으로 묶고, 값이 일치하는지 확인한다.

```yaml
repository: openai/codex
tag: rust-v0.177.0
display_title: Release 0.177.0
displayed_commit_prefix: bc9a4ef
```

실습을 마치면 레코드는 한 건이며, 태그·commit 식별자·제목은 각각 별도 필드에 들어 있다. 전체 commit hash를 추가하려면 해당 태그의 소스 리비전을 별도로 확인한다.

[[tech/devtools/codex-rust-release/04-learning/02-deep-dive|심화 실습]] · [[tech/devtools/codex-rust-release/README|README]]

## Sources

- [GitHub Release rust-v0.177.0 · openai/codex](https://github.com/openai/codex/releases/tag/rust-v0.177.0)
