---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# CoEMA 읽기 가이드

[[tech/ai/coema-online-model-adaptation/README|학습 경로로 돌아가기]]

## 자료 범위

원 논문은 *CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation*이다. 이 노트 묶음의 근거는 제공된 초록 요약이다. 본문과 공식 구현은 대조하지 않았다.

| 초록 요약에서 파악한 내용 | 본문에서 확인할 질문 |
|---|---|
| Counterfactual Attribution으로 업데이트 기여도 추정 | 업데이트를 생략한 뒤 후속 결정도 다시 계산하는가? |
| Replay-based Validation으로 학습 신호 검증 | 어떤 상태를 복원하며 어떤 기준으로 신호를 채택하는가? |
| 실제 Drift를 반영한 환경 생성 | 실제 환경과 생성 환경의 유사도를 어떻게 측정하는가? |
| 미해결 문제를 반영한 환경 생성 | 실패 사례와 일반 사례의 비중을 어떻게 정하는가? |
| 전략과 환경의 양방향 공동 진화 | 각 루프를 따로 제거한 실험에서 미경험 환경의 성능은 어떻게 달라지는가? |

## 읽으면서 남길 근거

- **Methods**에서 기여도 정의, Replay 단위, 환경 생성 제약을 찾아 해당 절과 수식 번호를 기록한다.
- **Experiments**에서 시간순 분할, 피드백 지연과 누락 설정, 업데이트 비용을 확인한다.
- **Results**에서 기존 환경의 성능과 미경험 환경으로의 전이를 구분한다. 비교 대상과 평가 조건이 같은 표만 함께 읽는다.

[[tech/ai/coema-online-model-adaptation/04-learning/01-getting-started|기여도 계산]]의 수식과 수치, [[tech/ai/coema-online-model-adaptation/05-projects|프로젝트]]의 비교군은 학습용 제안이다. 논문의 성능 수치나 공식 실행법으로 인용하지 않는다.

## Sources

- [CoEMA: A Self-Evolving Online Data Agent for Continuous Model Adaptation](https://arxiv.org/abs/2612.45872)
