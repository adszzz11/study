---
date: 2026-12-13
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 릴리스 식별자 기록

| 구분 | 값 |
|---|---|
| 표시 버전 | `0.177.4` |
| Git 태그 | `rust-v0.177.4` |
| 화면에 표시된 짧은 commit SHA | `50c90d2` |
| 비교 시작 태그 | `rust-v0.177.3` |

## 로컬 clone에서 대조

두 태그가 있는 `openai/codex` clone에서 실행한다. `^{commit}`은 태그가 가리키는 commit을 확인하는 Git revision 표기다.

```sh
git rev-parse --verify 'rust-v0.177.3^{commit}'
git rev-parse --verify 'rust-v0.177.4^{commit}'
```

- [ ] 두 명령이 전체 SHA를 반환했는지 확인한다.
- [ ] `.4`의 전체 SHA가 수집본의 `50c90d2`로 시작하는지 확인한다.
- [ ] 태그가 빠져 있으면 공식 저장소가 설정된 remote를 확인하고 필요한 태그를 가져온 뒤 다시 실행한다.

다음 실습에서 두 태그의 변경을 조사한다. [[tech/devtools/codex-rust-release/04-learning/02-deep-dive|Deep Dive]]

[[tech/devtools/codex-rust-release/README|릴리스 분석으로 돌아가기]]

## Sources

- [Release 0.177.4 · openai/codex · GitHub](https://github.com/openai/codex/releases/tag/rust-v0.177.4)
- [git-rev-parse](https://git-scm.com/docs/git-rev-parse)
