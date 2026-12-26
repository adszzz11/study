---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 설치 없이 Release 조회하기

## 준비

Bash, GitHub CLI(`gh`), `jq`가 있는 환경에서 `gh auth status`로 GitHub.com 접근 상태를 확인한다. 읽기 전용 조회로 충분하다. 도구가 없으면 아래 Sources의 Release JSON과 Commit 페이지에서 같은 값을 찾을 수 있다.

## 1. 태그를 고정하고 소스를 확인한다

```bash
repo=openai/codex
tag=rust-v0.181.0-alpha.23
gh api "repos/$repo/commits/$tag" --jq '.sha'
```

기대값은 `73adfb04db67c661281955624a338d24e60dd09a`다. 다른 SHA가 나오면 비교를 중단하고 태그와 저장소를 다시 확인한다. Release의 `target_commitish` 값인 `main`은 시간이 지나면서 가리키는 소스가 달라질 수 있다.

## 2. 같은 셸에서 게시 정보와 수량을 확인한다

```bash
release=$(gh api "repos/$repo/releases/tags/$tag") &&
jq '{
  id, tag_name, prerelease, published_at, publisher: .author.login,
  uploads: (.assets | length),
  archives: [.zipball_url, .tarball_url],
  sha256: ([.assets[] | select((.digest // "") | startswith("sha256:"))] | length)
}' <<< "$release"
```

2026-12-27 조회 기준으로 ID는 `498336837`, Pre-release는 `true`, 게시자는 `github-actions[bot]`이다. 업로드 194개 모두 SHA-256 값이 있고, 별도 소스 링크가 ZIP과 tarball 각각 하나씩 있다. 두 링크를 더하면 화면에 표시된 196개와 맞는다.

## 3. 파일명으로 후보를 좁힌다

```bash
jq -r '.assets[] | select(.name | startswith("codex-x86_64-unknown-linux-musl."))
  | [.name, .size, .digest] | @tsv' <<< "$release"
```

같은 대상에서 `.tar.gz`, `.zst`, `.sigstore` 세 행이 나온다. 앞의 두 파일은 압축 형식이 다르고 마지막은 서명 관련 자료다. 대상 하나에 여러 파일이 대응하므로 Assets 수로 지원 플랫폼 수를 계산할 수 없다.

조회 오류가 나면 HTTP 상태와 인증 상태를 먼저 확인한다. 빈 응답을 파일 0개로 기록하지 않는다. 다음 단계는 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|다운로드 파일 검증]]이다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a
- https://cli.github.com/manual/gh_api
