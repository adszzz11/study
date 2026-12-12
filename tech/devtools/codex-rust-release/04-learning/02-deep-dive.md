---
date: 2026-12-13
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## Commit과 최종 파일 상태

두 태그를 확인한 clone에서 실행한다.

```sh
git log --oneline rust-v0.177.3..rust-v0.177.4
git diff --stat rust-v0.177.3 rust-v0.177.4
git diff --name-status rust-v0.177.3 rust-v0.177.4
```

- `git log A..B`는 B에서 조상 방향으로 도달할 수 있는 commit 중 A에서도 도달할 수 있는 commit을 제외해 보여준다.
- `git diff --stat A B`는 두 끝점의 최종 파일 상태 간 차이를 요약한다. 중간에 적용했다가 되돌린 변경은 commit 목록에 남을 수 있다.
- 변경 파일을 찾았으면 `git diff A B -- 경로`로 해당 파일을 조사하고, 사용 중인 기능에 어떤 영향이 있을지 가설을 기록한다.

## Asset 검증

확보한 산출물마다 다음 항목을 채운다. 제공 여부를 확인하지 못한 항목은 `미확인`으로 기록한다.

| 항목 | 기록할 내용 |
|---|---|
| 배포 파일 | 파일명, 다운로드 URL, 릴리스 태그, 패키지 형식 |
| 대상 환경 | OS, CPU architecture, 실제 테스트한 환경 |
| 무결성 | 공식 checksum 또는 서명 자료의 위치와 대조 결과 |

`Assets 196`은 수집 화면의 표시 수치다. 실제 파일을 식별한 뒤 설치 재현 여부를 확인한다.

[[tech/devtools/codex-rust-release/README|릴리스 분석으로 돌아가기]]

## Sources

- [Release 0.177.4 · openai/codex · GitHub](https://github.com/openai/codex/releases/tag/rust-v0.177.4)
- [GitHub Compare](https://github.com/openai/codex/compare/rust-v0.177.3...rust-v0.177.4)
- [git-log](https://git-scm.com/docs/git-log)
- [git-diff](https://git-scm.com/docs/git-diff)
