---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 실습 준비

별도 테스트 저장소에서 실행한다. 결과에 버전, OS, 실행 환경(터미널·VS Code·cloud·Remote Control), 권한 모드를 기록한다.

```sh
claude --version
git status --short
```

## UserPromptSubmit 입력 관찰

1. 테스트용 `UserPromptSubmit` hook에서 표준 입력 JSON의 `attachments` 유무와 항목 수를 기록한다.
2. 텍스트만 보낸 뒤 이미지 한 장, 문서 한 개를 각각 첨부해 같은 프롬프트를 보낸다. 이미지 항목에 경로가 있는지 확인한다. 문서는 실제 입력에서 필드를 확인한다.
3. Managed hook을 구성할 수 있다면 테스트용 hook이 잘못된 JSON을 반환하게 하고 아래처럼 실행한다. 응답, 표준 오류, 종료 상태를 기록한다. Windows의 경고는 터미널 텍스트 출력에서 직접 확인한다.

```sh
claude -p "Reply with a short test message." > response.log 2> stderr.log
result=$?
printf 'exit status: %s\n' "$result"
```

실행이 계속된 경우 managed hook 경고가 표준 오류에 나타나는지 확인한다. 첨부 파일은 공개 가능한 샘플을 사용하고 결과에는 경로의 존재 여부만 남겨도 된다.

## 세션 재개와 rewind

1. 추적 중인 테스트 파일의 원본을 기록하고, 대상 파일을 바꾸는 편집을 Claude에 두 번 요청한다. 각 편집 결과를 확인하고 첫 편집 직후의 대화 지점을 표시한다.
2. `/compact`를 실행한 직후 세션을 닫고 같은 세션을 재개한다. 두 번째 편집 이전의 지점으로 코드 rewind를 실행한다.
3. 실제 파일이 첫 편집 직후의 내용과 일치하는지 확인한다. Cloud·Remote Control에서는 재접속 후 같은 파일을 다시 읽어 서버에 저장된 결과까지 확인한다.
4. 별도 실행에서 테스트용 백그라운드 작업을 시작하고 중지한다. 앱을 재시작하거나 세션을 다시 열고 해당 작업이 중지 상태를 유지하는지 상태와 출력으로 확인한다.

```sh
git diff -- path/to/test-file
```

`git diff`에는 원본 대비 첫 편집만 남아야 한다. 실행 환경별 추가 검증은 [[tech/devtools/claude-code-release-2-1-348/04-learning/02-deep-dive|심화 실습]]에서 이어간다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
