---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# CoEMA — 적응 전략과 학습 환경의 공동 진화를 통한 지속적 모델 적응

> **한 줄 정의**: CoEMA는 지연된 피드백에서 모델 업데이트의 기여도를 추정하고, 적응 전략(Adaptation Skills)과 학습 환경(Learning Environments)을 양방향으로 공동 진화시키는 Self-Evolving Online Data Agent다.

## Overview

월요일에 모델을 세 번 업데이트하고 금요일에 정확도 상승을 확인했다. 다음에 같은 변화가 오면 세 번 모두 반복해야 할까? CoEMA는 두 질문을 연결한다.

- **어떤 결정을 반복할까?** 특정 업데이트를 생략한 경우와 비교하고, 과거 기록을 재생해 기여도 추정이 유지되는지 살핀다.
- **무슨 상황을 더 연습할까?** 전략이 실패한 조건을 찾아 실제로 관측한 분포 변화(Distribution Drift)의 범위 안에서 새 학습 상황을 만든다.

이 노트는 제공된 초록 요약을 바탕으로 연구 아이디어를 설명한다. 숫자와 코드는 원리를 확인하기 위한 독립적인 예제다.

## Learning Path

- [ ] [[tech/ai/coema-online-model-adaptation/01-overview|Overview]]에서 피드백 도착 시점과 예측 시점을 구분한다.
- [ ] [[tech/ai/coema-online-model-adaptation/02-ecosystem|Ecosystem]]에서 주기적 재학습과 공동 진화의 차이를 비교한다.
- [ ] [[tech/ai/coema-online-model-adaptation/03-references|References]]에서 초록의 주장과 본문에서 확인할 항목을 구분한다.
- [ ] [[tech/ai/coema-online-model-adaptation/04-learning/01-getting-started|시작하기]]에서 세 업데이트의 기여도를 계산한다.
- [ ] [[tech/ai/coema-online-model-adaptation/04-learning/02-deep-dive|Deep Dive]]에서 Replay와 환경 생성의 검증 조건을 설계한다.
- [ ] [[tech/ai/coema-online-model-adaptation/05-projects|Projects]]에서 미경험 Drift에 대한 전이 실험을 설계한다.
- [ ] [[tech/ai/coema-online-model-adaptation/cheatsheet|Cheatsheet]]로 결과 해석 전 점검 항목을 확인한다.

## When To Use

- 정답이 늦게 도착해 여러 업데이트 중 어떤 결정을 유지할지 판단하기 어려울 때
- 실제 Drift 사례가 적어 새 환경에서도 적응 전략이 통하는지 평가하고 싶을 때

## When Not To Use

- 분포가 안정적이고 일회성 학습으로 목적을 달성할 수 있을 때
- 과거 모델이나 예측 기록이 없어 비교 경로를 검증할 수 없을 때는 먼저 기록 체계를 마련한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/antibrittle-agents/README|Antibrittle Agents]] — 에이전트 실패를 관찰하고 개선하는 관점

## Sources

- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872)
