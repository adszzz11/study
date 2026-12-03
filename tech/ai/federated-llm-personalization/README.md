---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Federated LLM Personalization — Fine-Tuning에서 Non-Parametric Agent Adaptation까지

> **한 줄 정의**: Federated LLM Personalization은 로컬 학습 데이터를 한곳에 모으지 않고 협업으로 얻은 지식을 각 client의 모델, 작업, 선호, 실행 환경에 맞게 적용하는 접근이다.

## Overview

사용자나 기관이 협업하더라도 공통 해법 하나로 각 client의 작업, 도메인, 선호를 모두 충족하기는 어렵다. Qiao 외의 survey는 무엇을 공유하고 무엇을 로컬에 두며 로컬 정보가 공유 지식의 사용을 어떻게 결정하는지 살핀다.

- **모델 계층** — Homogeneous·heterogeneous LLM fine-tuning으로 공유 학습 신호를 client 모델에 반영한다.
- **Agent 계층** — Prompt template, memory, skill을 client 조건에 맞게 선택해 실행할 때 적용한다.
- **협업 계층** — 허용된 산출물을 교환하고 로컬 학습 데이터는 각 client에서 관리한다.
- **평가 계층** — 공유 지식의 호환성, client별 품질 변화, 학습·통신·추론 비용, privacy evidence를 기록한다.

## Learning Path

- [ ] [[tech/ai/federated-llm-personalization/01-overview|Overview]]에서 공유 대상과 로컬 적응 지점을 구분한다.
- [ ] [[tech/ai/federated-llm-personalization/02-ecosystem|Ecosystem]]에서 다섯 접근과 비용을 비교한다.
- [ ] [[tech/ai/federated-llm-personalization/03-references|References]]에서 survey의 분류와 평가 범위를 확인한다.
- [ ] [[tech/ai/federated-llm-personalization/04-learning/01-getting-started|시작하기]]에서 두 client의 prompt 적응을 비교한다.
- [ ] [[tech/ai/federated-llm-personalization/04-learning/02-deep-dive|Deep Dive]]에서 memory, skill, fine-tuning까지 실험을 넓힌다.
- [ ] [[tech/ai/federated-llm-personalization/05-projects|Projects]]에서 적용 시나리오를 설계한다.
- [ ] [[tech/ai/federated-llm-personalization/cheatsheet|Cheatsheet]]로 실험 조건과 기록 항목을 점검한다.

## When To Use

- 사용자나 기관 간 원본 학습 데이터 이동이 제한되고, 허용된 공유 산출물에서 재사용할 지식을 얻을 수 있을 때.
- 같은 문서 질의응답을 지원하더라도 client별 인용 규칙, 응답 형식, tool 권한이 다를 때.
- 정책이나 절차가 자주 바뀌어 prompt, memory, skill을 갱신하며 개인화 효과를 비교하고 싶을 때.

## When Not To Use

- 공통 설정이 이미 모든 client의 목표를 만족하고 추가 적응 비용이 기대 이득보다 클 때.
- 허용된 공유 산출물이 거의 없거나 공유 신호를 client의 모델 및 실행 환경에서 해석하기 어려울 때.
- 어떤 산출물을 누가 받을 수 있는지 정의하기 어렵거나 필요한 privacy evidence를 확보할 수 없을 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/rag-cag-kag/README|RAG · CAG · KAG]] — 검색으로 가져온 지식을 모델 입력에 반영하는 방법.

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
