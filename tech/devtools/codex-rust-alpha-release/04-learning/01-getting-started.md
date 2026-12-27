---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# 설치 없이 Alpha 릴리스 확인하기

**목표**는 Release의 태그와 실제 commit을 연결하고, 재조회 결과를 최초 수집 기록과 구분해 남기는 것이다. 바이너리를 실행할 필요가 없다.

## 1. 브라우저로 확인하기

1. [Release 페이지](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)에서 태그 전체와 Pre-release 표시를 확인한다.
2. 게시자와 공개 시각을 옮겨 적는다. 조회 시각과 시간대도 함께 적는다.
3. 짧은 SHA `f0f36e6` 링크를 열고 전체 SHA를 복사한다. Verified 배지를 열어 GPG key ID가 `B5690EEEBB952194`인지 대조한다.
4. Assets 영역에서 표시 수와 실제로 펼쳐지는 목록을 따로 기록한다. 로딩 실패는 파일 0개로 기록하지 않는다.

## 2. GitHub CLI로 교차 확인하기

이미 인증된 `gh`가 있으면 같은 셸에서 다음 명령을 실행한다. 첫 요청은 Release 정보, 두 번째 요청은 태그로 조회한 commit 정보다.

```bash
repo=openai/codex
tag=rust-v0.181.0-alpha.32
gh api "repos/$repo/releases/tags/$tag" \
  --jq '{id, tag_name, prerelease, publisher: .author.login, published_at, html_url}'
gh api "repos/$repo/commits/$tag" \
  --jq '{sha, verified: .commit.verification.verified, reason: .commit.verification.reason}'
```

수집 기록과 같다면 `prerelease`와 `verified`는 모두 `true`이고 전체 SHA는 `f0f36e6`로 시작한다. 두 필드는 각각 배포 단계와 commit 서명 상태를 나타낸다.

## 3. 결과가 다를 때

- `404`가 나오면 저장소와 태그 철자, 접근 가능 여부를 확인한다. `403`이면 응답의 권한 및 API 사용량 안내를 살핀다.
- SHA가 다르면 기존 관찰값을 유지한 채 새 전체 SHA와 조회 시각을 기록한다. 어떤 소스인지 확인할 때까지 파일 채택은 보류한다.
- 일치하면 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|파일 목록과 검증 범위 확인]]으로 이어간다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- [GitHub CLI · gh api](https://cli.github.com/manual/gh_api)
- [GitHub REST API · Get a commit](https://docs.github.com/en/rest/commits/commits#get-a-commit)
