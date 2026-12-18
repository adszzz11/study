---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview — 기능과 운영 흐름

[[tech/devtools/deepseek-harness-plugins/README|학습 경로]]

## What

`@lukstei/dsh-plugins`는 DeepSeek Harness에 작업 계획, 세션 개입, 반복 실행 기능을 더하는 MIT 라이선스 플러그인 모음이다.

## Why

병렬 세션이 늘면 작업 목록을 보는 빈도와 세션에 응답하는 빈도가 달라진다. Kanban board에 계획할 작업을 두고, sidebar에서 실행 중이거나 사용자 답변이 필요한 세션을 확인할 수 있다. 자리를 비웠다가 돌아오면 Sidecar의 목표와 현재 요청, 문제를 읽고 어디서부터 다시 볼지 판단한다.

## 주요 기능

| 기능 | 가이드에 명시된 동작 | 운영에서 확인할 점 |
| --- | --- | --- |
| Kanban board · sidebar | Board에서 작업을 계획하고 sidebar에는 실행 중이거나 사용자 응답을 기다리는 세션을 표시한다. | 카드와 세션의 연결 방식은 실습에서 확인한다. |
| Session workspace · Git review | 왼쪽 정렬과 최대 너비가 적용된 공간에 한 세션을 띄우고, 파일·리뷰·관련 세션을 위나 옆에 배치한다. 제시된 커밋의 줄을 인용할 수 있다. | 인용한 코드와 기대 동작을 함께 보내면 수정본을 같은 기준으로 검토할 수 있다. |
| Tab icon · notifications | 고정 탭에 상태를 표시하고 에이전트가 멈추거나 질문하면 알린다. | 탭을 오가는 동안 어떤 세션에 먼저 개입할지 판단한다. |
| Sidecar card · Session handoff | Sidecar는 목표, 현재 요청, 문제를 표시한다. Handoff는 brief를 새 세션으로 넘긴다. | 인계 후 기존 결정, 미해결 문제, 다음 점검을 복원할 수 있는지 본다. |
| YAML workflows · scheduled scripts | YAML의 다단계 절차를 다시 실행하고 scheduled script로 백그라운드에서 polling한다. | 단계 순서와 결과를 각각 비교한다. 가이드에서 설명하는 토큰 절감은 scheduled script의 polling에 해당한다. |
| Scratch folders · logger | 메모와 로그를 남기는 보조 기능을 제공한다. | 저장 위치와 보존 기간은 운영 환경에서 확인한다. |

가이드에서 workflow를 `deterministic`이라고 소개한다. 확인된 동작은 정의된 다단계 절차의 재실행이다. 실행 결과의 동일성은 입력, 모델 호출, 외부 상태를 함께 기록해 평가한다. 실패 후 재개와 동시 파일 수정 시 충돌 처리 방식도 검증 대상으로 남는다.

## Sources

- `@lukstei/dsh-plugins` User Guide · <https://lukstei.com/dsh-plugins/>
