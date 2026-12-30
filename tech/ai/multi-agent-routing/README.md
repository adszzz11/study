---
date: 2026-12-31
tags: [tech]
type: tech-tool-study
status: draft
---

# 대규모 Multi-Agent Routing 아키텍처와 LLM의 라우팅 수용 한계

> **한 줄 정의**: 수천 개의 Sub-agent, Tool, Skill 중 사용자 요청에 맞는 실행 대상을 Semantic Search, Cross-encoder Reranker, LLM Selection으로 좁혀 정확도·지연시간·비용의 균형을 맞추는 Training-free Routing 아키텍처.

## Overview

“월별 인스턴스 비용이 왜 올랐지?”라는 요청에는 청구서 조회, 사용량 모니터링, 비용 원인 분석이 모두 관련된다. Router는 이 가운데 **사용자가 원하는 결과를 만들어 줄 대상**을 골라야 한다.

연구진은 AWS Support 운영 트래픽에서 구성한 내부 데이터(1,200개 이상)와 공개 Benchmark(9,700개 이상)에서 3단계 방식을 평가했다. 두 수치는 전체 Sub-agent 수다. 한 번의 Prompt에서 LLM이 안정적으로 구분한 후보 수는 초록만으로 알 수 없다.

```text
Registry N → Semantic Search K → Cross-encoder M → LLM 선택 1
```

이 노트에서 N, K, M은 설명용 기호다. 실습에서는 정답이 어느 단계에서 사라지는지 추적하고 서비스 목표에 맞는 후보 수를 구한다.

## Learning Path

- [ ] [[tech/ai/multi-agent-routing/01-overview|Overview]]에서 Context Window와 선택 능력의 차이를 설명한다.
- [ ] [[tech/ai/multi-agent-routing/02-ecosystem|Ecosystem]]에서 전체 나열과 검색 기반 구성을 비교한다.
- [ ] [[tech/ai/multi-agent-routing/03-references|References]]에서 초록의 수치와 비교 범위를 확인한다.
- [ ] [[tech/ai/multi-agent-routing/04-learning/01-getting-started|시작하기]]에서 요청 한 건을 손으로 라우팅한다.
- [ ] [[tech/ai/multi-agent-routing/04-learning/02-deep-dive|Deep Dive]]에서 단계별 손실과 수용 한계를 계산한다.
- [ ] [[tech/ai/multi-agent-routing/05-projects|Projects]]에서 동일한 평가셋으로 세 구성을 비교한다.
- [ ] [[tech/ai/multi-agent-routing/cheatsheet|Cheatsheet]]로 실패 원인을 점검한다.

## When To Use

- Agent가 자주 추가되어 전체 설명을 매 요청마다 전달하는 비용이 클 때
- 비슷한 기능 사이에서 오선택이 잦고, 검색과 최종 판단의 오류를 분리해 측정할 수 있을 때

## When Not To Use

- 명시적인 명령이나 서비스 코드로 대상이 유일하게 결정될 때
- 소수의 후보를 직접 제시해도 목표 정확도와 응답 시간을 만족할 때
- 여러 Agent의 실행 순서와 의존성을 정해야 할 때는 별도의 Orchestration 설계도 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-orchestration/README|Agent Orchestration]]

## Sources

- [Zhang, Nguyen, Bhargava (2026) · arXiv 초록](https://arxiv.org/abs/2612.45484)
