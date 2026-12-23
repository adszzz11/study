---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Rust v0.180.0의 실행 제어와 세션 안정성

> **한 줄 정의**: Codex Rust v0.180.0은 로컬 실행 옵션을 확장하고, 장기 MCP 작업의 진행 상황을 표시하며, 세션 복구와 Linux sandbox의 안정성을 개선한 릴리스다.

## Overview

- **Rust CLI·TUI** — 실행별 reasoning 설정과 출력 제어가 늘었다. TUI에서는 턴이 진행 중이어도 세션을 시작하거나 스레드를 재개할 수 있다.
- **MCP·app-server** — 장기 도구 작업을 완료까지 추적한다. TUI와 `codex exec`에 진행 상황을 표시하며, app-server 클라이언트의 업데이트 수신 방식도 문서화됐다.
- **Managed policy·Linux sandbox** — 조건을 충족하는 `workspace-write` 세션의 기본 reviewer가 바뀌었다. Linux에서는 여러 경로 표현과 동시 실행에서도 파일 접근 제약을 유지하도록 수정했다.
- **세션 기록·관측성** — pre-turn compaction이 새 입력을 고려한다. Cloud 재연결과 `/export`의 기록 처리도 개선됐으며, OpenTelemetry 설정 예제와 회전형 TUI 진단 로그가 추가됐다.

## Learning Path

- [ ] [[tech/devtools/codex-rust-release/README|학습 경로]] — 이번 릴리스로 확인할 운영 흐름을 고른다.
- [ ] [[tech/devtools/codex-rust-release/01-overview|Overview]] — 실행 제어, 승인, sandbox, 세션 상태의 역할을 파악한다.
- [ ] [[tech/devtools/codex-rust-release/02-ecosystem|Ecosystem]] — CLI, TUI, app-server, Cloud 중 실습 경로를 고른다.
- [ ] [[tech/devtools/codex-rust-release/03-references|References]] — 릴리스 요약과 변경 근거를 대조한다.
- [ ] [[tech/devtools/codex-rust-release/04-learning/01-getting-started|시작하기]] — 동일한 diff에서 리뷰 옵션을 하나씩 바꿔 본다.
- [ ] [[tech/devtools/codex-rust-release/04-learning/02-deep-dive|Deep Dive]] — 장기 MCP 작업의 진행과 세션 복구를 확인한다.
- [ ] [[tech/devtools/codex-rust-release/05-projects|Projects]] — 실습을 팀의 실행 기준과 업그레이드 점검에 적용한다.
- [ ] [[tech/devtools/codex-rust-release/cheatsheet|Cheatsheet]] — 옵션의 적용 범위와 검증 항목을 빠르게 찾아본다.

## When To Use

- 반복 작업과 코드 리뷰에서 작업별 CLI 실행 조건을 명시할 때
- MCP 작업의 진행을 사용자에게 보여 주고 최종 결과까지 확인할 때
- 업그레이드 후 Cloud 재연결, 대화 내보내기, Linux sandbox의 동작을 점검할 때

## When Not To Use

- Codex 전체의 설치나 초기 설정이 목적이라면 아래 Codex 개요부터 읽는다.
- 경쟁 도구 선정, 시작 시간 개선 폭 측정, MCP 재시도나 전달 보장 설계에는 별도 자료와 검증이 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/openai-codex-agent/README|OpenAI Codex 개요]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
