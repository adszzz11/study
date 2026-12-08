---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 필요할 때 | 읽거나 갱신할 위치 |
|---|---|
| 다음 작업을 고를 때 | `What’s Next`, 현재 Release, Task 우선순위·담당자·Signal |
| 새 세션에 넘길 때 | Task의 목표·완료 기준, Evidence, Activity와 마지막 에이전트 업데이트 |
| 피드백 근거를 볼 때 | Signal과 연결된 Task, Release |
| 출시 기록을 확인할 때 | Dashboard, Release, 공개 Roadmap·Changelog |

## Task 업데이트 양식

```text
Task와 Release
착수 이유와 관련 Signal
진행 상태와 담당자
구현 변경과 결정 이유
실행한 테스트와 결과
남은 작업과 검토 요청
```

## 상태 변경 전후

- [ ] 시작 전 담당자와 최신 상태를 다시 읽고, 작업을 맡으면 `In Progress`로 갱신한다.
- [ ] 검토 요청 시 `In Review`를 사용할 수 있는지 확인하고 재현·검증에 필요한 정보를 남긴다.
- [ ] `Done` 전환 후 Release 완료와 공개 Changelog 반영을 각각 확인한다.

**MCP 주소** · `https://getfrostbyte.dev/mcp`

[[tech/devtools/frostbyte-agent-project-tracker/README|학습 경로]]

## Sources

- [Frostbyte – Project tracker for coding agents](https://getfrostbyte.dev/?via=hn)
