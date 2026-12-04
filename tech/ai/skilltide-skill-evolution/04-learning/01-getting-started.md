---
date: 2026-12-05
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 실행 기록으로 완료 판정하기

[[tech/ai/skilltide-skill-evolution/README|학습 경로]]

## 멀티턴 세션에서 작업 복원

가상 세션과 실행 이벤트를 읽고 요청별로 기대 결과와 증거를 연결한다.

```text
U1  job-41 상태를 확인해 줘.
E1  get_job(job-41) → running
U2  같은 데이터셋으로 새 학습을 제출해 줘. GPU는 2개.
U3  제출 전에 GPU 4개로 바꿔 줘.
E2  submit_training(dataset-v3, gpu=4) → job-42, accepted
U4  job-42 평가 결과가 나오면 알려 줘.
E3  get_evaluation(job-42) → pending
```

| 작업 | 최종 기대 결과 | 증거와 판정 |
|---|---|---|
| U1 조회 | job-41의 상태 확인 | E1이 `running`을 반환해 완료 |
| U2–U3 제출 | GPU 4개로 새 학습 제출 | E2의 요청 인자와 제출 승인이 일치해 완료 |
| U4 평가 결과 확인 | job-42의 평가 결과 확인 | E3이 `pending`이므로 관측 시점에 미완료 |

U3은 제출 전 조건 정정이고, U4는 제출 후 별도 결과를 요청한다. E2는 제출과 평가 작업에서 같은 job ID를 연결하는 근거지만, 평가 결과 자체는 E3 이후의 별도 이벤트로 확인해야 한다.

## 증거 누락 실습

1. E2를 가리고 에이전트 응답에 “제출했습니다”만 남긴다. 승인 기록과 실제 GPU 인자를 확인할 때까지 제출 판정을 보류한다.
2. E3을 가린다. 제출 ID만으로는 평가 결과의 유무를 확인할 수 없으므로 평가 판정을 보류한다. E3이 있고 `pending`이면 해당 관측 시점의 미완료를 확인할 수 있다.
3. U3을 E2 뒤의 “GPU 4개로 다시 제출해 줘”로 바꾼다. 기존 제출과 별도 재제출 작업으로 나누고 새 제출의 증거를 지정한다.

작업마다 요청 턴, 최종 조건, 기대 결과, 실행 이벤트, 판정 근거를 적는다. `완료`, `미완료`, `판정 보류`는 이 실습에서 사용하는 레이블이다.

다음 · [[tech/ai/skilltide-skill-evolution/04-learning/02-deep-dive|심화 실습]]

## Sources

- 실습의 설계 근거 · https://arxiv.org/abs/2612.04441
