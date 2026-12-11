---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

## 준비

버려도 되는 테스트 저장소에서 실습한다. CLI 버전, VS Code 확장 버전, 실행 환경을 결과와 함께 기록한다.

```sh
claude --version
git worktree list --porcelain
git status --short
git diff
git diff --cached
```

`git status --short`에 표시되는 새 파일은 목록과 내용을 함께 확인한다.

## 중단과 대화 복원

1. `/compact` 처리 중 Esc를 누른다. 고유한 문구가 담긴 다음 메시지를 보내 새 turn에서 처리되는지 확인한다.
2. 이전 요약 전에는 “외부 패키지 금지”, 요약 후에는 “결과는 JSON” 같은 제약을 각각 남긴다. `/rewind`에서 이전 요약보다 앞선 메시지를 고르고 `Summarize from here`를 선택한다. 새 요약이나 이어지는 답변에서 두 제약을 확인한다.
3. Cloud나 self-hosted 세션에서는 시간만 기록하는 자체 주기의 `/loop`를 실행한다. Stop 뒤 이전 메시지의 turn이나 다음 예정 주기의 기록이 생기는지 확인한다.

## 파일 편집과 세션 경계

| 실습 | 절차와 기대 결과 |
|---|---|
| VS Code diff 승인 | Claude가 만든 diff에 사용자 편집을 추가한다. 터미널에서 Yes로 승인하고 저장한 뒤 두 변경이 함께 남았는지 확인한다. |
| 공유 worktree | 동일한 경로의 worktree를 쓰는 두 테스트 세션을 준비하고 추적 중인 파일을 수정한다. `claude agents`에서 한 백그라운드 세션을 삭제한 뒤 다른 세션의 worktree와 미커밋 변경이 보존되는지 확인한다. |
| 분기 세션 Rewind | Claude가 작업 중일 때 보낸 메시지를 기준으로 세션을 분기한다. 분기 세션에서 Rewind code를 실행한 뒤 원본 세션만 추가하거나 수정한 파일이 유지되는지 확인한다. |

다음 실습은 [[tech/devtools/claude-code-release-2-1-346/04-learning/02-deep-dive|Deep Dive]]에서 이어진다.

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
