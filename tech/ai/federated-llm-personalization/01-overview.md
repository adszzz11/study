---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

Federated learning은 client의 로컬 학습 데이터를 모으지 않고 협업할 수 있게 한다. Federated LLM Personalization은 그 협업에서 얻은 지식을 각 client의 목표에 맞추는 과정까지 다룬다. 공유 대상을 정하고, 로컬에서 유지할 데이터·선호·권한을 명시하고, 그 정보가 공유 지식의 적용을 어떻게 바꾸는지 설계한다.

## Why

기관마다 문서와 접근 권한이 다르고, 사용자마다 원하는 응답 형식이 다르다. 공통 해법은 평균 품질을 높이면서도 일부 client에는 손해를 줄 수 있다.

- **Transfer compatibility**는 공유 지식을 client의 모델과 실행 환경에서 해석하고 사용할 수 있는지를 뜻한다. Skill이 로드되어도 필수 tool 권한이 없으면 실행이 실패한다.
- **Personalization benefit**은 해당 client의 목표가 얼마나 개선되는지를 뜻한다. Skill 실행이 성공해도 작업 완료율이나 비용이 개선되는지는 held-out 작업에서 따로 측정한다.

## 핵심 특징

아래 공유 산출물과 적용 방식은 survey의 분류를 바탕으로 한 설계 예시다.

| 경로 | 공유 후보 | 로컬 적용 | 확인할 조건 |
|---|---|---|---|
| Homogeneous fine-tuning | 공통 모델의 parameter update | 공유 update 적용 후 로컬 추가 학습 | 초기 모델과 parameter 구조 호환성, client별 성능 하락 |
| Heterogeneous fine-tuning | 공통 입력에 대한 모델 출력 등 전달 가능한 학습 신호 | client마다 자기 모델에 신호를 반영해 학습 | 출력 의미·형식 일치, 공통 입력의 대표성 |
| Prompt adaptation | 지시문, 예시, template | 작업·선호에 따라 선택하고 조합 | 지시 준수율, 추가 token 대비 품질 변화 |
| Memory adaptation | 재사용 가능한 사례와 해결 기록 | 현재 요청과 관련된 공유 사례 및 로컬 기록 검색 | 관련성, 접근 범위, 오래되거나 충돌하는 기록 |
| Skill adaptation | 반복 작업 절차와 tool 사용 규약 | 로컬 tool에 연결하고 권한·입출력 규약에 맞춰 실행 | 로드·실행 성공률, 작업 완료율, 품질 변화 |

Fine-tuning은 모델 파라미터를 갱신한다. Non-parametric adaptation은 실행 시 agent가 쓰는 지시문, 정보, 절차를 갱신한다. Memory 항목을 바꾸면 재학습 없이 다음 요청부터 적용할 수 있고, 그 효과는 검색 품질과 context 길이에 좌우된다. Skill 적용 비용은 client별 tool 연결과 검증에도 든다.

원본 학습 데이터의 비집중화는 데이터 배치를 설명한다. Privacy evidence에는 공유 산출물에 남을 수 있는 로컬 정보, 접근 가능한 주체, 위협 모델과 실제 점검 결과를 남긴다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
