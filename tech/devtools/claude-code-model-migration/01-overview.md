---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

## What

| 모델 | Model ID | Context | 발표 단가 (Mtok당) |
|---|---|---:|---:|
| Claude Opus 5.6 | `claude-opus-5-6` | 1M | $4/$20 |
| Claude Sonnet 5.6 | `claude-sonnet-5-6` | 1M | $2/$10 |

Sonnet의 발표 단가는 각 항목에서 Opus의 절반이다. 작업별 품질, 지연시간, 세션당 비용은 작업 입력과 출력으로 별도 측정한다.

## Why

같은 `opus` 또는 `sonnet`으로 새 세션을 열어도 플랜, provider와 저장 방식에 따라 실제 모델이 달라진다. 계정에 저장한 5.5 선택은 5.6으로 이동하지만 설정에 적은 고정 ID는 유지된다. 5.6은 effort `medium`으로 시작하며 5.5의 effort와 auto-compact window를 이관하지 않는다. 전환 전후를 비교할 때 실제 model ID, effort, auto-compact window를 함께 기록한다.

## Features

| 영역 | v2.1.354에서 확인할 동작 |
|---|---|
| 모델 선택 | Third-party provider의 `/model`에서 저장된 alias 행을 다시 선택해도 alias가 유지된다. Foundry·Bedrock·Vertex에서 alias와 지정한 fallback이 모두 가용하지 않으면 같은 계열의 이전 버전이 응답한다. 새 기본 모델의 quota 부족은 요청 실패나 대기로 이어질 수 있다. |
| Headless | 2.1.353에서 content filter로 중단된 structured output이 성공으로 보고되던 회귀가 수정됐다. `tools` 목록이 있는 agent의 schema 출력 누락과 background 결과 전 조기 종료, 완료 후 지연 종료, scheduled wakeup 및 종료 신호 처리도 수정됐다. |
| Cloud agent | 동시 실행 한도를 넘긴 subagent는 슬롯이 생길 때 시작된다. Tool call 도중 종료된 cloud 세션은 재개 시 호출이 시작됐고 결과는 미확인이라는 상태를 전달한다. 외부 효과가 있는 호출은 재시도 전 대상 시스템에서 처리 여부를 확인한다. |
| Worktree와 저장 | 자체 worktree에서 변경을 시작하기 전 한도에 도달한 agent가 재개 후 main checkout을 수정하던 문제와, 상위 세션 삭제로 내부 중지 세션의 미커밋 변경이 사라지던 문제가 수정됐다. `sshfs` 저장 실패 시 기존 파일이 보존된다. Remote Control 시작 실패 시 복귀 세션의 worktree와 unpushed commit도 보존된다. |
| Sandbox·connector | `sandbox.filesystem.ask`는 지정 경로를 열기 전에 승인을 요구한다. Connector 파일 전송은 터미널·VS Code·desktop app에서 지원되며 `-p`는 제외된다. 업로드는 connector별 첫 전송 전에 승인을 요청한다. 다운로드는 `~/.claude/projects` 아래 `connector-downloads`에 저장된다. Team·Enterprise에서는 owner가 File transfers를 켠다. |
| Hooks | `SubagentStop`의 구조화 출력 차단과 `last_assistant_message` 조회는 되돌려졌다. `StructuredOutput`의 `PreToolUse`에서 검증한다. `mcp_tool` hook은 재시도될 수 있으며, 재시도까지 실패했을 때 동작을 차단하려면 `"onFailure": "block"`을 쓴다. |

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
