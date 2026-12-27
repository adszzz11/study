---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# 릴리스 검토용 참고 자료

## 질문별로 원문 찾기

| 질문 | 먼저 볼 곳 | 기록할 값 |
|---|---|---|
| 어떤 버전을 게시했는가? | Release 페이지와 REST API의 Get a release by tag name | `tag_name`, `prerelease`, `author.login`, `published_at` |
| 어떤 소스를 가리키는가? | 태그에서 연결되는 commit 페이지 | 전체 SHA와 서명 검증 상태 |
| 어떤 파일이 올라왔는가? | List release assets | 발행한 파일의 `id`, `name`, `size`, 제공되는 경우 `digest` |
| 무엇이 바뀌었는가? | Release 본문과 기준 버전 대비 commit 비교 | 기준 SHA, 대상 SHA, 관련 PR과 테스트 |
| 빌드가 해당 소스에서 나왔는가? | 제공된 경우 Artifact attestation | 파일 digest, 저장소, workflow, 소스 revision |

## 자료를 인용할 때

- 원문에서 보인 시각과 API의 UTC 시각을 각각 기록한다. 시간대를 모르는 원문 시각을 임의로 변환하지 않는다.
- GitHub 문서는 필드와 검증 절차를 설명한다. 특정 릴리스가 그 절차를 모두 수행했다는 증거는 해당 실행 기록이나 검증 결과에서 찾는다.
- 비교 기준을 알 수 없다면 `alpha.31`을 직전 배포로 가정하지 않는다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [Release 원문](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- [Commit f0f36e6](https://github.com/openai/codex/commit/f0f36e6)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name)
- [GitHub REST API · Release assets](https://docs.github.com/en/rest/releases/assets#list-release-assets)
- [Commit 비교](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/viewing-and-comparing-commits/comparing-commits)
- [Artifact attestations](https://docs.github.com/en/actions/concepts/security/artifact-attestations)
