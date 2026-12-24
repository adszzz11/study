---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 70% 초과 감소의 분모 찾기

## 1. 비교 문장 만들기

[[tech/ai/microagent-diffusion-mri/03-references|실험 표]]에서 Multi-resolution Phantom 행을 골라 아래 네 칸을 채운다.

| 데이터 | 기준군 | 실험군 | 비교량 |
|---|---|---|---|
| 여러 공간 해상도의 Phantom | Skill-free Agent | 학습된 Skill을 쓰는 Agent | 같은 정의의 DTI 지표 오차 |

Phantom은 통제된 조건에서 영상 기법을 평가하는 시험 대상이다. 이 실험에서 해상도가 달라질 때 이전 탐색 경험이 도움이 되는지 살펴본다.

## 2. 상대 감소율 계산하기

기준 오차가 양수일 때 일반적인 상대 감소율은 다음과 같다.

$$
d = (E_{free}-E_{skill})/E_{free}
$$

따라서 $d>0.70$이면 $E_{skill}<0.30E_{free}$다. 아래 값은 계산 연습용 가상 수치다. Python 3 표준 라이브러리만 사용한다.

```python
from fractions import Fraction

def reduction(free, skill):
    if free <= 0 or skill < 0:
        raise ValueError("기준 오차는 양수, 비교 오차는 0 이상이어야 합니다.")
    return (free - skill) / Fraction(free)

for error in (29, 30, 31):
    rate = reduction(100, error)
    print(error, f"{float(rate):.0%}", rate > Fraction(7, 10))
```

| Skill 사용 오차 | 감소율 | 70% 초과 여부 |
|---:|---:|---|
| 29 | 71% | 충족 |
| 30 | 70% | 경계값으로 미충족 |
| 31 | 69% | 미충족 |

## 3. 해석 점검하기

- 기준 오차가 0이면 분모가 0이므로 상대 감소율을 정의할 수 없다.
- 오차가 70% 넘게 줄었다는 정보만으로는 절대 오차나 임상적으로 허용 가능한 수준을 판단할 수 없다.
- 종양 데이터의 5배는 획득 가속 배율이다. 그 실험의 복원 결과는 정성적으로 보고됐다.

다음으로 [[tech/ai/microagent-diffusion-mri/04-learning/02-deep-dive|탐색 이력과 Skill]]이 서로 다른 시점에 어떻게 쓰이는지 살펴본다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
