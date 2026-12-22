---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화

[[tech/devtools/orwell-writing-principles/README|조지 오웰의 글쓰기 원칙]]

## 실행 조건 대조

“실패한 요청 중 재시도 가능한 요청만 다시 보낸다”를 “실패하면 다시 보낸다”로 줄이면 재시도 허용 조건이 빠진다. 다음 사례에 두 문장을 각각 적용하고 판단이 달라지는 곳을 찾는다.

| 상황 | 원래 절차 | 줄인 절차 |
| --- | --- | --- |
| 실패했고 API 계약상 재시도를 허용한다. | 다시 보낸다. | 다시 보낸다. |
| 실패했고 API 계약상 재시도를 금지한다. | 중단한다. | 다시 보낸다. |
| 실패했고 재시도 허용 여부를 모른다. | 계약을 확인한다. | 다시 보낸다. |

둘째와 셋째 사례에서 같은 판단에 도달하도록 제한을 복원한다. 가설을 표현하는 말과 수치의 단위·집계 구간도 같은 방법으로 비교한다.

## 용어와 API 계약

`timeout`은 응답을 기다리는 한도가 지났다는 뜻이다. 서버가 작업을 처리했는지는 별도로 확인해야 한다. `retry`는 요청을 다시 보내는 행동이다. 결제 API가 `idempotency key`를 지원한다면 같은 키와 같은 요청으로 재호출할 때 중복 생성이 방지되는 조건을 문서화한다. 키의 유효 기간, 요청 본문 일치 조건, 재시도를 허용하는 오류는 해당 API 계약에서 확인한다.

## Markdown 변경 검토

추적 중인 문서를 수정한 뒤 작업 트리와 마지막 커밋을 비교한다.

```sh
git diff HEAD -- path/to/runbook.md
```

변경마다 주체, 조건, 예외, 수치, 확실성을 확인한다. Linter는 반복 표현과 용어 불일치를 찾는 데 쓰고, 실행 판단 검증은 정상 사례와 중단 사례를 읽는 사람에게 맡긴다.

## Sources

- George Orwell, *Politics and the English Language*. [The Orwell Foundation](https://www.orwellfoundation.com/the-orwell-foundation/orwell/essays-and-other-works/politics-and-the-english-language/)
- Stripe, idempotent requests의 API 계약 사례. <https://docs.stripe.com/api/idempotent_requests>
- Git, diff 명령 레퍼런스. <https://git-scm.com/docs/git-diff>
