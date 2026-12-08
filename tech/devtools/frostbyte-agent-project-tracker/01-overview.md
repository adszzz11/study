---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

Frostbyte는 작업 계획과 진행 기록을 사람이 보드·Dashboard에서, 에이전트가 MCP를 통해 읽고 갱신하는 프로젝트 트래커다. 사용자 요청은 Feedback Portal에서 받고, 제품팀은 이를 Signal로 검토해 구현 Task와 연결한다.

## Why

새 세션에는 다음 작업을 고르는 근거, 다른 세션의 진행 상황, 이번 Release의 남은 범위가 필요하다. Task는 시작할 때 읽는 입력이자, 작업을 마친 뒤 담당자와 후속 세션이 검증 결과와 구현 이유를 읽는 기록이 된다.

- **작업 선택** · 데모에서 에이전트는 포털 투표 수 버그 `FB-341`의 높은 우선순위, 고객 보고 4건, `v1.17` 배정을 근거로 선택한다. 수정과 테스트 전후에 상태를 `In Progress`와 `Done`으로 갱신하고 요약을 남긴다. 테스트 통과 수와 수정 내역은 데모 출력이다.
- **결정 인수인계** · 투표 없이 요청을 팔로우하는 Task `#346`의 Activity에는 에이전트가 팔로워 정보를 Signal에 저장하기로 한 이유가 남는다. 후속 작업자는 한 사용자가 출시 이메일을 중복 수신하는 일을 피하려 했다는 배경을 확인할 수 있다.

## Features

| 구성 요소 | 제품 자료에서 살펴볼 흐름 |
|---|---|
| Tasks · Backlog · Areas | 버그·기능·개선으로 Task를 분류하고 Area와 Release에 연결한다. Task 예시 상세 화면에 마지막 에이전트 업데이트, Evidence, Activity가 함께 나온다. |
| What’s Next · Project Health | 예시의 후보 추천 근거에는 우선순위, 고객 보고, 릴리스 차단 여부, 유휴 기간, 담당자, 기한이 나온다. Dashboard는 정체 작업, 긴급 버그, 릴리스 진행률을 보여준다. |
| Agent · MCP | 제품 소개에 Claude Code, Codex, Cursor, Grok과 범용 MCP client가 나온다. 세션 예시는 작업 선택, 상태 변경, 요약 저장을 보여준다. |
| Releases | `Active`, `Upcoming`, `Completed`별로 목표일과 상태별 Task 수, 남은 일을 확인한다. 제품 설명에서는 에이전트가 작업을 시작하기 전에 Release를 확인한다. |
| Signals · Feedback Portal | 포털 요청과 통화·인터뷰에서 직접 수집한 피드백을 검토해 Task에 연결한다. 공개 화면에는 Feedback, Roadmap, Changelog가 있다. |

## 기술스택과 확인 범위

- **Agent 연동** · Model Context Protocol(MCP), 공개 연동 주소 `https://getfrostbyte.dev/mcp`, Claude Code·Codex·Cursor·Grok 호환 표기.
- **계획과 실행** · Claude·ChatGPT에서 세운 계획을 코딩 에이전트가 이어받고 상태, 결정, 완료 요약을 Task에 기록하는 흐름을 제시한다.
- **제품 워크플로** · Task·Area·Release로 계획을 관리하고, Dashboard에서 진행을 보며, Signals·Feedback Portal로 피드백을 연결한다.
- **공개 자료의 범위** · backend 언어, frontend framework, database, hosting, MCP transport, 동시성 제어, 추천 가중치는 자료에서 확인되지 않는다.

[[tech/devtools/frostbyte-agent-project-tracker/README|학습 경로]]

## Sources

- [Frostbyte – Project tracker for coding agents](https://getfrostbyte.dev/?via=hn)
