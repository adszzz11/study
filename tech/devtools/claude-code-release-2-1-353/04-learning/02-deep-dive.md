---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 후속 turn의 JSON 응답 계약

1. 시작하기에서 만든 단일 turn JSON과 동일한 schema를 기준으로 삼는다.
2. 테스트용 background work 또는 agent가 완료 후 결과를 보고하도록 구성한다. 최초 답변과 후속 결과에 다른 식별값을 쓰고, 기록에서 background 완료가 실제로 다음 turn을 시작했는지 확인한다.
3. `claude -p --output-format json`으로 수집한 결과에서 `earlier_results`가 이전 답변을 보존하는지 검사한다. `--json-schema`도 함께 쓴 실행에서는 최종 `structured_output`이 schema를 충족하는지 독립적으로 검사한다.
4. 다른 세션 메시지로 후속 turn을 시작할 수 있는 환경이라면 동일한 schema 검사를 실행한다. 이 시나리오에 해당하는 수정은 `structured_output`이다.
5. 지원 환경에서 응답 중 fallback model 전환을 관찰한 경우 CLI와 SDK의 결과가 비어 있지 않은지 비교한다.

```bash
jq '{has_earlier_results: has("earlier_results"),
     earlier_results,
     has_structured_output: has("structured_output"),
     structured_output}' follow-up.json
```

## MCP 가시성 및 연결 상태

- 테스트 MCP 서버에 읽기 전용 일반 도구와 app-only 도구를 구성한다. App-only 도구는 `_meta.ui.visibility: ["app"]` 메타데이터를 사용한다.
- 서버 제공 Skill이 표시되는지 확인한다. 모델에 제공된 도구 목록을 확인하고, Mod에서 `$.mcp.call`의 `{ asApp: true }` 옵션으로 app-only 도구를 호출한 결과와 비교한다. 결과에 `structuredContent`와 `_meta`가 있다면 보존 여부를 기록한다.
- HTTP 서버를 재시작한 뒤 다시 호출하고, 도구 추가 이후 갱신된 목록이 유지되는지 확인한다. 호출마다 테스트 식별자를 남겨 서버 로그에서 한 요청에 대응한 실행 횟수를 비교한다.
- Local `stdio` 서버는 테스트 문자열을 `stderr`로 출력하고 Claude Code debug log에서 찾는다.

## 세션 복구와 파일 상태

1. 임시 Git 저장소에 `a.txt`와 `b.txt`를 준비하고 세션 ID와 시작 상태를 기록한다. 대화 A에서 `a.txt`를 수정하고 대화 B에서 `b.txt`를 수정한다.
2. 체크포인트가 없는 시나리오에는 별도 대화 C를 준비한다. Claude Code의 편집 기록을 만들지 않고 필요하면 외부 편집기로 관찰용 파일을 수정한다. A 또는 B를 연 상태에서 C로 `/resume`한 뒤 `/rewind` 결과를 확인한다.
3. 명령 실행 직전과 직후의 `git status --short`와 `git diff -- a.txt b.txt`를 비교한다. A와 B의 파일이 각각 그대로인지 확인한다. 새로 생긴 파일은 `git status --short`에서도 확인한다.
4. Background 실행을 중단한 경우 완료된 결과가 회수되는지, 중단한 작업이 다시 실행되는지 확인한다. Cloud 또는 Remote Control에서 workflow를 재개할 때는 이미 완료된 agent의 실행 횟수와 산출물을 비교한다.

## 권한 및 설정 우선순위

| 실습 | 기대 관찰 |
| --- | --- |
| 테스트용 차단 요청 두 개를 준비하고 첫 요청에서 `Ctrl+X D` 입력 | 첫 요청을 거부한 뒤 다음 프롬프트가 표시된다. |
| Foreground에서 테스트 사이트의 `always allow`를 `/permissions`로 삭제 | 세션을 재시작하기 전에 다음 요청에 변경이 적용된다. |
| 사용자 설정과 프로젝트 설정을 충돌시켜 `disableAllHooks`, `disableSkillShellExecution`, `"skipWebFetchPreflight": false`를 각각 확인 | 해당 사용자 설정이 프로젝트의 `.claude/settings.json`보다 우선하고 `settings.local.json`이 더 높은 우선순위를 갖는다. |
| 보호 대상이 읽기 전용인 테스트용 `mcp_tool` hook에서 연결 장애 관찰 | 차단되는 조건에서 기본 동작과 `onFailure: "continue"` 설정 결과를 기록한다. |

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
