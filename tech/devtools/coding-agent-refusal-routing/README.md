---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse의 코딩 에이전트 거부 감지와 모델 전환

> **한 줄 정의**: unrefuse는 Pi, Claude Code, OpenCode에서 모델의 응답 거부를 감지하고, 사용자 확인 또는 Autopilot 설정에 따라 다른 모델로 같은 요청을 다시 보내는 plugin이다.

## Overview

정상적인 개발 요청이 과도하게 거부되는 over-refusal이 발생하면 사용자는 거부 여부를 판단하고, 대체 모델을 고르고, 같은 작업을 다시 요청해야 한다. unrefuse는 이 과정을 한 흐름으로 묶는다. Provider가 명시적 중단 신호를 보내면 즉시 감지하고, 나머지 응답은 regex로 선별한 뒤 저비용 모델이 응답 텍스트만 읽어 분류한다.

Pi와 OpenCode에서는 기존 모델 구성으로 해당 턴을 다시 실행한다. Claude Code에서는 자체 fallback 이후 `/elsewhere`로 외부 모델의 텍스트 답변을 받을 수 있다. 전환 시 컨텍스트가 cache 없이 다시 전송되므로, 모델 선택 화면의 예상 비용과 데이터를 받는 provider를 함께 확인한다.

## Learning Path

- [ ] [[tech/devtools/coding-agent-refusal-routing/01-overview|Overview]]에서 거부 감지와 재시도 흐름을 읽는다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/02-ecosystem|Ecosystem]]에서 호스트별 전환 방식과 제약을 비교한다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/03-references|References]]에서 원문과 테스트 위치를 확인한다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/04-learning/01-getting-started|시작하기]]에서 테스트와 호스트별 관찰을 진행한다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/04-learning/02-deep-dive|Deep Dive]]에서 합성 응답으로 분류와 종료 조건을 검증한다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/05-projects|Projects]]에서 정확도, 전환 비용, 작업 완료 여부를 기록한다.
- [ ] [[tech/devtools/coding-agent-refusal-routing/cheatsheet|Cheatsheet]]에서 명령과 설정을 찾아본다.

## When To Use

- 공개 코드 설명이나 문서 요약처럼 정상적인 요청이 거부되어 대체 모델을 평가할 때
- 재전송할 컨텍스트와 provider를 검토할 수 있고, 해당 턴을 다시 실행하는 데 드는 비용을 감당할 수 있을 때

## When Not To Use

- 비밀값이나 고객 데이터가 포함되어 다른 provider로의 전달이 허용되지 않을 때
- 컨텍스트 재전송 비용이나 외부 호출 횟수를 엄격히 제한해야 할 때
- Claude Code에서 외부 모델이 파일 편집이나 명령 실행까지 직접 수행해야 할 때
- Provider 정책에 따라 정당하게 거부된 요청일 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/ai/agent-orchestration/README|Agent Orchestration]]

## Sources

- [day50-dev/unrefuse 저장소](https://github.com/day50-dev/unrefuse)
- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
