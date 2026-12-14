---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 로컬 API 준비

1. `create`, `get`, `list`, `update`, `delete`를 제공하는 항목 관리 API를 만들고, 초기 항목 하나를 fixture에 넣는다.
2. Tool interface에서 write를 세션별 log에 추가한다. Read는 fixture 기반 응답을 가져온 뒤 호출 세션의 write 효과를 순서대로 합성한다.
3. `create`가 반환한 임시 ID를 subsequent call에서 그대로 받도록 구현한다. 조회와 목록이 같은 ID를 반환하고, 로그를 적용할 때 동일한 객체를 변경하는지 확인한다.

## 세션 가시성 확인

다음은 로컬 API를 위한 테스트 시나리오다.

```text
A: create(title="초안", status="open")    → tmp-1
A: get(tmp-1)                            → title="초안"
A: update(tmp-1, status="closed")
A: get(tmp-1)                            → status="closed"
A: list(status="open")                   → tmp-1 없음
A: list(status="closed")                 → tmp-1 포함
B: get(tmp-1)                            → 조회 불가
B: list(status="closed")                 → tmp-1 없음
A: delete(tmp-1)
A: get(tmp-1)                            → 조회 불가
A: list(status="closed")                 → tmp-1 없음
```

- 같은 객체에 두 번 update를 보냈을 때 두 번째 값이 보이는지 확인한다.
- 별도 시나리오에서 생성 직후 삭제하고, 이후 단건 및 목록 조회에서 함께 빠지는지 확인한다.
- A와 B가 같은 초기 항목을 다르게 수정해도 각 세션은 자기 변경만 관찰하고 fixture에는 초기 값이 남는지 확인한다.

다음 단계는 [[tech/ai/toolvisor-speculative-execution/04-learning/02-deep-dive|Deep Dive]]에서 합성 응답을 실제 write 경로와 비교하는 것이다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
