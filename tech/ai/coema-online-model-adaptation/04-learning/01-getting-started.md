---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 마지막 업데이트가 도움이 됐을까?

[[tech/ai/coema-online-model-adaptation/README|학습 경로로 돌아가기]]

## 가상 실험

A, B, C를 순서대로 적용한 뒤 예측한 100건의 정답이 뒤늦게 도착했다. 세 업데이트를 모두 적용한 모델이 85건을 맞혔다. 같은 100건을 대상으로 각 업데이트를 하나씩 생략한 경로의 정답 수도 준비했다고 가정한다.

점수가 클수록 좋은 지표라면 다음 차이로 기여도를 설명할 수 있다. 이 식은 학습용 예시다.

$$
\Delta_i = S(\tau) - S(\tau^{-i})
$$

$\tau$는 실제 업데이트 이력, $\tau^{-i}$는 업데이트 $i$를 생략한 이력이다. 여기서 $S$는 정확도(%)다.

## Python 3으로 계산하기

아래 코드는 미리 정한 가상 Replay 결과를 비교한다. 모델 학습이나 Replay 자체는 수행하지 않는다.

```python
total = 100
actual = 85
without = {"A": 80, "B": 85, "C": 88}

for update, correct in without.items():
    delta = 100 * (actual - correct) / total
    print(f"{update}: {delta:+.1f}%p")
```

| 생략한 업데이트 | 생략 경로 정확도 | 추정 기여도 | 다음 질문 |
|---|---:|---:|---|
| A | 80% | +5.0%p | 다른 시간대에도 이득이 유지되는가? |
| B | 85% | +0.0%p | 서로 다른 집단의 득실이 상쇄됐는가? |
| C | 88% | −3.0%p | 어떤 조건에서 C가 손해를 냈는가? |

가장 최근에 적용한 C를 빼면 오히려 세 건을 더 맞힌다. 이 표본에서는 C를 다시 검토할 이유가 있다. 다른 기간에도 같은 결과가 나올지는 아직 모른다.

## 직접 바꿔 보기

- `without["C"]`를 82로 바꾸면 기여도는 +3.0%p가 된다. 실제 점수는 그대로인데 결론이 달라지는 이유를 설명해 본다.
- 평가 표본에 B 직후, C 이전의 예측이 섞였다면 C의 평가 대상에서 제외하고 두 경로의 분모와 정답 수를 다시 맞춘다.

다음으로 [[tech/ai/coema-online-model-adaptation/04-learning/02-deep-dive|Replay 검증과 환경 생성]]에서 비교가 성립하는 조건을 확인한다.

## Sources

- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872)
