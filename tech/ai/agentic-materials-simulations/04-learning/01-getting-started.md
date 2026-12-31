---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 오차와 비용으로 실행 선택하기

## 1. 비교 조건 고정하기

같은 결정의 한 q점에서 한 진동 모드를 계산했다고 하자. 기준 진동수는 **5.00 THz**, 허용 절대오차는 **0.05 THz 이하**로 정한다. 비용은 같은 종류의 CPU에서 재시도를 포함한 core-hour로 기록한다. 아래 값과 기준은 모두 가상이며 논문의 평가 규칙과 무관하다.

| 실행 | 예측값(THz) | 비용(core-hour) |
|---|---:|---:|
| A | 5.02 | 12 |
| B | 4.98 | 4 |
| C | 5.12 | 1 |

## 2. Python 3으로 채점하기

아래 코드는 표의 값을 읽어 절대오차를 구하고, 기준을 통과한 실행 중 비용이 가장 낮은 것을 고른다. 경계값 비교에는 표준 라이브러리의 Decimal을 사용한다.

```python
from decimal import Decimal

reference = Decimal("5.00")
tolerance = Decimal("0.05")
runs = [("A", "5.02", 12), ("B", "4.98", 4), ("C", "5.12", 1)]
passed = []
for name, value, cost in runs:
    error = abs(Decimal(value) - reference)
    print(name, error, error <= tolerance)
    if error <= tolerance:
        passed.append((cost, name))
print("선택", min(passed)[1] if passed else "통과 없음")
```

## 3. 결과 해석하기

A와 B의 오차는 모두 0.02 THz다. **B는 A의 1/3 비용**으로 같은 오차를 달성한다. C는 1 core-hour만 쓰지만 오차가 0.12 THz라서 탈락한다.

- [ ] 허용 오차를 0.01 THz로 바꾸고 통과한 실행이 없는지 확인한다.
- [ ] 0.12 THz로 바꿔 경계에 있는 C가 선택되는 이유를 설명한다.
- [ ] 한 모드만으로 전체 분산 관계를 평가할 수 없는 이유를 [[tech/ai/agentic-materials-simulations/04-learning/02-deep-dive|Deep Dive]]에서 확인한다.

[[tech/ai/agentic-materials-simulations/README|학습 경로로 돌아가기]]

## Sources

- [Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202) — 초록 및 서지정보
