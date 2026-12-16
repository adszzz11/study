---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 비교 방향 고르기

| 범위 | 답할 질문 | 필요 입력 |
|---|---|---|
| 이전 태그 → `alpha.2` | 이번 릴리스에 어떤 변경이 들어갔는가? | 확인한 이전 태그와 `alpha.2`의 전체 SHA |
| `alpha.2` → `main`의 특정 커밋 | 이 릴리스 이후 어떤 변경이 들어갔는가? | `alpha.2`의 전체 SHA와 검토할 `main`의 전체 SHA |

`55 commits to main since this release`는 수집 당시 두 번째 방향에 해당한다. 같은 비교를 재현하려면 당시 `main`의 정확한 커밋이 필요하다.

## 로컬 소스에서 비교 실습

필요한 태그와 커밋을 확보한 `openai/codex` 체크아웃에서 Bash로 실행한다. 첫 번째 인수에는 확인한 이전 태그를, 두 번째 인수에는 검토 목적의 `main` 전체 SHA를 입력한다.

```bash
inspect_release() (
  set -e
  previous_tag="${1:?이전 태그를 지정하세요}"
  main_sha="${2:?main의 전체 SHA를 지정하세요}"
  previous=$(git rev-parse --verify "refs/tags/${previous_tag}^{commit}")
  alpha=$(git rev-parse --verify 'refs/tags/rust-v0.180.0-alpha.2^{commit}')
  main=$(git rev-parse --verify "${main_sha}^{commit}")

  case "$alpha" in
    19289ab*) ;;
    *) printf '릴리스 페이지와 태그의 커밋 표시가 다릅니다.\n' >&2
       exit 1
       ;;
  esac

  printf 'Previous: %s\nAlpha: %s\nMain: %s\n' "$previous" "$alpha" "$main"
  printf '\nPrevious → Alpha\n'
  git diff --name-status "$previous" "$alpha"
  printf '\nAlpha → Main\n'
  git diff --name-status "$alpha" "$main"
)
# inspect_release '<이전 태그>' '<main 전체 SHA>'
```

변경 목록에서 코드·테스트·설정 경로를 고른다. `git diff <시작 SHA> <끝 SHA> -- <경로>`로 변경 내용을 읽고, 관찰할 동작과 재현 입력을 기록한다. 실행 결과는 검증 가능한 배포물이나 소스 빌드를 확보한 뒤 같은 환경에서 확인한다.

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석 홈]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.2
