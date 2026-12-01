---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

## 기능 하나의 완료 판정

1. 작은 기능을 골라 시작 상태, 직접 실행할 단계, 기대 결과를 적는다.
2. 구현 세션에 명세를 전달한다. 실행 방법과 변경 위치를 함께 제출하도록 한다.
3. 별도 검증 세션에 같은 완료 조건과 실행 방법을 전달한다. 관찰 결과를 각 단계에 기록한다.
4. 실패가 있으면 재현 단계와 관찰 결과를 구현 세션에 되돌려 보낸다. 수정 후 이전 실패 단계와 연결된 동작을 다시 실행한다.

```text
기능   대포 발사
준비   대포가 배 위에 있는 테스트 맵에서 시작한다.
절차   탑승 → 조준 → 발사 → 착지까지 직접 실행한다.
기대   조준한 방향으로 발사되고 착지 뒤 이동 입력이 다시 작동한다.
기록   실행 환경 / 수행한 단계 / 관찰한 결과 / 통과·실패·미실행
```

통과 판정을 내리기 전에 각 완료 조건의 관찰 기록을 확인한다. 검증 환경을 띄울 수 없으면 해당 단계는 **미실행**으로 남기고 필요한 환경을 적는다.

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
