---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames — Language Agent의 Prompt Cache 비용과 수명을 관리하는 Context 계층

> **한 줄 정의**: Frame은 이름과 버전이 있는 byte-stable prompt prefix에 공유·수명 정책, 호출별 cost/reset ledger, 기록된 트래픽을 재생하는 replay evaluation을 결합한 사용자 소유의 선언적 context 단위다.

## Overview

Memory는 에이전트가 아는 정보를, Skills는 작업 절차를 관리한다. Frames는 여러 호출에 반복되는 prompt prefix를 고정하고, 어떤 호출이 얼마나 오래 공유할지 정하며, 그 정책의 비용을 추적한다.

2026년 7~11월 단일 개발자의 production workspace에서 관측한 **206,753회 모델 호출과 14,022개 세션**에서 prompt token의 **89.9%**가 cache에서 제공됐고 **9.3%**가 cache write였다. Cache write는 전체 **input spend의 54~68%**를 차지했다. 이 수치는 해당 workload의 관측값이며, 초록에는 범위의 산정 방식과 도입 후 실측 절감률이 제시되지 않는다.

## Learning Path

- [ ] [[tech/ai/agent-prompt-cache-frames/01-overview|Overview]]에서 관측 수치와 Frame의 네 구성 요소를 살핀다.
- [ ] [[tech/ai/agent-prompt-cache-frames/02-ecosystem|Ecosystem]]에서 Memory, Skills, provider prompt cache의 역할을 비교한다.
- [ ] [[tech/ai/agent-prompt-cache-frames/03-references|References]]에서 논문 정보와 관측 범위를 확인한다.
- [ ] [[tech/ai/agent-prompt-cache-frames/04-learning/01-getting-started|시작하기]]에서 prefix hash와 두 비용 지표를 계산한다.
- [ ] [[tech/ai/agent-prompt-cache-frames/04-learning/02-deep-dive|Deep Dive]]에서 현행 정책과 후보 정책을 replay한다.
- [ ] [[tech/ai/agent-prompt-cache-frames/05-projects|Projects]]에서 실전 과제를 하나 골라 검증한다.
- [ ] [[tech/ai/agent-prompt-cache-frames/cheatsheet|Cheatsheet]]로 지표의 분모와 운영 점검 항목을 확인한다.

## When To Use

- 여러 세션이 공통 시스템 지시문이나 Skill 지시문을 반복해서 사용한다.
- Cache hit rate가 높고 입력 비용도 커서, 어느 버전이나 호출에 write 비용이 집중되는지 확인해야 한다.
- Timestamp와 호출별 cache 사용량을 확보해 공유 범위나 수명 변경을 배포 전에 비교할 수 있다.

## When Not To Use

- 일회성 호출이 대부분이거나 prefix가 매번 달라 재사용 기회가 드물다.
- 입력 비용에서 cache write 비중이 작아, 우선 해결할 비용 항목이 따로 있다.
- 사용량이나 가격을 확보하기 어렵다면 실제 비용에 연결할 수 있는 관측부터 마련한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/thin-harness-fat-skills|Thin Harness, Fat Skills]]에서 반복되는 Skill 지시문을 어떻게 관리하는지 살펴본다.

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
- [DOI](https://doi.org/10.48550/arXiv.2612.25352)
