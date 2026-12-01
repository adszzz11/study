---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

## 1차 자료

RJ Corwin의 글은 SeaCat Hello World 영상의 편집 transcript다. 제공 자료의 공개일은 2026-11-30이다. 단일 Claude Code 세션에서 다중 호스트 Pod로 넘어간 과정과 참여 도구를 살펴볼 수 있다.

| 영상 시각 | 원문 주제 | 읽을 때 확인할 항목 |
|---|---|---|
| 6:00, 9:10 | Cook과 두 캠페인 비교 | 구현을 어디까지 끝냈고 리뷰에서 실제 플레이를 했는지 확인한다. |
| 18:00 | Fable에서 Opus 5.5로 전환 | 모델 사용량과 호스트 메모리가 각각 실행에 어떤 영향을 줬는지 확인한다. |
| 13:45, 21:10 | Buzz, Catbox, JEV | 원격 알림과 메시지 전달을 어느 계층에서 처리했는지 확인한다. |
| 25:24 | Slider와 QR | 플레이 중 내린 판단을 구체적인 설정값으로 전달한 흐름을 확인한다. |

## 수치와 재현 범위

- 저자는 Pod에서 하룻밤에 **변경 7~8건**을 처리했다고 회고한다. 글 도입부의 **하루 약 8개 PR 반영**은 다른 단위의 지표다. 작업 난이도와 재작업량을 통제한 생산성 비교는 자료에 없다.
- Opus 5.5의 벤치마크와 비용 우위는 저자가 전한 도입 배경이다. 측정 조건을 적용할 환경에 맞춰 별도로 확인해야 한다.
- Catbox 재현에는 저장소 접근이 필요하다. 저자는 접근을 제공할 의향과 오픈소스 공개 희망을 밝혔다.

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
