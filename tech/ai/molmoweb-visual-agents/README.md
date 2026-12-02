---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# MolmoWeb 2의 Visual Web Agent 학습과 평가

> **한 줄 정의**: MolmoWeb 2는 웹페이지 화면을 보고 브라우저를 조작해 여러 단계의 작업을 수행하는 Qwen3.5 기반 Visual Web Agent 모델군이다.

## Overview

Long-horizon browsing에서는 사이트와 화면이 바뀌어도 사용자가 처음 지정한 조건을 유지해야 한다. MolmoWeb 2는 두 단계의 Supervised Fine-Tuning(SFT)으로 브라우징 능력을 넓힌 뒤, 실제 웹사이트에서 시도한 작업의 결과를 Reinforcement Learning(RL)에 활용한다.

- **모델** · Qwen3.5 기반 멀티모달 모델 4B, 9B, 27B.
- **데이터** · MolmoWebMix 2의 약 34,000개 browsing trajectory로 두 단계 SFT를 진행하고, 2단계에 4,000개 one-step refusal example을 도입한다.
- **학습** · Asynchronous RL로 완료된 시도부터 학습에 활용한다. Model judge가 시도 전체를 한 번에 판정한다.
- **공개 범위** · 모델 가중치, 학습 데이터, 데이터 생성 파이프라인, 학습 코드, 평가 harness, 기술 보고서.

27B의 Online-Mind2Web task success는 SFT 이후 64.8%에서 RL 이후 75.3%로 올랐다(+10.5%p). Odysseys의 perfect completion은 37.8%에서 46.0%로 올랐다(+8.2%p). Odysseys에서는 RL 이후에도 모든 완료 조건을 충족한 작업이 절반 미만이었다.

## Learning Path

- [ ] [[tech/ai/molmoweb-visual-agents/01-overview|Overview]]에서 화면 조작, 두 단계 SFT, RL의 역할을 구분한다.
- [ ] [[tech/ai/molmoweb-visual-agents/02-ecosystem|Ecosystem]]에서 모델별 benchmark와 판정 조건을 비교한다.
- [ ] [[tech/ai/molmoweb-visual-agents/03-references|References]]에서 모델 카드, 실행 코드, 평가 방법을 찾는다.
- [ ] [[tech/ai/molmoweb-visual-agents/04-learning/01-getting-started|시작하기]]에서 4B의 단일 사이트 trajectory를 기록한다.
- [ ] [[tech/ai/molmoweb-visual-agents/04-learning/02-deep-dive|심화]]에서 여러 사이트를 거치는 작업과 judge 평가를 실습한다.
- [ ] [[tech/ai/molmoweb-visual-agents/05-projects|Projects]]에서 읽기 전용 프로젝트를 골라 완료 기준을 정한다.
- [ ] [[tech/ai/molmoweb-visual-agents/cheatsheet|Cheatsheet]]에서 실행 기록과 평가 지표를 점검한다.

## When To Use

- 이미지와 페이지 배치를 읽어야 하는 공개 웹 탐색을 실험할 때.
- 여러 사이트의 정보를 비교하고, 결과의 근거를 trajectory로 검토할 때.
- 브라우징 모델을 자체 workflow에 맞게 평가하거나 공개 학습 레시피를 재현할 때.

## When Not To Use

- 공식 API가 필요한 정보를 안정적으로 제공하고 입력·출력 계약이 명확할 때.
- 결제나 제출처럼 결과를 되돌리기 어려운 작업을 자동으로 확정해야 할 때.
- 엄격한 지연 시간이나 완료율이 필요하지만 대상 사이트에서 측정값을 확보하지 못했을 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/loop-and-harness-engineering/README|Loop Engineering & Harness Engineering]] · 실행 기록과 검증 루프 설계.

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 기술 보고서](https://allenai.org/papers/molmoweb2)
