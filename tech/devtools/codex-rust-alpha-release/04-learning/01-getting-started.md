---
date: 2026-12-29
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 설치 없이 릴리스 식별하기

## 1. 브라우저에서 기준점 잡기

[Release 페이지](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34)에서 Pre-release 배지, Tag, 게시자, 커밋 링크를 찾는다. 커밋 링크를 열어 전체 SHA가 `ca3330c`로 시작하는지 확인한다. Verified 표시가 어느 객체에 붙었는지도 기록한다.

## 2. Git으로 Tag의 대상 확인하기

Git과 네트워크만 있으면 clone 없이 원격 참조를 읽을 수 있다. 아래 명령은 같은 셸에서 순서대로 실행한다.

```bash
repo=openai/codex
tag=rust-v0.181.0-alpha.34
git ls-remote --exit-code "https://github.com/$repo.git" \
  "refs/tags/$tag" "refs/tags/$tag^{}"
```

- `^{}` 행이 있으면 그 행이 Tag 객체를 따라간 최종 대상이다. 첫 행의 Tag 객체 SHA와 커밋 SHA가 달라도 정상이다.
- 한 행이면 해당 SHA를 커밋 페이지의 전체 SHA와 대조한다. 일치하지 않으면 고정을 보류하고 참조 유형과 Tag 이름을 다시 확인한다.
- 종료 코드 2는 일치하는 참조가 없다는 뜻이다. 네트워크 오류와 구별한다.

## 3. GitHub CLI로 게시 정보 읽기

인증된 `gh`가 있으면 다음 조회를 추가한다. `gh api`는 기본적으로 여기서 GET 요청을 보낸다.

```bash
gh api "repos/$repo/releases/tags/$tag" \
  --jq '{id, tag_name, prerelease, published_at, publisher: .author.login, body}'
```

기대하는 값은 동일한 Tag와 `prerelease: true`다. API의 계정명에는 `[bot]`이 붙을 수 있다. 게시 시각은 API 원문과 시간대를 함께 보관한다. `target_commitish`에는 브랜치명이 올 수 있으므로 SHA 대조에는 앞 단계의 결과를 사용한다.

## 완료 기준

- [ ] 전체 SHA, Tag, Release ID, 조회 시각을 한 줄에 기록했다.
- [ ] 수집본과 다른 값이나 조회 오류를 따로 표시했다.
- [ ] [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|심화 실습]]에 사용할 Release ID를 확인했다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34
- https://git-scm.com/docs/git-ls-remote
- https://cli.github.com/manual/gh_api
