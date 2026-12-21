---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep dive

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

## Headless 성공 조건

아래 예시는 이미 정의된 agent `schema-reader`에 제한된 `tools` 목록을 설정한 환경에서 실행한다. 새 임시 디렉터리에 stdout과 stderr를 보관해 종료 코드와 함께 검토한다.

```bash
run_dir="$(mktemp -d)"
if claude -p --agent schema-reader --output-format json \
  --json-schema '{"type":"object","properties":{"ok":{"type":"boolean"}},"required":["ok"],"additionalProperties":false}' \
  '구조화된 결과로 ok가 true인 객체 하나를 반환해.' \
  > "$run_dir/stdout.json" 2> "$run_dir/stderr.log"; then
  exit_code=0
else
  exit_code=$?
fi
printf 'exit=%s artifacts=%s\n' "$exit_code" "$run_dir"
```

| 시나리오 | 완료 판정 |
|---|---|
| 정상 실행 | 종료 코드와 최종 결과를 확인하고, JSON 결과에 포함된 구조화 값을 schema로 검증한다. |
| Content filter 중단 | 기존 중단 기록이나 공급된 fixture로 소비 로직이 성공 처리하지 않는지 확인한다. 적용 중인 정책을 우회하지 않고 중단 상태와 구조화 결과 유무를 점검한다. |
| Background subagent 완료 | 별도 실습에서 subagent 결과에 식별 가능한 값을 넣는다. 최종 응답에 그 값이 도착하고 프로세스가 완료 후 종료하는지 확인한다. 종료 시각과 최종 결과 건수를 함께 기록한다. |
| 종료 신호 | 격리된 실행에서 background 대기 중 SIGTERM 또는 Ctrl+C를 보내 stdout·stderr·종료 코드를 수집한다. 중단을 완료로 처리하지 않는지 확인한다. |

Hook에서 구조화 출력을 검사하려면 `StructuredOutput`의 `PreToolUse`를 사용한다. v2.1.353에서 추가된 `SubagentStop` 차단과 `last_assistant_message` 조회는 v2.1.354에서 되돌려졌다.

## Worktree 격리

1. 폐기 가능한 저장소에서 자체 worktree를 가진 background agent를 시작한다. Agent가 파일을 바꾸기 전에 중지된 시점과 재개 이후의 main checkout과 agent worktree를 비교한다. 릴리스가 명시한 회귀 조건은 usage limit 또는 turn limit 이후의 재개다.
2. 상위 background 세션 안에서 시작한 별도 세션을 중지하고 미커밋 추적 파일과 새 파일을 남긴다. 폐기 가능한 fixture에서 상위 세션을 삭제한 뒤 내부 세션의 변경이 보존되는지 확인한다.
3. Git diff와 untracked 경로를 함께 확인한다. 작업 트리 위치와 비교 결과를 점검 기록에 남긴다.

```bash
git -C "$main_checkout" status --short
git -C "$main_checkout" diff HEAD
git -C "$agent_worktree" status --short
git -C "$agent_worktree" diff HEAD
```

Cloud 재개 실습에서는 tool call이 시작되고 결과가 미확인인 사례를 별도로 기록한다. 외부 상태 변경이 포함된 호출은 대상 시스템에서 결과를 확인한 뒤 재시도 여부를 판단한다.

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
