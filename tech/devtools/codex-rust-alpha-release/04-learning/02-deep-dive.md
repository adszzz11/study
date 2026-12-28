---
date: 2026-12-29
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 · 배포 파일과 소스의 연결 검증

## 1. Assets 전체 페이지 확인

인증된 GitHub CLI에서 아래 함수를 실행한다. 첫 요청이 실패하면 목록 조회를 중단한다. 각 페이지의 첫 줄에는 항목 수가, 이어지는 행에는 파일별 정보가 나온다.

```bash
list_codex_assets() {
  local repo=openai/codex tag=rust-v0.181.0-alpha.34 release_id
  release_id=$(gh api "repos/$repo/releases/tags/$tag" --jq '.id') || return 1
  case "$release_id" in ''|*[!0-9]*) return 1 ;; esac
  gh api --paginate "repos/$repo/releases/$release_id/assets?per_page=100" \
    --jq '("page_count=" + (length | tostring)), (.[] | [.name, .size, (.digest // "unknown")] | @tsv)'
}
list_codex_assets
```

명령이 성공한 경우에만 각 `page_count`를 합산한다. 수집본의 196과 다르면 조회 시각, 자동 생성된 소스 압축 파일의 집계 여부, 누락된 페이지부터 확인한다. 로딩 실패를 0건으로 기록하지 않는다.

## 2. 파일을 분류하고 검증하기

파일명에서 OS, CPU, 압축 형식을 각각 추출한다. 같은 대상의 압축본과 checksum 파일은 서로 다른 행으로 유지한다. 설치 패키지, 보조 실행 파일, 서명 파일은 가능한 분류 예시다. **196개라는 수만으로 지원 플랫폼 수나 기능 동등성을 추정할 수 없다.**

신뢰할 수 있는 경로에서 SHA-256 기대값을 확보했고 파일이 이미 있다면 macOS에서 다음처럼 비교한다. 경로는 실제 파일로 바꾼다.

```bash
shasum -a 256 "/path/to/downloaded-file"
```

출력의 첫 필드를 기대값의 `sha256:` 뒤 64자리와 대조한다. 불일치하면 실행을 중단한다. 일치해도 기대값의 출처와 빌드 주체는 별도로 확인한다.

## 3. Supply Chain Security 검토표

| 계층 | 수집 결과 | 추가로 필요한 증거 |
|---|---|---|
| Commit | `ca3330c` · Verified · GitHub.com에서 생성 | 전체 SHA와 서명자 정보 |
| Tag | 이름 확인, 서명 미확인 | 서명된 Tag 객체와 신뢰할 키 |
| Artifact | checksum 미확인 | 파일별 기대 digest와 계산값 |
| Binary Signature | 미확인 | 대상 파일의 서명과 발급자 검증 결과 |
| Build Provenance | 미확인 | 해당 digest와 소스 SHA를 연결하는 검증된 증명 |
| SBOM | 미확인 | 같은 버전에 대응하는 구성 요소 목록 |
| Reproducible Build | 미확인 | 독립 빌드의 결과 비교 |

## 4. 이전 버전과 비교하기

로컬 clone에 두 Tag가 모두 있고 비교 기준을 확인한 경우에만 실행한다. `BASE_TAG`에는 직접 확인한 비교 대상 Tag를 설정한다.

```bash
current=rust-v0.181.0-alpha.34
git log --oneline "${BASE_TAG:?Set BASE_TAG}..$current"
git diff --stat "$BASE_TAG" "$current"
```

첫 명령은 현재 Tag에서만 도달 가능한 커밋을, 둘째는 두 시점의 파일 차이를 보여 준다. CLI 동작 변화는 관련 코드와 테스트 결과까지 확인한 뒤 기록한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34
- https://docs.github.com/en/rest/releases/assets#list-release-assets
- https://cli.github.com/manual/gh_api
- https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
- https://git-scm.com/docs/git-diff
