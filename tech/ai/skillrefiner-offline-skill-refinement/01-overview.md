---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner Overview

## What

Agent skill은 작업을 수행하는 데 필요한 절차적 지식이다. SkillRefiner는 배포된 skill을 기준으로 과거 실행에서 반복된 행동과 결과를 비교하고, 단계별 지침을 수정한다.

## Why

배포 전에는 어떤 입력과 환경에서 절차가 자주 어긋나는지 파악하기 어렵다. 운영 결과가 뒤늦게 들어오거나 당시 환경을 재현하기 어려우면, 후보 skill마다 rollout을 생성해 비교하는 데 제약이 생긴다. 기존 trace와 outcome을 연결하면 후보 수정안을 도출할 수 있다.

## 핵심 특징

| 단계 | 하는 일 | 검토 질문 |
|---|---|---|
| 입력 연결 | 배포된 skill, trace, observed outcome을 실행 단위로 연결 | 어떤 버전의 skill이 실행됐는가? |
| Trajectory summarization | 주요 행동, 순서, 분기 조건, 결과를 요약 | 검증이 쓰기 전과 후 중 언제 일어났는가? |
| Behavior and failure clustering | 반복 행동과 failure mode를 묶음 | 같은 오류가 서로 다른 단계에서 시작됐는가? |
| Targeted edits | 성공 절차를 강화하고 실패에서 도출한 수정안을 supporting evidence와 대조 | 어느 조건에서 어떤 행동을 추가하거나 바꿔야 하는가? |

성공한 실행에 특정 행동이 반복돼도 입력이나 환경 조건이 결과에 영향을 줬을 수 있다. 같은 행동이 성공·실패 양쪽에 있다면 수행 시점, 대상, 후속 조치를 확인한다. Cluster에서 발견한 패턴은 지침 수정의 근거로 쓰고, 수정 효과는 별도 평가에서 측정한다.

- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
