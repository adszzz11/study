---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

## 작업을 맡길 때

```text
작업            바꿀 동작과 변경 범위
완료 조건       사용자가 확인할 수 있는 결과
검증 행동       준비 상태 → 수행 단계 → 기대 결과
막힌 결정       질문 / 답이 없을 때 중단되는 작업
결과            변경 위치 / 실행 증거 / 통과·실패·미실행
```

## 결과를 확인할 때

- [ ] 별도 세션이 완료 조건에 적힌 행동을 직접 실행했다.
- [ ] 통합한 결과에서 공유 코드와 기능 간 의존성을 확인했다.
- [ ] 체감 품질을 판단한 사람과 시험한 값, 저장한 값을 기록했다.
- [ ] 집계한 변경 건수와 반영한 PR 수에 각각 단위와 기간이 있다.

## 운영 중 막히면

| 증상 | 먼저 확인할 기록 |
|---|---|
| 완료 보고 뒤 미완료가 발견됨 | 실제 수행 단계, 관찰 결과, 미실행 항목 |
| 질문 때문에 대기함 | 질문 발생·응답·작업 재개 시각 |
| 모델 호출이 멈춤 | 사용량 한도 도달·초기화 시각 |
| worker가 반복 종료됨 | 호스트별 worker 수, 메모리 사용량, 종료 기록 |
| 메시지를 놓치거나 불필요하게 실행함 | 메시지 종류, 기대 동작, 실제 전달 결과 |
| 플레이에서 고른 값과 게임에 적용된 값이 다름 | QR의 값과 단위, 저장값, 재실행 후 적용값 |

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
