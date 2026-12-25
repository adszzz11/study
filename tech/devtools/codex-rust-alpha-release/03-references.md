---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 질문별 참고 자료

| 질문 | 먼저 볼 원문 | 기록할 근거 |
|---|---|---|
| 어떤 빌드인가? | [Release 화면](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22) | Tag, Pre-release 배지, 게시 계정 |
| 정확한 게시 시각은? | [Tag별 Release JSON](https://api.github.com/repos/openai/codex/releases/tags/rust-v0.181.0-alpha.22) | `published_at` 원문과 시간대 |
| 어떤 소스와 연결되는가? | [Commit 상세](https://github.com/openai/codex/commit/cacd49c) | 전체 SHA, 서명 상태, 부모 Commit |
| 파일 목록을 어떻게 읽는가? | [Release Assets API](https://docs.github.com/en/rest/releases/assets#list-release-assets) | Release ID, 페이지별 파일명, 크기, digest |
| 무엇이 달라졌는가? | [Releases 목록](https://github.com/openai/codex/releases)에서 비교 기준 선택 | 두 Tag와 해당 범위의 diff, PR, 테스트 |

## 출처를 기록하는 법

- 이 노트의 수치와 시각은 제공된 수집본을 기준으로 한다. 링크를 다시 열어 얻은 값은 조회 시각과 함께 별도 행에 적는다.
- SemVer와 GitHub 문서는 형식과 필드의 의미를 설명한다. 특정 빌드의 테스트 결과는 해당 실행 기록에서 확인한다.
- 이전 버전은 공개된 Tag 목록에서 선택한다. 번호를 하나 뺀 Tag가 실제로 존재한다고 가정하지 않는다.

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases)
- [GitHub · Commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
- [Semantic Versioning 2.0.0](https://semver.org/lang/ko/)
