---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 최종 응답 확인

```sh
claude -p '세 단락으로 답하세요. 각 단락을 각각 FIRST, SECOND, THIRD로 시작하세요.' > response.txt
```

표준 출력에 세 표식이 순서대로 있는지 확인한다. 마지막 단락만 저장되거나 파일이 비는 현상은 이 릴리스에서 수정됐다. 결과를 비교할 때 CLI 버전, provider, 출력 형식을 함께 기록한다.

## 세션 재개 확인

1. 테스트용 headless 또는 SDK 세션에 “다음 답변을 `RESUME-CHECK`로 시작해”라고 지시하고 세션 ID를 저장한다.
2. 같은 세션에 빈 메시지 또는 무해한 백그라운드 작업 보고가 포함된 경로를 만든다. 원래 지시를 반복하지 않고 동일 ID로 재개해 짧은 응답을 요청한다.
3. 재개한 응답이 이전 지시를 따르는지 확인한다. `claude --bg --resume <id>`를 사용하는 경우, 별도로 첫 turn 전에 백그라운드 사본을 재시작한 뒤 이력 유지 여부를 확인한다.

## Hook과 명령 종료 확인

- Bedrock·Vertex·Foundry 또는 telemetry를 끈 대화형 세션에서 Bash tool의 `PostToolUse` 시각과 payload를 테스트 로그에 남기도록 설정한다.
- 1분 넘게 기다린 후 고정 문자열을 출력하는 명령을 실행한다. 명령이 1분을 넘긴 뒤, 끝나기 전에 subagent 메시지가 도착하도록 실습을 구성한다.

```sh
sleep 90 && printf '%s\n' 'BACKGROUND-DONE'
```

- 명령이 실제로 백그라운드로 이동했다면, hook에서 받은 출력 없는 성공 시각과 작업 결과에 `BACKGROUND-DONE`이 나타난 시각을 비교한다. 메시지가 너무 일찍 도착하거나 작업이 이미 끝난 경우에는 실습을 다시 실행한다.
- 비교 실행에서는 `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS=1`로 새 세션을 시작한다. 이 변수는 모든 백그라운드 작업을 끈다. `claude -p`와 self-hosted runner는 이번 자동 이동 변경의 적용 범위에서 제외된다.

[[tech/devtools/claude-code-release-2-1-352/05-projects|Projects]] · [[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
