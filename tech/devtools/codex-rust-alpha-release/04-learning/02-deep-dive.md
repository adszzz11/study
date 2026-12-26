---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# Verified Commit과 파일 무결성 구분하기

## 어떤 증거가 필요한가?

| 검증 대상 | 이번 조사에서 확인한 것 | 남은 질문 |
|---|---|---|
| Commit | GitHub Verified, Key ID `B5690EEEBB952194` | 태그 자체에도 서명이 있는가? |
| Artifact integrity | 업로드마다 API에 SHA-256이 있다. | 로컬 파일의 실제 값과 같은가? |
| Artifact authenticity | `.sigstore`로 끝나는 파일이 16개 있다. | 서명 대상과 서명자 신원이 기대한 값과 일치하는가? |
| Build provenance | 소스와 게시자 식별 가능 | 해당 소스에서 이 파일을 만든 빌드 증명이 있는가? |
| 의존성과 재현성 | 이 조사에서 판정 보류 | SBOM과 독립적인 재현 빌드 결과가 있는가? |

## 실습 · Linux x86_64 musl 압축본 대조

[[tech/devtools/codex-rust-alpha-release/04-learning/01-getting-started|시작하기]]에서 얻은 Bash 변수 `release`를 사용한다. 아래 예제는 약 129 MB를 임시 디렉터리에 다운로드한다. 압축을 풀거나 실행하지 않으며 서브셸이 종료되면 임시 파일을 지운다. `curl`과 `shasum`이 필요하다.

```bash
(
  set -eu
  name=codex-x86_64-unknown-linux-musl.tar.gz
  expected=b90b938cbb12c96e8c8bef87829c21ec7d453f7ddb66c0aad3e9ed1f353959e4
  url="https://github.com/openai/codex/releases/download/rust-v0.181.0-alpha.23/$name"
  jq -e --arg url "$url" --arg digest "sha256:$expected" '
    .id == 498336837 and
    any(.assets[]; .browser_download_url == $url and
        .size == 129028704 and .digest == $digest)
  ' <<< "$release" >/dev/null
  tmp=$(mktemp -d)
  trap 'rm -f "$tmp/$name" && rmdir "$tmp"' EXIT
  cd "$tmp"
  curl -fsSL --proto '=https' -o "$name" "$url"
  printf '%s  %s\n' "$expected" "$name" | shasum -a 256 -c -
)
```

- **OK**가 나오면 받은 압축본의 바이트가 기록한 digest와 일치한다. 압축을 푼 실행 파일에는 다른 digest가 필요하다.
- **검사 실패** 시 사용을 보류한다. API 값의 변경, 잘못 고른 파일, 전송 중단을 차례로 확인한다. 기대값을 새 값으로 바로 덮어쓰지 않는다.
- **서명 검증**은 별도 단계다. 같은 이름의 `.sigstore` 파일이 압축본과 내부 바이너리 중 무엇을 대상으로 하는지, 어떤 issuer와 workflow identity를 신뢰할지 먼저 확인한다. 이 실습은 그 검증을 수행하지 않는다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://github.com/openai/codex/commit/73adfb04db67c661281955624a338d24e60dd09a
- https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
- https://docs.sigstore.dev/cosign/verifying/verify/
