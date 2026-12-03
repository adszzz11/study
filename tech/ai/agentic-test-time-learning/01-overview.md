---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# SC2SE의 역할과 학습 루프

[[tech/ai/agentic-test-time-learning/README|학습 경로로 돌아가기]]

## What

Self-correction(SC)은 한 문제에서 이미 생성된 풀이를 검증하고 수정한다. SC2SE는 이 과정에서 얻은 교훈을 skill로 남겨 다음 문제의 **초기 풀이**에도 적용한다. 모델 파라미터는 고정되며, 다음 풀이에 전달되는 skill이 test-time learning의 상태다.

## Why

근호 방정식의 양변을 제곱한 뒤 가짜 해를 발견했다고 가정하자. 교정자는 현재 풀이에서 해당 후보를 제거할 수 있다. 이 경험을 “양변을 제곱했다면 후보 해를 원래 식에 대입한다”는 skill로 저장하면, solver는 후속 문제에서 답을 확정하기 전에 같은 점검을 실행할 수 있다. 이 사례는 학습용 가상 예시다.

## 핵심 특징

| 역할 | 입력과 결과 |
|---|---|
| Problem solving | 문제와 현재 skill을 받아 초기 풀이를 생성한다. |
| Stepwise correction | 풀이의 단계별 타당성을 검증하고 오류를 수정한다. |
| Skill evolution | 검증과 수정 경험에서 후속 풀이에 쓰일 지침을 추출하고 축적한다. |
| Role calibration | Aggregation 전후에 skill이 solver 역할에 적합한지 점검한다. |

```text
교정 → skill 축적 → skill을 활용한 초기 풀이 → 재검증·교정 ↻
```

- **Aggregation 전**에는 solver가 “언제 무엇을 점검할지” 개별 지침에서 알아볼 수 있는지 살펴볼 수 있다.
- **Aggregation 후**에는 여러 지침을 합치는 과정에서 조건이나 예외가 사라져 적용 범위가 넓어졌는지 살펴볼 수 있다.
- 그럴듯한 교정도 잘못된 진단에 기반할 수 있다. 정답을 학습 피드백으로 사용하지 않으므로 교정의 신뢰도와 skill의 적용 범위를 함께 확인해야 한다. 구체적인 calibration 기준과 aggregation 절차는 초록에 제시되지 않는다. [arXiv 초록](https://arxiv.org/abs/2612.03069)

## Sources

- [SC2SE 논문 초록](https://arxiv.org/abs/2612.03069)
