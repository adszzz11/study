---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — Retry의 호출 횟수 예측하기

## 1. 구현을 보기 전에 계약 쓰기

Python 3에서 외부 서비스 없이 진행하는 연습이다. 먼저 아래 계약만 읽고 직접 함수를 작성한다.

- 양의 정수 `max_attempts`는 첫 호출을 포함한 총 시도 한도다. 0 이하면 호출 전에 `ValueError`를 발생시킨다.
- `TimeoutError`만 재시도한다. 마지막 시도도 실패하면 그 예외를 그대로 올린다.
- 성공하면 즉시 값을 반환한다. 다른 예외는 즉시 전파한다.

| 입력 순서 | 한도 | 예상 호출 수 | 최종 결과 |
|---|---:|---:|---|
| 성공 | 3 | 1 | 성공 |
| Timeout → 성공 | 3 | 2 | 성공 |
| Timeout → Timeout → 성공 | 2 | 2 | 두 번째 TimeoutError |
| KeyError → 성공 | 3 | 1 | KeyError |
| 성공 | 0 | 0 | ValueError |

## 2. 예측과 실행 기록 대조하기

아래 예시의 함수 부분을 자기 구현으로 바꿔 실행한다. 테스트는 표의 순서대로 결과와 호출 수를 함께 검사한다.

```python
from unittest.mock import Mock

def retry(call, max_attempts):
    if max_attempts <= 0:
        raise ValueError("max_attempts must be positive")
    for attempt in range(1, max_attempts + 1):
        try:
            return call()
        except TimeoutError:
            if attempt == max_attempts:
                raise

last = TimeoutError("second")
cases = [
    (["ok"], 3, 1, "ok"),
    ([TimeoutError(), "ok"], 3, 2, "ok"),
    ([TimeoutError(), last, "ok"], 2, 2, last),
    ([KeyError, "ok"], 3, 1, KeyError),
    (["ok"], 0, 0, ValueError),
]
for events, limit, count, expected in cases:
    call = Mock(side_effect=events)
    try:
        result = retry(call, limit)
    except (KeyError, ValueError) as error:
        result = type(error)
    except TimeoutError as error:
        result = error
    assert (call.call_count, result) == (count, expected)
print("5 cases passed")
```

## 3. 실패를 일부러 만들기

마지막 조건을 `if attempt > max_attempts:`로 바꾼다. 세 번째 사례에서 호출 수는 여전히 2다. 그러나 마지막 예외를 삼키고 반복문 끝에 도달해 함수가 `None`을 반환한다. 조건을 복원한 뒤 다시 실행한다.

- [ ] 마지막 예외를 그대로 올리는 이유를 코드 없이 설명했다.
- [ ] Agent에게 반례를 요청하기 전에 한도가 1인 실패 사례를 직접 추가했다.
- [ ] [[tech/ai/ai-coding-deskilling/04-learning/02-deep-dive|다음 실습]]을 위해 Timeout이 발생한 시점에 서버가 이미 처리했을 가능성을 적었다.

## Sources

- John McBride, [The great de-skilling of tech workers](https://johncodes.com/archive/2026/12-29-im-angry/) (2026-12-29)
