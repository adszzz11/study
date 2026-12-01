---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

| 비교 지점 | 사례의 선택지 | 관찰된 차이 |
|---|---|---|
| 기능 완료 | Claude Code 단일 세션 · Cook · Fable 5 기반 실행 | 처음에는 사람이 미완료를 지적했다. Cook으로 재검토와 별도 검증을 묶었고 Fable 사용 후에는 작업 지속을 위한 반복 도구 의존도가 낮아졌다고 저자는 느꼈다. |
| 캠페인 구현과 검수 | Opus 4.5 · Fable 5 | 같은 명세에서 구현 범위와 실제 플레이 여부가 달랐다. 컷신 타이밍 평가는 캠페인 전체 결과와 별개로 기록할 가치가 있었다. |
| 모델 사용량 | Fable · Opus 5.5 | Fable 사용 중 한도에 부딪혔다. Opus 5.5로 바꾼 뒤 저자는 주간 한도 초기화 직후 토요일 정오부터 수요일 무렵까지 연속 실행했다고 보고했다. |
| 원격 대응 | `ngrok` SSH 터널과 `tmux` · Buzz · Catbox와 Slack | SSH로 Android에서 coordinator 세션에 직접 접속했다. Buzz는 모바일 알림과 에이전트 대화 규칙을 제공했다. Catbox는 Slack을 접점으로 삼고 메시지 처리 판단에 JEV를 사용했다. |
| 다음 작업 계획 | 모바일 텍스트 · ChatGPT dots 음성과 Slack | 텍스트로 진행을 확인하고 답변했다. 음성 연결 뒤에는 이동 중에 sprint planning을 할 수 있었다. |
| 플레이 감각 조정 | 대화로 값을 바꾸는 반복 요청 · 인게임 slider와 QR | Slider에서 여러 값을 직접 시험한 뒤 선택값을 QR로 보내면서 플레이 중에 조정을 마칠 수 있었다. |

모델 선택은 구현 범위, 검증 중 실제 행동, 컷신처럼 항목별 품질, 사용량을 각각 살펴본다. 이 사례는 한 프로젝트의 비교이며 모델 전반의 성능을 추정하기에는 표본과 통제 조건이 부족하다.

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
