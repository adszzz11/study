---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · 태그에서 전체 Commit SHA까지

## 로컬 참조 확인

대상 태그가 있는 `openai/codex` 로컬 저장소에서 Bash로 실행한다. 아래 명령은 작업 트리를 전환하지 않는다.

```bash
tag=rust-v0.181.0-alpha.20
ref="refs/tags/$tag"
if sha=$(git rev-parse --verify "$ref^{commit}"); then
  printf 'Commit SHA: %s\n' "$sha"
  case "$sha" in
    11dcfa8*) git show --no-patch --format=fuller "$sha"
              git log -1 --oneline "$sha" ;;
    *) printf '%s\n' '축약 SHA 불일치. 저장소와 태그를 재확인하세요.' >&2 ;;
  esac
else
  printf '%s\n' '로컬 태그 또는 커밋을 찾을 수 없습니다.' >&2
fi
```

`refs/tags/`는 같은 이름의 브랜치와 태그를 구별한다. Annotated Tag는 자체 객체를 가지므로 `^{commit}`으로 최종 커밋까지 따라간다. `git show`의 AuthorDate와 CommitDate는 릴리스 공개 시각과 별개다.

## 결과 해석

| 결과 | 다음 조치 |
|---|---|
| 전체 SHA가 `11dcfa8`로 시작 | 전체 값을 기록하고 원격의 전체 SHA와 대조 |
| 다른 접두사 | 저장소와 태그 출처를 확인할 때까지 비교 중단 |
| 참조 해석 실패 | 현재 저장소와 로컬 태그 유무 확인 |

원격 읽기가 가능하면 아래 명령으로 로컬 참조를 바꾸지 않고 확인한다.

```bash
git ls-remote --tags https://github.com/openai/codex.git 'refs/tags/rust-v0.181.0-alpha.20' 'refs/tags/rust-v0.181.0-alpha.20^{}'
```

`^{}` 행이 있으면 해당 행의 값을 로컬 커밋과 비교한다. Lightweight Tag가 커밋을 직접 가리키면 태그 행의 값을 쓴다. 출력이 비어 있거나 조회에 실패하면 원격 일치는 미확인이다.

## 소스 확인 후 남는 질문

같은 커밋에서도 빌드 도구와 옵션에 따라 파일이 달라질 수 있다. 배포 파일은 이름, OS, CPU 아키텍처, 게시된 Checksum과 서명을 별도로 조사한다. 이 사례에서는 실제 파일 목록을 확보하지 못했으므로 설치 명령은 제시하지 않는다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20
- https://git-scm.com/docs/git-rev-parse
- https://git-scm.com/docs/git-ls-remote
