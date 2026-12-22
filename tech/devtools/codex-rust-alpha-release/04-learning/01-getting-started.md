---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 릴리스 관찰 기록

1. 저장소, 릴리스 제목, 버전 태그를 옮긴다.
2. 짧은 커밋 식별자를 따로 기록하고, 전체 해시는 `null`로 둔다.
3. 태깅 시각은 원문을 보존한다. 연도와 시간대가 확인되면 절대 시각을 추가할 수 있다.
4. 자산 표시 수와 목록 조회 상태를 별도 필드에 기록한다.

```yaml
repository: openai/codex
release_title: Release 0.181.0-alpha.3
release_tag: rust-v0.181.0-alpha.3
displayed_commit: a1b1b55
full_commit_sha: null
tagged_by: codex-cli-alpha-release
tagged_at_display: "22 Dec 22:56"
tagged_at_absolute: null
reported_asset_count: 2
asset_inventory_status: unavailable
asset_inventory: null
```

완료 기준은 태그로 릴리스를 식별하고, 자산 수가 2로 기록된 상태에서 파일 목록을 미확인으로 유지하는 것이다.

[[tech/devtools/codex-rust-alpha-release/README|릴리스와 검증 범위]]

## Sources

- [GitHub Release · openai/codex · rust-v0.181.0-alpha.3](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.3)
