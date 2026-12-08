---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 1. 병렬 가시성과 중복 인수

1. 같은 샘플 Release의 독립적인 Task 두 개를 Claude Code와 Codex에 하나씩 배정한다. 양쪽에서 상태를 갱신한 뒤 서로 상대 Task를 다시 읽어 반영 시점과 표시되는 변경 내용을 기록한다.
2. 별도 샘플 Task 하나로 두 세션이 같은 초기 상태를 읽도록 한 뒤 거의 동시에 상태를 갱신한다. 각 세션의 응답, 최종 상태·담당자, Activity에 기록된 순서를 비교한다. 두 세션이 상태를 갱신할 수 있었다면 둘 다 작업을 인수했다고 판단했는지도 확인한다.
3. 두 실험 모두 코드 수정 없이 상태 갱신까지만 실행해 관찰한다. 중복 인수가 보이면 팀 실습에서는 작업 전에 담당자를 지정한 뒤 다음 작업으로 넘어간다.

```text
Task ID / 세션 / 조회 시각 / 조회한 초기 상태와 담당자
갱신 시각 / 갱신 응답 / 갱신 후 재조회 결과
Activity에 남은 변경 순서 / 두 세션의 인수 판단
```

## 2. 리뷰와 출시 상태

| 시점 | 조작 | 관찰 |
|---|---|---|
| 검토 요청 | 테스트 결과를 남기고 Task를 `In Review`로 이동 | Dashboard의 상태와 Activity의 변경 주체 |
| 검토 완료 | 사람이 결과를 확인하고 `Done`으로 전환 | Release의 남은 Task 수, Roadmap과 Changelog의 표시 |
| 출시 완료 | Release를 완료하고 실제 배포가 있다면 배포 시각을 별도로 기록 | Dashboard 진행률, 공개 Roadmap과 Changelog에 반영된 시점 |

에이전트 완료 권한은 연결한 계정에서 `In Review`와 `Done` 각각의 변경 가능 여부를 확인한다. 제품 페이지에는 에이전트의 전환 범위를 선택하는 별도 Task 카드가 나온다. 각 실험의 결과는 사용한 계정과 프로젝트에서 관찰한 동작으로 기록한다.

[[tech/devtools/frostbyte-agent-project-tracker/README|학습 경로]]

## Sources

- [Frostbyte – Project tracker for coding agents](https://getfrostbyte.dev/?via=hn)
