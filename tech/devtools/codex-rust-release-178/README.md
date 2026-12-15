---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Rust 0.178.0 릴리스 분석

> **한 줄 정의**: Codex Rust 0.178.0은 대화의 권한·작업공간 상태를 보존하고, 여러 turn에 걸친 Goal 실행과 CLI 자동화의 관측성을 개선한 릴리스다.

## Overview

대화를 전환·재개·fork할 때 각 대화의 권한과 workspace 폴더가 유지된다. 재연결 후 권한 변경을 확인할 수 없으면 queued prompt가 보류된다. Cloud에서는 놓친 답변과 편집 중인 draft를 복구하고, 전달 여부가 불확실한 메시지를 검토 대기 상태로 둔다.

- **Codex Rust CLI·TUI** — 지원 대화에서 `/goal`, `/persistent`, `Tab` steer를 사용한다. `codex exec`는 활성 Goal의 후속 turn을 기다리며, `--json`은 중간 활동과 warning을 보고한다.
- **모델·대화 설정** — 모델을 설정하지 않은 적격 개인·기업 계정의 새 대화는 GPT-6.3 Astra를 기본으로 사용한다. `resume`과 `fork`는 override가 없으면 저장된 model·provider·reasoning effort를 유지한다.
- **app-server·Cloud·MCP** — 이력의 turn metadata와 이미지·tool output 지연 로딩을 지원한다. Cloud에서 skill을 선택하고 로컬에서 custom MCP footer를 설정할 수 있다.
- **실행·배포** — exec server는 연결당 기본 최대 32개 요청을 동시에 처리하면서 파일 변경과 프로세스별 stdin 쓰기의 순서를 유지한다. Linux·macOS sandbox는 보호 대상 workspace metadata를 읽기 전용으로 유지하고 Linux x86-64 musl 빌드는 구형 CPU 호환성을 넓혔다.

## Learning Path

- [ ] [[tech/devtools/codex-rust-release-178/01-overview|Overview]] — 대화 상태, 권한, Goal 완료 경계 이해
- [ ] [[tech/devtools/codex-rust-release-178/02-ecosystem|Ecosystem]] — TUI·Cloud·CLI와 이력 조회 방식 선택
- [ ] [[tech/devtools/codex-rust-release-178/03-references|References]] — 릴리스 요약과 changelog에서 근거 확인
- [ ] [[tech/devtools/codex-rust-release-178/04-learning/01-getting-started|시작하기]] — Goal 실행과 resume·fork 입력 순서 관찰
- [ ] [[tech/devtools/codex-rust-release-178/04-learning/02-deep-dive|Deep Dive]] — JSON 이벤트 분류와 Cloud 재연결 관찰
- [ ] [[tech/devtools/codex-rust-release-178/05-projects|Projects]] — 리포터, 이력 뷰어, 동시성 검증 도구 설계
- [ ] [[tech/devtools/codex-rust-release-178/cheatsheet|Cheatsheet]] — 명령과 운영 조건 빠르게 확인

## When To Use

- 여러 turn이 필요한 작업을 Goal로 실행하고, TUI에서 진행 중인 turn에 조건을 추가할 때
- CLI 자동화가 중간 활동과 warning을 기록하면서 프로세스의 최종 결과까지 기다려야 할 때
- app-server 클라이언트에서 이력 목록을 먼저 표시하고 사용자가 펼친 항목의 상세 데이터를 읽을 때

## When Not To Use

- 모델이나 외부 코딩 도구의 품질·속도·비용을 비교해 도입을 결정할 때. 이 목적에는 별도 벤치마크가 필요하다.
- 기존 JSON 파서가 알려진 이벤트만 수용하는 운영 파이프라인에 곧바로 적용할 때. 먼저 추가 이벤트와 warning 처리 경로를 확인한다.
- 작업이 첫 turn 직후 종료돼야 하는 호출에서 활성 Goal을 사용할 때. Goal의 후속 turn까지 실행 시간이 늘어날 수 있다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/openai-codex-agent/README|OpenAI Codex]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0

