---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# Alpha 릴리스 검토 치트시트

## 최초 관찰값

```text
openai/codex          rust-v0.181.0-alpha.32
Pre-release           github-actions
f0f36e6               Verified · B5690EEEBB952194
Assets                196 (화면 표시)
main                  +0 commits (수집 당시)
```

## 빠른 조회

인증된 GitHub CLI에서 실행한다. `target_commitish`는 브랜치일 수 있으므로 전체 SHA는 태그를 이용해 따로 조회한다.

```bash
tag=rust-v0.181.0-alpha.32
gh release view "$tag" --repo openai/codex \
  --json tagName,isPrerelease,publishedAt,url
gh api "repos/openai/codex/commits/$tag" --jq '.sha'
```

## 채택 전 체크리스트

- [ ] 태그, 전체 SHA, 조회 시각과 시간대를 기록했다.
- [ ] commit과 태그의 서명 상태를 구분했다.
- [ ] 파일명, OS, CPU, ABI와 패키지 형식을 확인했다.
- [ ] 신뢰할 수 있는 digest와 파일 출처를 대조했다.
- [ ] 기존 버전으로 되돌리는 절차와 회귀 테스트 결과가 있다.

| 관찰 | 판단 |
|---|---|
| Verified만 확인 | 파일 출처는 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|별도 검증]] |
| 목록 로딩 실패 | 파일 구성 미확인 |
| digest 불일치 | 실행 중단 및 출처 재확인 |
| Changelog 미확보 | 기능·성능 변화 판단 보류 |

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- [gh release view](https://cli.github.com/manual/gh_release_view)
- [gh api](https://cli.github.com/manual/gh_api)
