---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# Alpha 릴리스 빠른 조회표

| 찾는 값 | 기록 |
|---|---|
| 태그 | `rust-v0.181.0-alpha.23` |
| Release ID / Commit | `498336837` / `73adfb0` |
| 게시 시각 | 2026-12-26 20:25:31 KST |
| 업로드 / 소스 링크 | 194개 / 2개 |
| Commit 서명 | Verified · `B5690EEEBB952194` |

## 터미널에서 다시 확인하기

```bash
gh api repos/openai/codex/releases/498336837 \
  --jq '[.tag_name, .prerelease, .author.login, (.assets | length)]'
gh api repos/openai/codex/commits/rust-v0.181.0-alpha.23 --jq '.sha'
```

## 해석이 헷갈릴 때

| 보이는 표시 | 확인할 사항 |
|---|---|
| `alpha.23` | 이전 공개 횟수는 Release 목록으로 확인한다. |
| `0 commits to main` | 변경점은 이전 태그를 기준으로 비교한다. |
| `Verified` | 표시가 붙은 객체를 먼저 확인한다. |
| `sha256:…` | 동일한 압축 형식의 파일과 대조한다. |
| `.sigstore` | 서명 대상, issuer, 서명자 신원을 확인한다. |

파일이 다르면 사용을 멈추고 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|검증 절차]]를 따른다. 배포 판단은 [[tech/devtools/codex-rust-alpha-release/05-projects|검토서]]에 기록한다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a
