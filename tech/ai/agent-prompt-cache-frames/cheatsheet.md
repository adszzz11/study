---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames Cheatsheet

## 구성과 검증

- **Context 구성** — Memory는 지식, Skills는 절차, Frames는 재사용할 prompt prefix와 운영 정책을 관리한다.
- **실행** — 선언적 Frame에 이름·버전, 공유 범위와 수명 정책을 두고 provider의 실제 cache 결과를 관측한다.
- **관측** — 호출별 cost/reset ledger에서 cache-served token 비율과 write spend를 함께 추적한다.
- **검증** — 현행 정책의 replay를 실측 ledger와 대조한 뒤 같은 트래픽과 가격으로 후보 정책을 비교한다.

## 지표

| 지표 | 합계 기준 계산식 |
|---|---|
| Cache-served token 비율 | Cache-served token / 전체 prompt token |
| Cache write 비용 비중 | Cache write spend / 전체 input spend |
| 현행 replay 비용 오차 | 현행 정책의 추정 input spend − 실측 input spend |
| 후보 정책 비용 차이 | 후보 정책의 추정 input spend − 현행 정책의 추정 input spend |

## 운영 점검

- [ ] 같은 버전에서 렌더링한 prefix의 byte hash가 일치한다.
- [ ] 공유 정책에 참여자와 권한 범위를 반영한다.
- [ ] Input spend와 write spend의 시간 범위, 통화, 가격 기준이 일치한다.
- [ ] Reset 근거와 원인 미확인 사례를 ledger에 기록한다.
- [ ] Replay는 호출 순서와 간격을 보존하며 정책 변수 하나씩 비교한다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
