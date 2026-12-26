---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 같은 오해가 구현과 검증에 남는 이유

## What

Cross-Provider AI Audit은 구현과 검토를 서로 다른 Provider에 맡기고, 원본 요구사항을 두 역할의 공통 기준으로 삼는다. 검토 결과는 근거가 필요한 가설로 기록한다.

## Why

가령 “승인된 리비전만 배포”를 “한 번이라도 승인을 받은 프로젝트는 배포 가능”으로 해석했다고 하자.

```text
원본 A   승인 대상과 배포 대상의 리비전이 같아야 한다
해석 B   승인 이력이 있으면 된다
구현 B   has_approval만 확인한다
테스트 B 승인 이력이 있는 정상 사례만 통과한다
자체 검토 테스트 성공을 근거로 완료를 선언한다
```

이때 가장 유용한 반례는 **r1을 승인한 뒤 r2를 배포하는 요청**이다. 정상 입력을 더 많이 실행해도 이 경계를 확인하기 어렵다.

| 위험 | 감사할 때 던질 질문 |
|---|---|
| Correlated Errors | 검토자도 같은 잘못된 해석을 반복했는가? |
| Confirmation Bias | 구현을 뒷받침하는 사례만 골랐는가? |
| Context Contamination | 이전 대화의 결론이 새 검토의 전제가 됐는가? |
| Specification Drift | 최신 설명과 최초 승인 조건이 일치하는가? |
| Silent Regression | 이전에 거부하던 요청이 조용히 허용되는가? |
| Test Coupling | 기대값을 구현 함수 자체에서 계산하는가? |
| False Completion | 실행 기록 없이 검증을 끝냈다고 했는가? |
| Instruction Drift | 필수 절차가 선택 사항으로 바뀌었는가? |

## 검토 구조와 역할

```text
승인된 요구사항 ─┬─ Provider A → 구현과 diff ─────┐
                 └─ Provider B → 독립 기대값 ────┴→ 대조 → 재현 → 사람의 결정
```

1. **Source of Truth**로 원본 요구사항, 정책 버전, 테스트 명세를 고정한다.
2. **Independent Reviewer**는 구현자의 요약을 읽기 전에 허용·거부 사례를 적는다. 이후 **Implementation Agent**의 변경분과 대조한다.
3. **Deterministic Validator**로 테스트, 정적 분석, Schema Validation을 실행한다. 형식 검사에 통과한 지침도 의미가 달라질 수 있다.
4. **Human Approver**가 수정, 보류, 승인 중 하나를 결정한다. **Audit Log**에는 리비전, 판정 근거, 미검증 범위와 재실행 결과를 남긴다.

## Skills를 먼저 보는 이유

공용 Skill에서 실패 시 중단 조건이 사라지면 이후 여러 Agent가 같은 절차를 생략할 수 있다. 변경 시점부터 해당 버전을 사용한 프로젝트와 실행 기록을 찾는다. 파일을 공유했다는 사실과 위험한 경로가 실제 실행됐다는 증거를 구분한다.

Provider를 바꿔도 잘못된 요구사항이나 유사한 학습 패턴은 공유될 수 있다. 명세 자체가 모호하면 정책 소유자에게 판정을 맡긴다.

[[tech/ai/cross-provider-ai-audit/README|학습 경로로 돌아가기]]

## Sources

- https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/
- https://agentskills.io/specification
