---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 · 조회 실패와 화면 시각 기록

| 입력 | 기록 | 판정 근거 |
|---|---|---|
| Compare의 `No results found`와 로딩 오류 | 변경 범위 확인 불가 | 오류가 표시되어 결과를 조회하지 못했다. |
| `Assets 2`와 목록 로딩 오류 | 표시 개수 `2`, 목록 조회 실패 | 표시 개수와 실제 목록의 조회 상태를 각각 보존한다. |
| `10 Dec 22:03` | 원문 문자열 보존, 정규화 값 미확인 | 연도와 시간대가 제공되지 않았다. |
| 푸터의 `© 2026` | 사이트 푸터 문구 | 태그 이벤트의 연도를 정할 때 필요한 근거는 이벤트 자체의 시각 정보다. |

```yaml
compare:
  lookup_status: failed
  baseline_tag: null
assets:
  displayed_count: 2
  list_status: failed
  items: null
tag_event:
  displayed_actor: imac-oai
  displayed_time: "10 Dec 22:03"
  normalized_timestamp: null
```

자산 목록 조회에 성공하고 결과가 비어 있는 가상 사례를 추가한다. 그 사례는 `list_status: succeeded`와 `items: []`로 표현하고, 위 수집본의 실패 레코드와 구별되는지 확인한다.

[[tech/devtools/codex-rust-release/05-projects|Projects]] · [[tech/devtools/codex-rust-release/README|README]]

## Sources

- [GitHub Release rust-v0.177.0 · openai/codex](https://github.com/openai/codex/releases/tag/rust-v0.177.0)
