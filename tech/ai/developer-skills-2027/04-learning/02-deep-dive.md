---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 — 구현과 다른 경로로 정답 확인하기

[[tech/ai/developer-skills-2027/README|로드맵으로 돌아가기]] · [[tech/ai/developer-skills-2027/04-learning/01-getting-started|선행 코드와 계약]]

## 1. 독립적인 Test Oracle 만들기

구현의 역산 공식을 그대로 복사해 기대값을 만들면 같은 실수를 공유할 수 있다. 대신 수수료 정책을 정방향으로 적용한다. 작은 목표는 0원부터 순서대로 시도해 처음 통과한 가격과 비교한다.

```python
def net(p):
    fee, remainder = divmod(3 * p, 100)
    return p - fee - int(remainder != 0)

def oracle(t):
    return next(p for p in range(2 * t + 1) if net(p) >= t)

for t in range(201):
    assert quote(t) == oracle(t)
```

`2t`원은 항상 충분하다. 순수령액이 `floor(1.94t)`라서 정수 `t` 이상이다. 순차 탐색은 느리므로 작은 범위에만 쓴다.

## 2. 반례로 검사 자체를 시험하기

```python
def valid(t, p):
    return (type(p) is int and p >= 0 and net(p) >= t
            and (p == 0 or net(p - 1) < t))

def overcharge(t):
    return quote(t) + 1

assert net(overcharge(97)) >= 97
assert not valid(97, overcharge(97))
assert not valid(98, 101)
```

첫 번째 검사는 1원을 더 받는 결함을 놓친다. 두 번째는 100원으로도 충분하다는 사실을 잡는다. 세 번째는 목표에 미달하는 사례다. 구현을 수정할 때는 실패한 입력과 이유를 회귀 테스트에 남긴다.

## 3. 경계와 무작위 입력으로 확장하기

```python
from random import Random

rng = Random(2027)
cases = [0, 1, 96, 97, 98, 999_999, 1_000_000]
cases.extend(rng.randint(0, 1_000_000) for _ in range(10_000))
for t in cases:
    p = quote(t)
    assert valid(t, p), (t, p)

for bad in [-1, 1_000_001, True, 1.0, "97", None]:
    try:
        quote(bad)
    except ValueError:
        continue
    raise AssertionError(bad)
```

고정 seed는 실패를 재현하기 위한 장치다. 이 예제는 무작위 속성 검사다. Coverage-guided Fuzzing으로 확장한다면 경계값을 초기 입력으로 두고 새 실행 경로를 여는 변형을 보존한다. 실패 입력을 줄인 뒤에도 같은 속성이 깨지는지 확인한다.

## 4. 증명 범위와 출시 판단

`p = ceil(100t / 97)`이면 `97(p - 1) < 100t <= 97p`다. 오른쪽 부등식은 충족성을, 왼쪽은 양수 가격의 최소성을 보인다. 0원은 허용 가격의 하한이다. 이는 수학적 모델에 대한 손 증명이며 프로그램을 검증기로 기계 검증한 결과는 아니다.

다른 언어로 옮기면 정수 오버플로와 나눗셈 의미를 다시 확인한다. 실제 계약에 최소 수수료나 구간 할인이 있으면 단조성부터 재검토한다. 순수령액이 감소할 수 있다면 직전 가격 하나만 비교해서는 최소성을 보장할 수 없다.

## Sources

- [Ask HN: What skills do you want to develop or improve in 2027?](https://news.ycombinator.com/item?id=51067587)
