---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

## What

Claude Code v2.1.346은 terminal, VS Code, 비대화형 CLI, Agent SDK, 원격 세션의 상태 보존과 운영 신호를 개선한 릴리스다.

## Why

같은 저장소를 여러 세션이 다루면 세션 삭제, 편집 승인, Rewind의 대상 범위가 작업 보존에 직접 영향을 준다. 업그레이드 후에는 다른 세션이 사용 중인 worktree와 그 안의 미커밋 변경, 승인 전에 사용자가 보완한 diff, 원본 세션만 편집한 파일을 각각 확인한다.

중단과 재개 검증에는 입력 처리, 실행 취소, 대화 복원이 필요하다. Esc 뒤 새 입력을 처리하는지, Stop 이후 기존 실행이 멈추는지, gateway를 거쳐 재개할 때 이전 thinking과 prompt cache가 유지되는지 각각 관찰한다.

## 핵심 특징

| 실행 경계 | 변경 | 확인할 항목 |
|---|---|---|
| 대화 이력과 subagent | 이전 요약보다 앞선 메시지를 고른 `Summarize from here`의 이력 누락, 큰 `CLAUDE.md` 변경 후 긴 대화의 `Prompt is too long`, 출력 한도에 닿을 때의 요약 잘림을 수정했다. `Monitor`를 시작한 subagent의 조기 종료와 재개 시 작업 유실도 수정했다. | 요약에 보존된 제약과 subagent가 반환한 결과를 각각 확인한다. |
| Worktree와 IDE | 배경 세션 삭제가 공유 worktree와 미커밋 변경을 지우던 문제를 수정했다. VS Code에서는 사용자 diff 편집과 동시 저장, 분기 세션의 Rewind 범위를 수정했다. | 세션별 worktree와 파일 내용, `git diff`를 전후 비교한다. |
| 중단과 재개 | `/compact`나 `!` 명령을 Esc로 취소한 뒤 입력이 무시되던 문제를 수정했다. Cloud와 self-hosted 세션의 Stop은 이전 메시지 재실행과 자체 주기로 반복하는 `/loop` 문제를 수정했다. 모델 별칭을 쓰는 gateway의 재개 시 thinking과 prompt cache 유실도 수정했다. | 입력 처리 여부, Stop 이후 실행 기록, gateway 재개를 각각 확인한다. |
| Sandbox와 hook | macOS는 `sandbox.allowNewRepositories`를 켜면 프로젝트 내부에서 Git 저장소를 clone하거나 생성할 수 있다. macOS·Linux는 Claude Code 프로그램 파일을 읽기 전용으로 유지한다. Linux는 시스템 `bwrap`·`socat`을 사용한다. Auto mode는 Claude가 편집한 `PreToolUse`·`PermissionRequest` hook 실행 스크립트도 검사한다. | Linux의 관리형 바이너리 경로와 Claude Code·Agent SDK 패키지의 설치 단계를 점검한다. |
| 자동화 | `claude -p`의 `text`·`json` 출력에서 prompt 구성 실패 시 종료 코드 `1`을 반환한다. `claude purge`는 읽을 수 없는 transcript 폴더를 표시하고 `1`로 종료한다. `claude -p`, Agent SDK, cloud 세션의 10분 초과 timeout 조기 중단을 수정했다. | CI 실패 분기와 호출 환경별 timeout을 확인한다. |
| MCP와 plugin | `claude mcp get`은 secret header와 환경값을 `[REDACTED]`로 표시한다. 백그라운드 도구 결과가 50,000자를 초과하면 파일에 저장하며, 도구별 한도를 높일 수 있다. `tools.listChanged`를 선언하지 않는 서버의 도구 갱신을 수정했고, plugin 제거 시 저장 옵션이나 secret 잔류 가능성을 경고한다. | 설정 조회 코드, 결과 파일을 읽는 후속 단계, plugin 제거 경고를 확인한다. |
| Trace와 gateway | Span에 `error.type`, 요청 설정, 도구 이름이 추가됐다. 실패 turn의 status는 `error`다. Gateway의 `metadata.user_id`에 `cc_entrypoint`가 추가된다. | 경보 쿼리의 실패 집계와 gateway 메타데이터는 각 수집 지점에서 확인한다. |
| Self-hosted runner | 환경 secret 만료 30일 전부터 일일 경고를 내고 만료 시각 metric을 제공한다. runner별 `/metrics`에서 세션 큐 대기 시간을 제공하며, Git 자격 증명 부족으로 시작할 수 없는 세션에 조치가 담긴 로그를 남긴다. | 배정 대기 시간, 자격 증명 로그, 만료 시각을 확인한다. |

보존 디스크를 쓰는 self-hosted runner는 세션 브랜치가 추가한 파일의 내용이 달라졌거나 해당 파일에 Git filter가 적용된 경우 원래 브랜치에서 다시 시작한다. 릴리스는 이 수정 범위를 ‘대부분의 경우’로 설명한다. 팀 환경에서 재개 후 브랜치와 미커밋 변경을 함께 확인한다.

## Provider 호환성

| 환경 | 적용 조건과 변경 |
|---|---|
| Vertex AI | Claude Code가 인식하지 못하는 model ID로 web search를 호출할 때 발생하던 `400`을 수정했다. |
| Bedrock | Endpoint가 `eager_input_streaming`을 거부할 때 도구가 포함된 요청이 실패하던 문제를 수정했다. |
| AWS GovCloud Bedrock | `ANTHROPIC_BEDROCK_BASE_URL`이 GovCloud host를 지정하면 긴 파일 쓰기의 진행을 표시한다. `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING=0`으로 끌 수 있다. |

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
