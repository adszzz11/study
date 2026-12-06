---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 1. 예측 목표와 검사 쌍 명세

폐 기능 지표 하나와 단위, 목표값 표현 자릿수를 고른다. 같은 환자의 검사만 연결하고 허용 검사 간격, 적격 반복 검사 중 선택 순서, 동률 처리 기준을 기록한다. 제외된 검사 쌍의 건수와 사유를 남긴다.

## 2. 숫자 표현 왕복 검증

아래는 합성 숫자로 고정 소수점 둘째 자리와 반올림 규칙을 점검하는 예다. 파싱 성공 후 산출값의 범위는 목표 명세에 따라 별도로 확인한다.

```python
import re
from decimal import Decimal, ROUND_HALF_UP

target = Decimal("2.405")
encoded = format(target.quantize(Decimal("0.01"), rounding=ROUND_HALF_UP), ".2f")
assert encoded == "2.41"
assert re.fullmatch(r"[0-9]+\.[0-9]{2}", encoded)
assert Decimal(encoded) - target == Decimal("0.005")
```

- Tokenizer가 소수점과 자릿수를 어떻게 분리하는지 확인한다. 출력 예로 `2.40`, `2.4`, `2,40`, 빈 문자열, 허용 범위 밖 숫자를 점검한다. 위 예시는 양수와 0을 대상으로 한다.
- 구간 방식은 경계 포함 규칙을 정한다. 정답을 구간 ID로 바꾸고 대표값으로 복원한 뒤 원래 정답과 비교해 표현 자체의 오차를 측정한다.

## 3. 분할과 baseline

환자 ID로 train·validation·test를 분할하고 슬라이스, 반복 CT, 여러 검사쌍이 같은 분할에 속하는지 확인한다. 학습 집합 중앙값 baseline을 만든 뒤 CT encoder에 regression head를 붙인다. 테스트 평가 전에 validation에서 모델과 출력 규칙을 확정한다.

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

[[tech/ai/ct-lung-function-regression/README|학습 경로로 돌아가기]]
