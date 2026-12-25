---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 설치 없이 Release 조회하기

## 1. 화면에서 기준점 찾기

[Release 페이지](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)에서 Pre-release 배지, Tag, Commit 링크를 찾는다. Commit 링크를 열어 전체 SHA를 복사하고 앞 일곱 글자가 `cacd49c`인지 비교한다.

## 2. API에서 같은 Tag 조회하기

GitHub CLI와 jq를 이미 사용할 수 있는 Bash 환경에서 실행한다. 두 도구가 없으면 [[tech/devtools/codex-rust-alpha-release/03-references|참고 자료]]의 Release JSON을 브라우저에서 열어 같은 필드를 찾는다.

```bash
set -o pipefail
repo=openai/codex
tag=rust-v0.181.0-alpha.22
gh api "repos/$repo/releases/tags/$tag" |
  jq -e --arg tag "$tag" '
    select(.tag_name == $tag and .prerelease == true)
    | {id, tag_name, prerelease, publisher: .author.login,
       published_at, assets_url, body}'
```

| 필드 | 판독 방법 |
|---|---|
| `id` | Assets 목록 조회에 쓰는 Release ID다. Commit SHA와 구분한다. |
| `prerelease` | 수집본의 Pre-release 배지와 대응하는 값은 `true`다. |
| `author.login` | API에는 계정명에 `[bot]`이 붙을 수 있다. 반환값을 그대로 기록한다. |
| `published_at` | 끝이 `Z`이면 UTC다. 수집본의 시각에 임의로 시간대를 붙이지 않는다. |
| `body` | 새 설명이 추가되었는지 수집본과 대조한다. |

## 3. 결과가 다를 때

- `404`라면 저장소, Tag 철자, 접근 가능 여부를 확인한다. `403`이라면 권한과 API 요청 한도를 확인한다.
- 요청이 성공했는데 출력이 없다면 `select` 조건을 빼고 원래의 `tag_name`과 `prerelease`를 확인한다.
- Assets 화면이 로딩되지 않으면 개수를 0으로 기록하지 않는다. [[tech/devtools/codex-rust-alpha-release/05-projects|자산 목록 실습]]에서 페이지별로 조회한다.

**완료 기준**은 전체 Tag, 전체 SHA, 게시 시각, 조회 시각을 각각 기록하고 출처를 다시 열 수 있는 것이다.

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases)
