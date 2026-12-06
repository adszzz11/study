---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 이슈와 봇 요청에 넣을 항목

```text
증상 / 사전 상태 / 입력 및 재현 절차 / 실제 결과 / 기대 동작
수정 전 재현 결과와 사용한 테스트 명령
수정 범위 / 수정 후 같은 조건의 결과 / 관련 기존 테스트 결과
미실행 항목과 이유
```

## Git에서 변경 확인

```sh
git status --short
git diff
git diff --cached
```

`git status --short`로 새 파일과 수정 파일을 찾고, 두 diff 명령으로 각각 작업 트리의 미스테이징 변경과 스테이징된 변경을 읽는다. 새로 생긴 untracked 파일은 내용을 직접 확인한다. 봇이 이미 커밋했다면 시작 커밋을 기준으로 `git diff <base-commit> HEAD`를 실행해 커밋된 변경을 확인한다.

## 리뷰 체크리스트

- [ ] 같은 입력과 사전 상태에서 수정 전 증상과 수정 후 결과를 확인했다.
- [ ] 회귀 테스트의 기대값이 요청의 통과 기준에 해당한다.
- [ ] 변경 파일과 테스트 범위를 대조했다.
- [ ] 실행 명령과 결과를 기록했고 미실행 항목의 이유를 남겼다.

## Sources

- [git-diff 공식 문서](https://git-scm.com/docs/git-diff)
