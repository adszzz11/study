---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — Agent가 만든 변경을 검토할 때

## 위임 전

- [ ] 사용자가 원하는 결과와 절대로 깨지면 안 되는 조건을 한 문장씩 적었다.
- [ ] 정상 입력, 경계값, 실패 입력의 예상 결과를 먼저 썼다.
- [ ] 이번에 직접 연습할 단계와 Agent에게 맡길 단계를 정했다.

## PR 검토 중

| 보이는 신호 | 바로 할 일 |
|---|---|
| 테스트가 전부 통과한다. | 수정 전에도 통과하는지 확인하고 결함을 잡는 반례를 추가한다. |
| 구조는 설명할 수 있지만 세부 동작이 낯설다. | 요청 하나를 골라 입력부터 저장까지 직접 추적한다. |
| Timeout 후 성공했다. | [[tech/ai/ai-coding-deskilling/04-learning/02-deep-dive|요청 키별 저장 건수]]를 대조한다. |
| 작성자만 복구할 수 있다. | 다른 사람이 Runbook으로 모의 복구를 수행한다. |

## 병합 전 기록

```text
변경이 필요한 이유:
수정 전 재현 입력과 관찰 결과:
선택한 설계와 포기한 대안:
수정 후 결과와 기존 호출자 영향:
실패 시 중지 조건과 복구 방법:
후속 확인 담당자:
```

## 학습이 남았는지 확인하기

Agent 없이 핵심 분기를 다시 작성하고 실패 원인을 설명해 본다. 막힌 부분을 [[tech/ai/ai-coding-deskilling/05-projects|다음 연습 과제]]로 남긴다.

[[tech/ai/ai-coding-deskilling/README|학습 경로로 돌아가기]]

## Sources

- John McBride, [The great de-skilling of tech workers](https://johncodes.com/archive/2026/12-29-im-angry/) (2026-12-29)
