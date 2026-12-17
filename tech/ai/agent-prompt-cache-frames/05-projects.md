---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames Projects

| 프로젝트 | 구현 범위 | 검증 기준 |
|---|---|---|
| 코딩 Agent의 Cache Cost Ledger | 호출마다 Frame 이름·버전, cache 사용량, 입력 비용, reset 정보를 기록한다. 버전별 write spend를 집계한다. | 비용이 집중된 버전과 호출을 찾고, 원본 사용량 및 적용 단가와 집계를 대조할 수 있다. |
| Frame 정책 Replay 비교기 | 동일한 호출 기록으로 현행 정책과 후보 sharing·lifetime 정책을 replay한다. 실행마다 한 가지 정책 변수만 변경하고 가격·cache 동작 가정을 저장한다. | 추정 input spend, write spend, reset 횟수의 차이와 현행 replay의 실측 대비 오차를 확인할 수 있다. |
| 공통 작업 지시문의 버전 관리 | 반복되는 작업 지시문을 Frame으로 관리하고 세션별 문맥은 호출마다 조립한다. 지시문 개정 전후를 비교한다. | 동일 버전의 렌더링 결과가 byte-stable이다. 새 버전의 write 비용과 작업 품질을 각각 비교할 수 있다. |

- Ledger의 필드와 비교 절차는 [[tech/ai/agent-prompt-cache-frames/04-learning/02-deep-dive|Deep Dive]]에서 가져온다.
- 지시문 버전 관리는 [[tech/ai/agent-prompt-cache-frames/04-learning/01-getting-started|시작하기]]의 hash 검사로 출발한다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
