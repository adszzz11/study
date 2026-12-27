---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# Commit에서 배포 파일까지 추적하기

## 196개라는 수치 재검토하기

한 플랫폼에 실행 파일, 압축 파일, 서명 파일이 따로 있을 수 있다. 수집 당시 화면의 196개를 해석하려면 파일 목록부터 확보한다. 아래 명령은 Bash와 인증된 GitHub CLI를 사용하며 파일 본문은 다운로드하지 않는다.

```bash
(
  set -euo pipefail
  repo=openai/codex
  tag=rust-v0.181.0-alpha.32
  id=$(gh api "repos/$repo/releases/tags/$tag" --jq '.id')
  gh api --paginate "repos/$repo/releases/$id/assets?per_page=100" \
    --jq '.[] | [.id, .name, .size, (.digest // "unknown")] | @tsv' |
    awk '{print} END {print "API rows:", NR}'
)
```

`--paginate`로 다음 페이지까지 조회한다. 명령이 실패하면 중간에 출력된 행 수는 버린다. 화면과 API의 수가 다르면 조회 시각, 페이지 누락, 자동 생성된 소스 ZIP·tar.gz가 각 목록에 포함되는지 확인한다.

파일명과 배포 문서에서 **Component → OS → CPU Architecture → ABI → Package format** 순으로 분류한다. Checksum과 서명은 대응하는 파일에 연결하고, 근거가 없는 열은 미확인으로 둔다.

## 검증 결과가 적용되는 범위

| 검증 대상 | 답할 수 있는 질문 | 수집 당시 |
|---|---|---|
| Commit signature | 해당 commit의 서명을 GitHub가 검증했는가? | Verified |
| Tag signature | 태그 객체 자체에 유효한 서명이 있는가? | 미확인 |
| Checksum | 받은 바이트가 신뢰할 수 있는 기준 digest와 일치하는가? | 미확인 |
| Artifact signature | 기대한 서명자가 이 파일에 서명했는가? | 미확인 |
| Build provenance | 해당 digest를 생성한 소스와 workflow는 무엇인가? | 미확인 |
| SBOM | 어떤 구성 요소와 의존성이 포함됐는가? | 미확인 |
| Reproducible build | 동일 조건으로 다시 빌드하면 결과가 일치하는가? | 미확인 |

## 판정 연습

가령 다운로드한 파일의 SHA-256이 게시된 값과 일치해도 그 값의 출처가 불분명하면 게시자를 확정할 수 없다. 해당 파일의 attestation이 제공되고 이미 파일을 확보한 경우에만 다음 예시를 적용한다.

```bash
gh attestation verify ./candidate.bin --repo openai/codex
```

`candidate.bin`은 예시 파일명이다. 검증 결과에서 실제 소스 revision과 빌드 workflow가 검토 대상에 맞는지 대조한다. 증명이 없거나 조회에 실패하면 사유를 기록하고, digest 불일치가 발생하면 실행을 중단한다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- [Release assets API](https://docs.github.com/en/rest/releases/assets#list-release-assets)
- [GitHub CLI · attestation verify](https://cli.github.com/manual/gh_attestation_verify)
- [서명 검증 범위](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
