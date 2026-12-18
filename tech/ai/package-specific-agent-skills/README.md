---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# acumen과 package-specific agent skill 최적화

> **한 줄 정의**: acumen은 모델 파라미터를 수정하지 않고, coding agent가 특정 package를 사용할 때 읽는 skill 문서를 실행 결과에 따라 개선하고 별도 task에서 검증하는 framework다.

## Overview

Package 전용 skill을 배포하기 전에 두 가지를 확인한다. Agent가 필요한 task에서 skill을 로드하는가? 그리고 skill을 제공했을 때 task 성공률이 높아지는가?

acumen은 Python package `decoupler`의 omics enrichment analysis task에서 이 질문을 평가했다. Codebase에서 단일 prompt로 생성한 skill은 no-skill baseline 대비 통계적으로 유의한 성공률 개선을 보이지 않았다. 연구진은 agent 실패를 바탕으로 skill을 반복 수정하고, validation에서 버전을 선택한 뒤 held-out test에서 평가했다.

- Claude Fable 5.1로 최적화한 skill은 held-out 평균 성공률 **93%**를 기록했다. No-skill baseline은 **54%**였다.
- 같은 조건에서 평균 skill 로드율은 미최적화 skill의 **45%**에서 **85%**로 올랐다. 연구진은 평가한 7개 모델 모두에서 성능 개선과 run당 평균 비용 증가가 없었다고 보고했다.
- GPT-6 Astra로 최적화한 skill은 평균 성공률 **62%**, 평균 로드율 **56%**였다. 두 optimizer의 결과 차이는 이 `decoupler` 실험에서 관찰됐다.

## Learning Path

- [ ] [[tech/ai/package-specific-agent-skills/01-overview|Overview]]에서 최적화 흐름과 실험 결과를 읽는다.
- [ ] [[tech/ai/package-specific-agent-skills/02-ecosystem|Ecosystem]]에서 no-skill, 단일 prompt, 수동 작성, 반복 최적화를 비교한다.
- [ ] [[tech/ai/package-specific-agent-skills/03-references|References]]에서 논문의 지표와 비교 조건을 확인한다.
- [ ] [[tech/ai/package-specific-agent-skills/04-learning/01-getting-started|시작하기]]에서 성공 판정과 baseline을 만든다.
- [ ] [[tech/ai/package-specific-agent-skills/04-learning/02-deep-dive|심화]]에서 실패를 분류하고 validation과 held-out test를 설계한다.
- [ ] [[tech/ai/package-specific-agent-skills/05-projects|Projects]]에서 릴리스 평가, optimizer 교차 평가, API 회귀 점검 중 하나를 설계한다.
- [ ] [[tech/ai/package-specific-agent-skills/cheatsheet|Cheatsheet]]로 실행 기록과 배포 후보를 점검한다.

## When To Use

- Coding agent가 특정 package의 입력 형식, API 호출 순서, 결과 해석에서 반복적으로 실수할 때.
- 대표 task와 성공 판정 기준을 마련할 수 있고, package 릴리스에 포함할 skill 후보를 비교해야 할 때.
- 같은 skill이 지원 대상 agent model 여러 개에서 작동하는지 확인해야 할 때.

## When Not To Use

- Task가 일회성이어서 반복 평가와 버전 관리에 드는 비용을 회수하기 어려울 때.
- 성공 기준이나 skill 로드 여부를 관측하기 어려워 수정 효과를 평가할 수 없을 때.
- 실제 실패의 원인이 package 버그나 실행 환경 문제여서 코드나 설정을 고쳐야 할 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/writing-great-skills/README|Writing Great Skills]] — skill의 description, 실행 절차, 완료 조건을 설계하는 방법.

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
