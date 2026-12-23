---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## ID01 실험의 비교 조건

| 접근 | 스캔별 판단 | 초록에서 확인되는 결과 | 비교 역할 |
| --- | --- | --- | --- |
| 전문가의 fine-tuned 분석 | 전문가가 체인과 후보를 조정 | Agent 재구성 결과의 전문가 일치도 기준 | 참조 결과 |
| 전문가의 고정 알고리즘 체인 | 전문가가 사용한 순서로 고정 실행 | Strained scans의 약 25% 해결 | 스캔별 결정을 제거한 비교군 |
| 전문가 지도 분석으로 훈련된 agent | 전문가 분석에서 얻은 `skills`로 체인과 후보를 판단 | ID01 데이터셋 전체 재구성, 전체 훈련 분석 112 GPU-hours | 전문가 지도를 포함한 분석 |
| `skills`만 받은 새 agent | 전달된 절차로 처음부터 분석 | 14.6 GPU-hours, 자신이 해결한 스캔에서 전문가 일치도가 훈련된 agent에 근접 | 절차 전달과 재사용 |

## 지표 읽기

- **해결률**은 비교 대상 스캔 집합을 먼저 명시한다. 약 25%의 분모는 전체 스캔 중 strained scans에 해당하는 부분집합이다.
- **전문가 일치도**는 평가에 포함된 스캔을 명시한다. 새 agent의 일치도는 자체 해결 스캔에서 측정한 결과다. 초록은 이 agent의 전체 해결률과 일치도 산식을 제시하지 않는다.
- **GPU 비용**은 실행 범위를 함께 적는다. 112 GPU-hours에는 전체 훈련 분석이, 14.6 GPU-hours에는 `skills` 전달 후 재분석이 해당한다. 동일 작업의 속도를 평가하려면 처리 범위와 하드웨어 조건을 맞춘 별도 측정이 필요하다.

[[tech/ai/agentic-xray-phase-retrieval/README|학습 경로로 돌아가기]]

## Sources

- Simonne et al., arXiv:2612.35577. https://arxiv.org/abs/2612.35577
