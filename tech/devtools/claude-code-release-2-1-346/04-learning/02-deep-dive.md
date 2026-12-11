---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

## `claude -p` 종료 코드

테스트 저장소의 `.claude/skills/prompt-failure/SKILL.md`에 아래 fixture를 둔다. Dynamic context를 구성하는 shell 명령 `false`는 실패 상태를 반환한다.

```markdown
---
name: prompt-failure
description: Check the exit status when dynamic context fails.
disable-model-invocation: true
---

Fixture output: !`false`
```

```sh
for format in text json; do
  if claude -p '/prompt-failure' --output-format "$format"; then
    result=0
  else
    result=$?
  fi
  printf '%s exit=%s\n' "$format" "$result"
done
```

두 호출 모두 기대 종료 코드는 `1`이다. CI wrapper에서도 같은 실패 분기로 이어지는지 확인한다. 장시간 명령을 쓰는 팀은 별도 fixture에서 10분을 넘는 timeout을 설정하고 사용하는 `claude -p`, Agent SDK, cloud 경로에서 완료 시각과 결과를 확인한다.

## OpenTelemetry와 gateway

- 테스트 환경에서 실패 turn을 만들고 span status `error`와 `error.type`을 확인한다. 경보 쿼리를 같은 시간 범위에 적용해 집계와 대조한다.
- `OTEL_LOG_TOOL_DETAILS`를 켜고 span에서 모델에 제공된 도구 이름을 확인한다. 기본값이 꺼진 `OTEL_LOG_SYSTEM_PROMPTS`를 켜면 terminal·SDK의 custom 및 appended system prompt가 span에 기록된다. 테스트용 prompt로 기록 범위를 확인한다.
- Gateway 요청의 `metadata.user_id`에서 `cc_entrypoint`를 확인한다. `CLAUDE_CODE_ATTRIBUTION_HEADER=0`으로 같은 요청을 보내 해당 필드가 빠지는지 확인한다.

## MCP 설정과 결과

1. 테스트 MCP 서버 설정에 가짜 `Authorization` 값과 secret 환경값을 넣는다. `claude mcp get test-mcp`에서 해당 값이 `[REDACTED]`로 표시되는지 확인한다.
2. 도구별 한도를 설정하지 않은 테스트 서버에서 60,000자짜리 문자열을 반환하는 도구를 백그라운드로 실행한다. 결과가 파일에 저장되고 후속 단계가 전체 내용을 읽을 수 있는지 확인한다.
3. 같은 도구의 `anthropic/maxResultSizeChars`를 결과 길이보다 높여 저장 방식이 바뀌는지 확인한다. `tools.listChanged`를 선언하지 않는 테스트 서버의 도구 목록 변경이 재연결 없이 반영되는지도 확인한다.

## Sandbox와 runner

- Linux에서 기존 환경이 `PATH` 순서로 `bwrap`·`socat`을 골랐는지 확인한다. 시스템 외 경로가 필요한 환경은 관리형 `sandbox.bwrapPath`·`sandbox.socatPath`의 실행 파일로 정상 동작하는지 확인한다.
- macOS에서 `sandbox.allowNewRepositories`를 켜고 테스트 프로젝트 안에 Git 저장소를 생성한다. macOS와 Linux에서 Claude Code나 Agent SDK를 설치하는 `npm ci` 및 업데이트 단계는 sandbox 밖에서 실행한다.
- 보존 디스크에서 runner 세션을 재개한 뒤 브랜치와 미커밋 변경을 확인한다. Runner의 `/metrics`에서 배정 대기 시간을 찾고 환경 secret 만료 시각 metric과 Git 자격 증명 관련 로그를 점검한다.

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
