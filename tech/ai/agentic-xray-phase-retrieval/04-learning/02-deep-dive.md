---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 절차만 전달해 재분석하기

1. [[tech/ai/agentic-xray-phase-retrieval/04-learning/01-getting-started|시작하기]]의 결정 기록에서 관찰 조건, 허용하는 후속 단계, 후보 채택 규칙을 추출한다.
2. 스캔별 정답과 이전 실행 로그는 평가용으로 보관한다. 새 세션에는 모의 입력과 작성한 `skill`을 제공해 처음부터 처리하게 한다.
3. 절차를 추출한 스캔을 다시 처리한 결과와 별도로, 작성에 사용하지 않은 모의 스캔에서도 같은 절차를 평가한다. 입력, 성공 기준, 실행 예산을 각 비교 조건에서 맞춘다.

```yaml
version: 0.1.0
start_chain: [A, B]
after_b:
  observation: minimum_candidate_residual
  if_above: 0.10
  run_once: C
acceptance:
  maximum_residual: 0.10
  require_shape_check: true
  rank_by: lowest_residual
  tie_breaker: candidate_id
  no_eligible_candidate: mark_unsolved
```

예시 규칙에서 B 이후 잔차만으로 C 실행 여부를 결정하면, 낮은 잔차와 형태 실패가 동시에 나타나는 사례를 놓칠 수 있다. 그런 스캔을 평가에 넣고, 형태 검사까지 분기에 반영한 다음 버전이 결과에 어떤 영향을 주는지 비교한다.

## 결과 집계

| 지표 | 집계 대상 |
| --- | --- |
| 전체 해결률 | 채택 기준을 만족한 스캔 수 / 전체 입력 스캔 수 |
| Strained scan 해결률 | 해결한 strained scans 수 / strained scans 수. 모의 입력에는 해당 라벨을 사전에 부여 |
| 참조 일치도 | 해결 스캔에서 참조 후보 ID가 일치한 수 / 참조가 있는 해결 스캔 수 |
| 공통 해결 사례의 차이 | 양쪽이 해결하고 참조가 있는 스캔에서 결과 비교 |
| 계산 비용 | 실제 GPU 실행이면 총 GPU-hours와 해결 스캔당 GPU-hours. 모의 실습이면 처리 단계 실행 횟수 |

후보 ID 일치는 이 실습을 위한 지표다. 논문에서 사용한 전문가 일치도 산식은 초록에서 확인할 수 없다.

[[tech/ai/agentic-xray-phase-retrieval/README|학습 경로로 돌아가기]]

## Sources

- Simonne et al., arXiv:2612.35577. https://arxiv.org/abs/2612.35577
