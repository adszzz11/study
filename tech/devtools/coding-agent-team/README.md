---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code 단일 세션에서 상시 운영 에이전트 팀으로

> **한 줄 정의**: 코딩 에이전트 팀은 orchestrator가 여러 worker에 구현을 맡기고 결과를 검증·통합하며, 사람은 진행을 막는 결정과 실제 사용 경험의 평가를 맡는 개발 운영 방식이다.

## Overview

RJ Corwin은 SeaCat을 매일 밤 한 시간씩 Claude Code 단일 세션으로 개발했다. 작업 중간에 남은 `TODO` 때문에 완료 판정이 첫 병목이 됐다. Cook으로 구현 재검토와 별도 검증을 묶자, 에이전트가 밤에 작업을 이어가고 저자는 다음 날 결과를 확인할 수 있었다.

병렬 실행을 늘리면서 병목은 사람의 응답 대기, 모델 사용량 한도, 호스트 메모리, 메시지 관리로 옮겨갔다. 여러 호스트로 worker를 분산한 뒤 저자는 밤 한 시간을 플레이테스트에 쓰고, 조작감과 콤보 타이밍을 게임 안에서 조정했다.

- **구현·검증** — Claude Code, Cook, Fable 5, Opus 4.5·5.5, 게임 에셋 작업용 PixelLab
- **실행 환경** — Mac mini, Lima VM, 컨테이너, `tmux`, 추가 노트북과 NVIDIA Nano worker
- **원격 운영** — `ngrok` SSH 터널, Google Cloud의 Buzz, Catbox·ACP·Slack·JEV
- **사람의 판단** — ChatGPT dots 음성 sprint planning, 인게임 slider와 QR 코드

## Learning Path

- [ ] [[tech/devtools/coding-agent-team/01-overview|Overview]] — SeaCat의 운영 구조와 병목 변화 이해하기
- [ ] [[tech/devtools/coding-agent-team/02-ecosystem|Ecosystem]] — 같은 문제에 쓰인 선택지 비교하기
- [ ] [[tech/devtools/coding-agent-team/03-references|References]] — 사례의 출처와 수치 해석 확인하기
- [ ] [[tech/devtools/coding-agent-team/04-learning/01-getting-started|시작하기]] — 작은 기능의 구현과 검증 나누기
- [ ] [[tech/devtools/coding-agent-team/04-learning/02-deep-dive|Deep Dive]] — worker 두 개로 통합 비용과 운영 병목 재기
- [ ] [[tech/devtools/coding-agent-team/05-projects|Projects]] — 미니 캠페인, 두 호스트 Pod, 플레이테스트 도구 만들기
- [ ] [[tech/devtools/coding-agent-team/cheatsheet|Cheatsheet]] — 작업을 맡기거나 결과를 받을 때 확인하기

## When To Use

- 완료 조건과 검증 절차가 분명한 작업을 사람이 자리를 비운 동안에도 진행하고 싶을 때
- 구현을 나눌 수 있고, 결과를 합친 뒤 전체 동작을 확인할 수 있을 때
- 사람이 필요한 결정과 실제 사용 경험의 평가에 시간을 쓰고 싶을 때

## When Not To Use

- 여러 작업이 같은 코드와 설계를 함께 바꿔 순서대로 진행해야 할 때
- 완료 조건이 계속 바뀌어 구현 도중 사람의 판단을 자주 받아야 할 때
- 단일 세션으로 짧게 끝나는 작업이라 배정·검증·통합에 드는 시간이 더 클 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/ai/claude-fable-principles/README|Claude Fable 활용 원칙]]

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
