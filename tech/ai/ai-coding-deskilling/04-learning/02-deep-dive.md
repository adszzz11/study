---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive — Timeout 뒤에 남은 주문

## 재현할 문제

[[tech/ai/ai-coding-deskilling/04-learning/01-getting-started|앞 실습]]의 함수는 호출 상한을 지킨다. 그런데 서버가 주문을 저장한 직후 응답이 사라지면 어떻게 될까? 클라이언트가 받은 Timeout만으로는 저장 여부를 알 수 없다.

```text
시도 1   client → 주문 A → server 저장 완료 → 응답 유실
시도 2   client → 주문 A → server 다시 저장 → 성공 응답
관찰     client 성공 1건 / server 저장 2건
```

## 가설을 구분하는 실험

앞의 Python 코드 아래에 붙인다. 같은 키로 요청을 두 번 보내되 서버가 키를 기억하는 경우와 무시하는 경우를 비교한다.

```python
def simulate(deduplicate):
    orders = []
    attempts = []
    def submit():
        key = "order-A"
        attempts.append(key)
        if not deduplicate or key not in orders:
            orders.append(key)
        if len(attempts) == 1:
            raise TimeoutError("response lost after save")
        return "ok"
    result = retry(submit, 2)
    return result, len(attempts), len(orders)

assert simulate(False) == ("ok", 2, 2)
assert simulate(True) == ("ok", 2, 1)
```

두 실행에서 응답과 호출 수는 같다. 저장 건수를 확인해야 중복을 발견할 수 있다. 핵심은 **한 논리 작업에 같은 Idempotency Key를 재사용하고 서버가 중복 효과를 막는 것**이다. 매번 새 키를 만들면 같은 주문임을 식별할 수 없다.

## 구현 검토와 복구 연습

1. **재현** — 첫 Timeout을 저장 앞으로 옮긴다. 중복 방지가 없어도 저장은 한 번만 일어난다. 장애 시점이 중요한 이유를 설명한다.
2. **설계** — 예제의 리스트는 단일 프로세스에서 순차 실행만 가정한다. 실제 시스템에서는 동시 요청에 대비해 키의 유일성, 주문 저장과 처리 결과 기록의 원자성, 같은 키에 다른 요청이 온 경우의 처리를 검토한다.
3. **복구** — 모의 장애에서 자동 재시도를 일시 중지한다. 요청 키별로 로그와 저장 내역을 대조하고 처리 여부가 불명확한 건은 별도로 분리한다. 중복 방지 테스트를 통과한 뒤 제한적으로 재개하고 중복 건수를 확인한다.

## 이해도 확인

동료에게 성공 로그만 보여주고 어떤 증거를 더 찾을지 묻는다. 동료가 요청 키와 저장 건수를 대조해 두 경우를 구분할 수 있다면 그 방법을 Runbook에 남긴다. [[tech/ai/ai-coding-deskilling/05-projects|인수인계 프로젝트]]에서 다른 사람이 그 절차를 따라 할 수 있는지 확인한다.

## Sources

- John McBride, [The great de-skilling of tech workers](https://johncodes.com/archive/2026/12-29-im-angry/) (2026-12-29)
