---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 · 배포 근거 정리

## 1. Assets 196개의 의미 확인하기

**목표**는 화면 표시 수와 API가 반환한 파일 수를 각각 기록하고 차이가 있다면 설명할 근거를 찾는 것이다. Bash에서 GitHub CLI와 jq로 메타데이터만 조회한다.

```bash
(
  set -eo pipefail
  repo=openai/codex
  tag=rust-v0.181.0-alpha.22
  id=$(gh api "repos/$repo/releases/tags/$tag" | jq -er '.id | numbers')
  gh api --paginate "repos/$repo/releases/$id/assets?per_page=100" |
    jq -s 'add // [] | {
      count: length,
      unique_ids: (map(.id) | unique | length),
      missing_digest: (map(select(.digest == null)) | length),
      files: map({id, name, size, digest})
    }'
)
```

- `--paginate`로 모든 페이지를 읽고 `jq -s`로 페이지 배열을 모은다. 명령이 실패하면 부분 출력은 폐기한다.
- `count`와 `unique_ids`가 다르면 중복 ID를 조사한다. 화면 수와 다르면 조회 시각, 자동 생성 Source archive 포함 여부, 게시 후 파일 변경 여부를 확인한다.
- 실제 파일명과 설명에서 확인되는 항목만 OS, CPU, 압축 형식, 서명 등으로 분류한다. 모호한 항목은 미분류로 남긴다.

**완료 기준**은 화면 수, API 수, 고유 ID 수, digest 누락 수를 구분한 표다. 파일 수에서 지원 플랫폼 수를 추론하지 않는다.

## 2. 변경 주장 한 건 검토하기

[공개 Releases](https://github.com/openai/codex/releases)에서 비교할 이전 Tag를 직접 고른다. 동일 계열의 직전 공개본인지 확인하기 어렵다면 선택한 기준과 이유를 명시한다.

| 확인 단계 | 기록할 내용 |
|---|---|
| 범위 고정 | 기준 Tag와 대상 Tag, 각각의 전체 SHA |
| 변경 후보 찾기 | GitHub Compare의 파일 경로, 관련 PR 링크 |
| 동작 검토 | 동일한 입력에 대한 두 빌드의 결과 또는 관련 테스트 로그 |
| 결론 작성 | 관찰한 차이, 재현 조건, 아직 알 수 없는 점 |

예를 들어 “Sandbox 동작이 바뀌었다”는 주장에는 관련 코드와 동작을 보여 주는 테스트가 필요하다. 릴리스 제목만 확보했다면 **판정 보류**로 기록한다. 비교 범위 안에 변경이 있어도 정확한 최초 도입 버전은 추가 확인이 필요하다.

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases)
