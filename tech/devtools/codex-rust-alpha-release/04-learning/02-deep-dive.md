---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · Verified의 검증 범위

## 서명이 가리키는 객체

수집본에서 GitHub는 `cacd49c`가 GitHub.com에서 생성됐고 GitHub의 키 `B5690EEEBB952194`로 서명됐다고 표시했다. 이때 Verified 배지가 붙은 객체는 Commit이다.

| 확인하려는 주장 | 필요한 근거 | 수집본에서의 상태 |
|---|---|---|
| Commit 서명이 검증됐다 | Commit 상세의 Verified 표시 | 확인 |
| Tag 자체가 서명됐다 | 서명된 Tag 객체와 검증 결과 | 미확인 |
| 파일이 공개된 바이트와 일치한다 | 신뢰할 수 있는 digest와 로컬 계산값 비교 | 미확인 |
| 이 파일이 지정한 소스에서 빌드됐다 | 파일 digest와 소스 SHA를 연결하는 검증된 Provenance | 미확인 |
| 같은 입력으로 같은 결과를 얻는다 | 통제된 조건의 독립 재빌드 비교 | 미확인 |
| 의존성을 점검했다 | 해당 빌드의 SBOM과 취약점 검사 결과 | 미확인 |

## Tag가 가리키는 Commit 확인

다음 명령은 Tag 이름을 Commit으로 해석한 결과를 조회한다. `target_commitish`에는 브랜치 이름이 들어갈 수 있으므로 전체 SHA는 Commit 응답에서 읽는다.

```bash
gh api 'repos/openai/codex/commits/rust-v0.181.0-alpha.22' \
  --jq '{sha, verified: .commit.verification.verified,
         reason: .commit.verification.reason}'
```

SHA 앞부분이 수집본과 다르면 두 결과의 조회 시각과 전체 값을 보존하고 비교를 멈춘다. 일치해도 짧은 SHA는 대조 단서로만 쓰고 이후 기록에는 전체 값을 쓴다.

## 파일을 이미 확보했다면

macOS에서 아래 경로를 실제 파일로 교체한다. 실행 파일을 시작하지 않고 SHA-256을 계산할 수 있다.

```bash
shasum -a 256 ./downloaded-file
```

1. 같은 Release의 정확한 파일명과 크기를 확인한다.
2. 신뢰한 출처의 `sha256:…` 값에서 접두어를 제외한 64자리와 계산값을 비교한다.
3. 다르면 실행을 중단한다. 기준값이 없으면 계산값만 기록하고 무결성은 미확인으로 둔다.

같은 배포 경로에서 받은 파일과 digest가 함께 바뀌면 비교만으로 이를 발견하기 어렵다. 출처 확인이 필요한 환경에서는 서명자나 빌드 주체까지 검증할 수 있는 자료를 추가로 요구한다.

## API 문서

- [GitHub REST API · Get a commit](https://docs.github.com/en/rest/commits/commits#get-a-commit)

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [GitHub · Commit signature verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
