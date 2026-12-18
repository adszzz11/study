---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 1. 표시 문자열 분해하기

| 문자열 | 의미 | 화면에서 확인할 위치 |
|---|---|---|
| `rust-` | 릴리스 계열 접두사 | 태그 |
| `v0.180.0` | `v` 접두사를 붙인 기본 버전 | 태그 |
| `alpha.9` | alpha 사전 릴리스 표기 | 태그와 본문 |
| `32720cb` | 짧은 commit SHA | 태그 옆 |

태그 `rust-v0.180.0-alpha.9`와 본문 `Release 0.180.0-alpha.9`를 나란히 적어 동일한 버전 `0.180.0-alpha.9`를 가리키는지 확인한다.

## 2. 관측값 기록하기

```yaml
repository: openai/codex
tag: rust-v0.180.0-alpha.9
short_commit_sha: "32720cb"
displayed_time: "18 Dec 22:34"
displayed_asset_count: 2
asset_list_status: load_error
comparison_status: load_error
comparison_message: "No results found"
```

수집 텍스트에 태그가 여러 번 나오면 동일 저장소의 동일 태그를 한 릴리스로 집계한다. 자산 수는 화면의 `2`를 유지하고 목록에서 얻어야 하는 파일명은 미확인으로 둔다.

## 3. 결과 점검하기

- [ ] 동일 태그가 반복된 fixture의 릴리스 수가 1이다.
- [ ] 자산 수와 목록 상태를 각각 조회할 수 있다.
- [ ] 시각의 연도와 시간대 필드를 추정으로 채우지 않았다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [openai/codex · rust-v0.180.0-alpha.9](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.9)
