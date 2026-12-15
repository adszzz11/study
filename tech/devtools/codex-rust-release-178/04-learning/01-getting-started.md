---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

## 1. 실습 환경 확인

테스트용 workspace를 열고 설치 버전과 명령 도움말을 확인한다. 실습 결과와 함께 버전, 대화 환경, 모델 설정을 기록한다.

```bash
codex --version
codex exec --help
codex exec resume --help
codex exec fork --help
```

## 2. Goal과 turn 관찰

1. 지원되는 TUI 대화에서 `/goal`만 먼저 입력한다. 다음 메시지로 “테스트 폴더의 파일 목록을 확인하고, 각 Markdown 파일의 제목을 표로 요약한 뒤 누락된 제목이 있는지 확인해 줘”처럼 완료 기준이 있는 작은 작업을 보낸다.
2. `/persistent`로 Persistent mode 상태를 전환해 본다. turn이 sleep 상태에 들어간 경우 `Tab`으로 “빈 파일은 표의 마지막에 배치해 줘” 같은 조건을 보내고 현재 turn에 반영되는지 확인한다. sleep 상태가 나타나지 않으면 해당 항목은 미관찰로 기록한다.
3. CLI에서는 활성 Goal이 있는 테스트 세션에서 같은 유형의 작업을 실행한다. 중간 turn 뒤의 후속 활동과 최종 응답 반환 시점을 기록한다. 활성 Goal을 확인한 실행에서 후속 turn 대기 여부를 판단한다.

## 3. 저장된 설정과 입력 순서 확인

같은 저장 설정에서 시작한 테스트 세션을 준비한다. 한 세션은 `resume`으로 이어가고 다른 세션은 `fork`로 분기한다. session 지정 형식과 override 옵션은 앞서 확인한 도움말을 사용한다.

| 입력·설정 | 넣을 값 | 관찰할 결과 |
|---|---|---|
| 명시적 prompt | `PROMPT_MARKER` 뒤에 이어지는 입력의 표식을 순서대로 적어 달라는 문장 | prompt의 표식이 결합 입력에서 먼저 나타나는지 확인한다. |
| piped stdin | `STDIN_MARKER` | 두 경로에서 stdin이 명시적 prompt 뒤에 붙는지 확인한다. |
| 저장된 설정 | 확인 가능한 model·provider·reasoning effort | override 없이 실행했을 때 저장값이 적용되는지 확인한다. |
| override | 도움말에 표시된 설정 중 하나를 명시 | 해당 설정의 적용값을 기록한다. |

stdin은 `printf '%s\n' 'STDIN_MARKER'`로 만든 뒤 테스트 명령에 pipe로 전달할 수 있다. 입력 결합 순서는 세션 기록에서 확인할 수 있을 때 기록하고, 모델 답변에 나온 표식 순서는 관찰 결과로 남긴다.

다음 실습은 [[tech/devtools/codex-rust-release-178/04-learning/02-deep-dive|JSON 이벤트와 재연결]]에서 이어간다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/pull/66928
- https://github.com/openai/codex/pull/66960
- https://github.com/openai/codex/pull/67523

