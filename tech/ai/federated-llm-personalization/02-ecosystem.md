---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## 접근 방식 비교

| 접근 | 개인화 지점 | 적합한 조건 | 검증할 trade-off |
|---|---|---|---|
| Local-only adaptation | client별 학습 또는 agent 설정 | client 고유 요구가 크거나 공유 자산이 제한적 | 로컬 데이터가 적은 client의 품질 |
| Shared-only adaptation | 공통 모델 또는 agent 자산 사용 | client 간 작업과 요구가 유사 | 전체 평균에 가려지는 개별 client 손실 |
| Homogeneous federated fine-tuning | 공통 모델 update와 client별 추가 학습 | client가 호환되는 모델 구조를 운영 | client별 품질 이득 대비 학습·통신 비용 |
| Heterogeneous federated fine-tuning | 모델 간 전달 신호와 client별 학습 | 각 client가 서로 다른 모델을 유지 | 공통 신호에서 약해지는 작업, 신호 생성·전달 비용 |
| Federated non-parametric agent adaptation | client별 prompt·memory·skill 선택과 실행 | 요구가 지시, 지식, 절차에 집중되고 자주 바뀜 | 모델·tool 간 호환성, context와 호출 비용 |

## 비교군 설계

같은 client의 held-out 입력과 비교 가능한 자원 예산에서 세 비교군을 실행한다.

| 비교군 | 적용 방식 | 결과의 용도 |
|---|---|---|
| Local-only | 로컬 정보로만 적응 | 협업 지식 사용 전 기준선 |
| Shared-only | 공통 산출물을 client별 추가 적응 없이 사용 | 로컬 선택·보정 적용 전 기준선 |
| Shared + local | 공유 산출물을 로컬 정보로 선택하거나 보정 | 두 기준선 대비 추가 효과 추정 |

Shared + local과 Local-only의 차이는 협업의 추가 효과를, Shared + local과 Shared-only의 차이는 로컬 적응의 추가 효과를 나타낸다. 점수는 client별로 계산하고 평균, 하위 구간, 하락한 client 비율을 함께 보고한다. 학습 시간과 통신량, 요청당 token, 검색·tool 호출 지연, 저장량 중 적용 경로의 비용을 같은 표에 기록한다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
