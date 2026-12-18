---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

Claude Code v2.1.353은 CLI와 SDK가 결과를 반환하는 시점, Background에서 작업을 이어가는 시점, 사용자 권한 결정이 실행에 반영되는 시점의 동작을 수정한 릴리스다. 확장 기능으로는 MCP 서버가 제공하는 Skills의 GA와 Mods의 app-only 도구 호출이 포함된다.

## Why

한 turn이 끝난 뒤에도 background task의 완료나 다른 세션의 메시지가 후속 turn을 시작할 수 있다. 호출자에게는 먼저 끝난 답변을 회수하는 일과 마지막 응답에서 schema 출력을 받는 일이 서로 다른 검증 항목이다. 대화형 사용자는 터미널을 닫거나 Remote Control을 나중에 연결하더라도 완료된 결과, 중단 상태, 열려 있는 승인 요청이 올바르게 처리되는지 확인해야 한다.

## 특징

| 영역 | 릴리스에서 확인된 변경 | 검증 포인트 |
| --- | --- | --- |
| Turn과 결과 | Background work로 후속 turn이 시작되면 `earlier_results`에 이전 답변이 담긴다. Background work 또는 다른 세션의 메시지가 후속 turn을 시작할 때 `structured_output`이 빠지는 문제와 CLI·SDK fallback 응답이 비는 문제를 각각 수정했다. | Turn을 시작한 이벤트, 이전 답변, schema 결과, fallback 응답을 따로 기록한다. |
| Background와 재개 | Background 전환 도중 터미널을 닫으면 명령이 종료되는 문제와 agent 중단 시 이미 끝난 결과가 누락되는 문제를 수정했다. Cloud와 Remote Control의 workflow는 재시작 뒤 이어질 수 있고, 순서가 뒤바뀌어 먼저 끝난 agent도 재실행하지 않도록 개선됐다. | 완료 결과 회수, 중단 상태 유지, 재시작 뒤 agent별 실행 횟수를 확인한다. |
| MCP 확장 | 서버 제공 Skills가 GA다. Mods의 `$.mcp.call`에 `{ asApp: true }`를 전달하면 모델에 표시되지 않는 `_meta.ui.visibility: ["app"]` 도구를 호출할 수 있다. | Skill 제공 여부, 모델에 제공된 도구 목록, Mod 호출 결과를 따로 확인한다. |
| MCP 연결 | HTTP notification stream만 끊겼을 때 호출이 실패하는 문제, 서버 재시작 뒤 `Invalid session ID`로부터 재연결하지 못하는 문제, 늦게 도착한 이전 tool list가 새 목록을 덮는 문제를 수정했다. 특정 인증 오류 이후 호출이 중복되는 사례도 수정했다. | 재연결 이후 응답, 최신 tool list, 요청별 부수 효과 횟수를 확인한다. |
| 권한 | `Ctrl+X D`로 차단 사이트나 명령을 거부하고 다음 프롬프트로 넘어간다. Auto mode의 모든 provider에서 `permissions.deny`, `autoMode.soft_deny`, `autoMode.hard_deny`가 모델에 표시된다. Foreground에서는 `/permissions`에서 사이트의 `always allow` 규칙을 삭제하면 즉시 해제된다. | 설정, 모델에 표시된 규칙, 승인 결정, 실제 실행 여부를 기록한다. |
| Hook과 설정 | `mcp_tool` hook은 서버 연결이나 세션이 끊길 때 일부 상황에서 보호 대상 동작을 차단한다. `onFailure: "continue"`로 계속 진행할 수 있다. | 연결 장애 처리와 설정 파일의 우선순위를 점검한다. |
| 파일과 작업공간 | 체크포인트가 없는 대화로 복귀한 뒤 `/rewind`가 이전 대화의 파일을 덮어쓰거나 지우는 문제를 수정했다. 일부 줄을 `@`로 참조한 작은 파일이나 Claude가 읽는 중 저장한 Jupyter notebook의 편집을 덮어쓰는 문제도 수정됐다. | 세션별 수정 파일과 사용자가 마지막에 저장한 상태를 비교한다. |

## 배포 환경별 호환성

- **Custom gateway** — `ANTHROPIC_AUTH_TOKEN`과 custom `ANTHROPIC_BASE_URL`을 함께 쓰면 `x-api-key`는 `ANTHROPIC_API_KEY`, `apiKeyHelper`, 또는 custom header로 설정된다. 헤더를 요구하는 proxy에서는 업그레이드 이후 `401` 여부를 확인한다.
- **Self-hosted runner** — Linux public beta에서 `claude self-hosted-agent-proxy`를 통한 Claude Tag 구성을 지원한다. `--hide-token-from-sandbox`는 Windows를 제외한 환경에서 Bash sandbox 명령에 session token의 대체값을 제공한다. Workspace trust 없이 Git을 읽으면 split index에서 실패하며 submodule 검색도 거부된다. 릴리스 노트는 이 Git 동작을 breaking change로 분류한다.
- **Native install** — 2027년 1월 6일부터 release channel이 2.1.353 이전 버전으로 돌아가도 현재 버전을 유지한다. 명시적인 `claude install <version>`으로 해당 버전을 설치할 수 있다.

[[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
