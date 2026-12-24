---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# MicroAgent — Agentic Learning 기반 Diffusion MRI 미세구조 정량화

> **한 줄 정의**: MicroAgent는 Diffusion MRI(dMRI)의 데이터 특성과 목표 확산 모델에 맞춰 Self-supervised Learning 알고리즘을 자동 설계하고, 탐색 경험을 재사용 가능한 Skill로 축적하는 Physics-informed Agentic Framework다.

## Overview

촬영 시간을 줄이기 위해 확산 신호를 드물게 측정하면 미세구조를 추정할 관측값도 줄어든다. 이때 한 획득 조건에서 잘 작동한 입력 표현과 신경망이 다른 해상도에서도 효과적일까?

MicroAgent는 후보마다 입력 표현, 네트워크 구조, 학습 전략을 조합한다. Agent는 평가 결과를 바탕으로 다음 조합을 제안하고, 과거 탐색에서 얻은 Skill을 새 데이터에 활용한다.

**핵심 결과**는 Multi-resolution Phantom에서 나왔다. 학습된 Skill을 사용한 Agent의 DTI 지표 오차가 Skill-free Agent보다 70% 넘게 낮았다. 이 비교의 대조군과 데이터 범위를 기억하고 다른 실험을 읽자.

## Learning Path

- [ ] [[tech/ai/microagent-diffusion-mri/README|학습 지도]]에서 연구 질문과 비교 대상을 확인한다.
- [ ] [[tech/ai/microagent-diffusion-mri/01-overview|Overview]]에서 DTI와 NODDI의 추정 대상을 구분한다.
- [ ] [[tech/ai/microagent-diffusion-mri/02-ecosystem|Ecosystem]]에서 각 비교군이 검증하는 가설을 찾는다.
- [ ] [[tech/ai/microagent-diffusion-mri/03-references|References]]에서 실험별 근거와 미확인 항목을 정리한다.
- [ ] [[tech/ai/microagent-diffusion-mri/04-learning/01-getting-started|시작하기]]에서 상대 오차 감소율을 계산한다.
- [ ] [[tech/ai/microagent-diffusion-mri/04-learning/02-deep-dive|Deep Dive]]에서 Reward가 다음 후보로 이어지는 과정을 추적한다.
- [ ] [[tech/ai/microagent-diffusion-mri/05-projects|Projects]]에서 Skill 전이 실험을 설계한다.
- [ ] [[tech/ai/microagent-diffusion-mri/cheatsheet|Cheatsheet]]로 결과를 해석할 때 빠뜨린 조건을 점검한다.

## When To Use

- 획득 조건이 바뀔 때마다 희소 dMRI용 정량화 알고리즘을 다시 설계해야 할 때
- 과거 탐색 경험이 새 데이터의 추정 오차나 후보 탐색 횟수에 미치는 영향을 연구할 때

## When Not To Use

- 환자별 진단이나 수술 계획을 위한 임상 검증 근거가 필요할 때
- 즉시 실행할 공식 명령어, 학습 가중치 또는 확정된 Loss 설정이 필요할 때. 제공 자료로는 이 항목들을 확인할 수 없다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agentic-design-patterns/README|Agentic Design Patterns]] · 후보 생성과 평가를 반복하는 설계 패턴

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
