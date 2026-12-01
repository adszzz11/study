---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

## worker 두 개와 통합 비용

1. 한 브랜치의 같은 기준 커밋에서 독립 기능 두 개를 각각 배정한다. 기능별 완료 조건을 고정하고 worker 완료 시각을 기록한다.
2. Orchestrator가 변경을 합친 뒤 두 기능을 함께 실행한다. 통합 소요 시간과 통합 후 재작업 시간을 기록한다.
3. 두 worker가 같은 파일을 건드리는 작업 쌍으로 반복한다. 각 작업의 범위와 공유 파일을 기록해 병렬 처리 범위를 판단한다.

## 실행 병목 기록

| 관찰 항목 | 기록할 값 | 평가할 대응 |
|---|---|---|
| 사람의 응답 대기 | 질문 발생·응답·재개 시각 | 모바일 알림으로 대기 시간이 줄었는지 확인 |
| 모델 사용량 한도 | 한도 도달 시각, 다시 사용할 수 있었던 시각 | 실행 일정이나 모델 변경 전후 비교 |
| 호스트 메모리 | worker 수, 사용량, 메모리 부족으로 종료된 횟수 | worker 수 조정이나 호스트 분산 전후 비교 |

## 메시지 전달 규칙

직접 호출, 일반 대화, 진행 중인 작업의 추가 지시를 섞어 보낸다. 각 메시지의 기대 동작을 먼저 적고 실제 동작과 대조한다.

```text
대기 중 직접 호출     → worker 깨우기
호출이 없는 일반 대화 → 새 turn 없이 대화 채널에 남기기
진행 중인 작업 지시   → 해당 turn에 전달하기
```

불필요한 실행과 필요한 요청 누락을 센다. 기본 라우팅 규칙으로 실행한 경우와 별도 판단 계층을 둔 경우에 같은 메시지를 보내 결과를 비교한다.

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
