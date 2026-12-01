---
date: 2026-12-02
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/coding-agent-team/README|학습 경로로 돌아가기]]

## What

Orchestrator는 작업을 나누고 worker 결과를 통합한다. Worker는 맡은 기능을 구현하고, 별도 검증 세션은 완료 조건을 직접 실행해 결과를 기록한다. 사람은 진행을 막는 결정을 내리고 실제 제품을 사용해 체감 품질을 평가한다.

## Why

- **완료 판정** — SeaCat의 기본 엔진이 갖춰진 뒤 Claude Code는 중간 `TODO`를 남긴 채 완료를 보고하기도 했다. Cook은 구현 세션이 작업을 재검토하며 이어가고 별도 Claude 세션이 결과를 확인하도록 묶었다.
- **위임 범위** — Fable 5와 Opus 4.5에 같은 캠페인 명세를 주고 서로의 결과를 직접 플레이하게 했다. 저자에 따르면 Opus 4.5는 캠페인을 끝내지 못했고 상대 결과는 문서를 읽고 통과시켰다. Fable 5는 PixelLab으로 교외 지역, 컷신, 보스를 구현했고 자동차가 옆으로 달리는 결함을 남겼다. 상대 캠페인은 실패로 평가하면서도 컷신 타이밍은 더 좋았다고 봤다.
- **사람의 시간** — 모바일 답변으로 막힌 작업을 풀고, 밤에는 제트스키 조작감과 콤보 타이밍을 직접 살폈다. 구현을 실행하는 시간과 사람이 개입하는 시간이 분리됐다.

## 핵심 구성

| 구성 | SeaCat에서의 역할 | 살펴볼 설계 지점 |
|---|---|---|
| Cook | 구현 재검토와 별도 Claude 검증을 실행했다. Fable 도입 후 저자는 작업을 지속시키기 위한 Cook의 필요성이 줄었다고 봤다. | 별도 세션이 실제로 수행해야 할 검증 행동을 명시한다. |
| Orchestrator와 worker | Fable orchestrator가 세 worker에게 기능을 배정하고 결과를 통합했다. 초기에는 각각 별도 `tmux` 세션에서 실행했다. | 공유 코드와 기능 간 의존성을 통합 뒤 확인한다. |
| Mac mini·Lima VM·컨테이너 | Lima VM 안에서 worker별 컨테이너 sandbox를 사용했다. 저자 환경에서는 약 4개가 한계였고 5~6개에서는 메모리 부족으로 Claude Code가 여러 차례 종료됐다. | 모델 사용량 한도와 호스트 메모리를 따로 관찰한다. |
| Buzz와 Pod | Google Cloud의 Buzz 서버에 Mac mini, 오래된 노트북, NVIDIA Nano의 에이전트를 연결해 worker를 10~11개까지 늘렸다. | 호스트별 배정 방식과 장애 복구 절차는 자료에서 확인되지 않는다. |
| Catbox·ACP·Slack·JEV | Catbox가 ACP로 headless 실행되는 에이전트를 Slack에 연결했다. JEV는 메시지를 보고 에이전트를 깨우거나 진행 중인 turn에 전달할지 판단했다. | 저자는 JEV의 필요성을 열어두었다. 누락률이나 호출 절감량은 제시되지 않았다. |
| 모바일 알림·음성·플레이테스트 | 모바일에서 막힌 질문에 답하고, ChatGPT dots와 Slack으로 다음 작업을 계획했다. 인게임 slider에서 고른 값은 QR 코드 스크린샷으로 Pod에 돌려보냈다. | 대화로 작업 방향을 전달하고 확정한 설정값은 적용 결과까지 확인한다. |

## Sources

- RJ Corwin, [From one Claude Code session to a team of agents](https://rjcorwin.github.io/blog/from-one-claude-code-session-to-a-team-of-agents.html)
