---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# SC2SE의 교정 경험 기반 수학 추론

> **한 줄 정의**: SC2SE(Self-Correction to Self-Evolution)는 모델 파라미터를 고정하고 정답을 학습 피드백으로 사용하지 않으면서, 풀이를 검증하고 수정한 경험을 재사용 가능한 skill로 축적해 후속 수학 추론에 적용하는 agentic test-time learning 프레임워크다.

## Overview

- **Problem solving**은 현재 skill을 활용해 초기 풀이를 만들고, **stepwise correction**은 풀이를 단계별로 검증하고 수정한다.
- **Skill evolution**은 교정에서 재사용할 지침을 추출한다. **Role calibration**은 aggregation 전후에 지침이 solver가 실행할 수 있는 형태인지 점검한다.
- 저자들은 4개 LLM과 5개 공개 수학 데이터셋의 same-pool 평가에서 skill을 활용한 초기 답변의 평균 정확도(ACC)가 비교한 recursive self-improvement(RSI) baseline보다 높았다고 보고한다. 추가 교정을 거친 최종 답변의 평균 ACC는 비교 baseline 중 최고 평균 ACC보다 **14.3%p** 높았다. [arXiv 초록](https://arxiv.org/abs/2612.03069)

## Learning Path

- [ ] [[tech/ai/agentic-test-time-learning/01-overview|Overview]] — 네 역할과 교정 경험의 재사용 구조를 이해한다.
- [ ] [[tech/ai/agentic-test-time-learning/02-ecosystem|Ecosystem]] — 문제별 self-correction과 RSI의 비교 범위를 확인한다.
- [ ] [[tech/ai/agentic-test-time-learning/03-references|References]] — 초기·최종 ACC와 14.3%p의 비교 대상을 확인한다.
- [ ] [[tech/ai/agentic-test-time-learning/04-learning/01-getting-started|시작하기]] — 오류 기록을 조건과 행동이 명확한 skill로 바꾼다.
- [ ] [[tech/ai/agentic-test-time-learning/04-learning/02-deep-dive|Deep Dive]] — skill과 추가 교정의 효과를 측정하고 aggregation을 실험한다.
- [ ] [[tech/ai/agentic-test-time-learning/05-projects|Projects]] — 문제 스트림 평가기와 skill 회귀 평가 도구를 설계한다.
- [ ] [[tech/ai/agentic-test-time-learning/cheatsheet|Cheatsheet]] — skill 작성과 실험 기록 양식을 참고한다.

## When To Use

- 여러 문제에 반복되는 오류 패턴이 있고, 이전 교정에서 얻은 점검 절차를 후속 초기 풀이에 적용하고 싶을 때.
- 모델을 고정한 상태에서 교정 경험이 수학 추론에 주는 효과를 평가하고 싶을 때.
- 정답 접근을 채점 단계로 제한하면서 풀이 검증 기록으로 skill을 갱신할 수 있을 때.

## When Not To Use

- 단발성 문제만 처리해 교정 경험을 재사용할 기회가 없을 때.
- 호출 예산이나 응답 시간 제약으로 단계별 검증과 skill 갱신을 실행할 수 없을 때.
- 검증 오류가 누적돼도 잘못된 skill의 적용 조건이나 영향을 추적하기 어려울 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/autoresearch-harness-design/README|Autoresearch Harness의 Context·Skill 관리]] — 과거 실험에서 얻은 교훈을 후속 실행에 재사용하는 사례.

## Sources

- [SC2SE 논문 초록](https://arxiv.org/abs/2612.03069)
