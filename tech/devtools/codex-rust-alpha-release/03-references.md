---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 조사 질문별 원문 안내

| 확인할 질문 | 원문과 확인 위치 |
|---|---|
| 공식적으로 무엇을 발표했나? | [Release 페이지](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23)의 Pre-release 배지와 본문 |
| 태그는 어느 소스를 가리키나? | [태그로 Commit 조회](https://api.github.com/repos/openai/codex/commits/rust-v0.181.0-alpha.23)의 최상위 `sha`와 [Commit 화면](https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a)의 Verified 표시 |
| 어떤 파일이 업로드됐나? | [Release JSON](https://api.github.com/repos/openai/codex/releases/498336837)의 `assets[]`, `zipball_url`, `tarball_url` |
| 버전 순서는 어떻게 비교하나? | [SemVer 2.0.0](https://semver.org/lang/ko/) 9항과 11항의 사전 배포 식별자 및 우선순위 |

## 자료를 갱신하는 법

최초 화면 수집 때는 Assets 목록 로딩에 실패했다. 2026-12-27 REST API 조회에서 파일명과 digest를 추가 확인했다. 이후 결과가 다르면 두 시점의 Release ID, `updated_at`, Asset ID와 digest를 함께 기록한다. 파일명이 같아도 내용이 같은지는 digest를 비교해야 알 수 있다.

변경 내역을 조사할 때는 먼저 비교 기준 태그가 실제로 존재하는지 확인한다. [GitHub Compare](https://github.com/openai/codex/compare)에서 기준 태그와 이번 태그를 선택하고, 관련 PR과 테스트 결과를 대조한다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a
- https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name
- https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
- https://semver.org/lang/ko/
