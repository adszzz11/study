---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Alpha 릴리스 확인표

| 찾는 값 | 수집본 기준 |
|---|---|
| Repository | `openai/codex` |
| Tag | `rust-v0.181.0-alpha.22` |
| Commit | `cacd49c` · Verified · `B5690EEEBB952194` |
| 채널과 게시자 | Pre-release · `github-actions` |
| Assets | 화면 표시 196개 · 상세 목록 미확인 |
| 변경 내역 | 제목만 제공 · 기능별 판정 보류 |

## 빠른 조회

```bash
tag=rust-v0.181.0-alpha.22
gh api "repos/openai/codex/releases/tags/$tag" \
  --jq '[.tag_name,.prerelease,.published_at,.id] | @tsv'
gh api "repos/openai/codex/commits/$tag" --jq '.sha'
```

## 판단하기 전에

- [ ] **재현** — 전체 Tag와 SHA, 조회 시각을 함께 적었다.
- [ ] **파일 선택** — 파일명에서 OS와 CPU를 확인했다. 모호하면 선택을 보류한다.
- [ ] **무결성** — 신뢰한 digest와 계산값을 비교했다. Commit 배지만으로 파일을 승인하지 않는다.
- [ ] **호환성** — 격리 환경에서 기존 설정과 주요 작업을 테스트했다.
- [ ] **복구** — 기존 버전과 설정을 보존하고 복원 방법을 시험했다. 수집본에는 공식 Rollback 절차가 없다.

`main`의 추가 Commit 0개는 수집 시점의 값이다. 최신 여부는 [릴리스 목록](https://github.com/openai/codex/releases)에서 다시 확인한다.

[[tech/devtools/codex-rust-alpha-release/README|전체 학습 경로]] · [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|서명 검증 범위]]

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases)
