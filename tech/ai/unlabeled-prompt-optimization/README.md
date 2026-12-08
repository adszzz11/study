---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# Execution Trajectory Clustering을 통한 Unlabeled Prompt Optimization

> **한 줄 정의**: Unlabeled Prompt Optimization(UPO)은 executor model의 유사한 execution trajectory를 패턴으로 묶고, reviewer의 패턴별 피드백으로 prompt나 agent skill을 개선하는 meta-prompting 방법이다.

## Overview

- **최적화 대상**은 executor가 따르는 prompt 또는 agent skill이다.
- **검토 흐름**은 unlabeled input 실행 → trajectory clustering → pattern-level feedback → instruction revision이다.
- **논문 평가**는 Claude Haiku 4.5와 GPT-5.6 Luna로 classification, generation, agentic tool use의 6개 benchmark를 다뤘다. 초록은 기존 최고 성능 baseline 대비 경쟁력 있는 성능과 검토 단위 수 기준 최대 195배 차이를 보고한다. [arXiv 초록](https://arxiv.org/abs/2612.06387)
- **실습 구성**은 읽기 전용 mock tool, 구조화된 execution log, 패턴별 피드백, 수정 전후를 비교할 고정 검증 입력이다.

## Learning Path

- [ ] [[tech/ai/unlabeled-prompt-optimization/README|개요와 적용 조건]]에서 검토 단위가 어떻게 바뀌는지 파악한다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/01-overview|Overview]]에서 trajectory와 cluster의 역할을 살펴본다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/02-ecosystem|Ecosystem]]에서 sample-level review와 자동 검사의 적용 조건을 비교한다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/03-references|References]]에서 논문이 보고한 결과와 확인 범위를 읽는다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/04-learning/01-getting-started|시작하기]]에서 mock 실행을 기록하고 첫 수정 규칙을 작성한다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/04-learning/02-deep-dive|Deep Dive]]에서 cluster 경계와 수정 전후 회귀를 점검한다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/05-projects|Projects]]에서 적용 과제와 성공 기준을 고른다.
- [ ] [[tech/ai/unlabeled-prompt-optimization/cheatsheet|Cheatsheet]]로 다음 검토에 쓸 기록 양식을 준비한다.

## When To Use

- 여러 입력에서 같은 실패 행동이 반복되고, reviewer가 공통 조건과 기대 행동을 설명할 수 있을 때
- 최종 응답만 보면 놓치기 쉬운 tool 선택, 호출 순서, 오류 복구를 개선할 때
- 개별 label 작성 비용이 높고, 실행 로그와 별도의 검증 입력을 확보할 수 있을 때

## When Not To Use

- 사례마다 기대 행동이 달라 묶음을 만들면 중요한 예외가 사라질 때
- 응답 결과만으로 검토가 충분하거나 schema 위반을 자동으로 판정할 수 있을 때
- 중간 행동을 기록할 수 없어 중요한 문제를 최종 출력과 구분해서 관측하기 어려울 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/claude-prompting-best-practices/README|Claude Prompting Best Practices]] — 패턴 피드백을 구체적인 instruction으로 옮길 때 함께 읽는다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
