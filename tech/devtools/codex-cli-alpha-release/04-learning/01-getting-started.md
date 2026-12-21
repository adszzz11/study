---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

1. 릴리스 화면에서 저장소, 전체 태그, 짧은 커밋 식별자, 본문을 찾는다.
2. 시각은 보이는 문자열 그대로 옮기고 연도와 시간대를 각각 미확인으로 둔다.
3. `Assets` 개수와 목록 상태를 별도 필드에 남긴다. `Compare`도 화면 상태와 비교 결과를 각각 기록한다.

```yaml
repository: openai/codex
tag: rust-v0.180.0-alpha.20
short_commit: b6fca59
release_body: Release 0.180.0-alpha.20
tagged_by_display: codex-cli-alpha-release
tagged_at_display: "21 Dec 22:39"
tagged_at_year: null
tagged_at_timezone: null
assets_count_display: 2
assets_list_status: load_error
assets_list: null
compare_status: load_error
baseline_tag: null
changelog: null
```

완료 기준은 다른 사람이 이 기록으로 같은 릴리스를 찾고, 아직 확보해야 할 정보를 식별할 수 있는 것이다. 다음은 [[tech/devtools/codex-cli-alpha-release/04-learning/02-deep-dive|Deep Dive]]에서 기준 버전과 비교 증거를 정한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20
