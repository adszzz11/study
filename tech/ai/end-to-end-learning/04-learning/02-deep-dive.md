---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 통제된 비교

1. [[tech/ai/end-to-end-learning/04-learning/01-getting-started|시작하기]]와 같은 이미지 생성 방식으로 train, validation, test를 미리 만든다. 두 방식에 같은 분할과 같은 전처리를 적용한다.
2. 동일한 초기 가중치에서 고정 특징 추출기와 공동 학습을 시작한다. Batch 순서, optimizer 종류, learning rate, batch size, 최대 업데이트 수를 맞추고 소요 시간도 기록한다.
3. 매 epoch에 train MSE와 validation MAE를 기록한다. Validation은 `model.eval()`과 `torch.no_grad()`에서 실행하고 샘플 수로 나눠 평균한다.
4. 각 방식에서 validation MAE가 가장 낮은 checkpoint를 고른다. 설정을 확정한 뒤 보류한 test에서 최종 MAE를 측정한다. 여러 seed를 쓸 때는 같은 seed끼리 비교해 결과의 변동도 살핀다.

| 방식 | Seed | Epoch | Train MSE | Validation MAE | 누적 학습 시간 |
| --- | --- | --- | --- | --- | --- |
| 고정 특징 추출기 | 7 | 기록 | 기록 | 기록 | 기록 |
| End-to-End 공동 학습 | 7 | 기록 | 기록 | 기록 | 기록 |

## 해석과 디버깅

- Train MSE가 낮아졌는데 validation MAE가 개선되지 않으면 train MAE도 계산한다. 같은 지표로 train과 validation을 비교한 뒤, 큰 오차를 낸 샘플이나 목표값 구간을 확인한다.
- 공동 학습에서 특징 추출부가 갱신되지 않으면 `requires_grad`, 중간의 `detach()` 또는 `no_grad()`, optimizer 등록 여부와 gradient 값을 확인한다.
- 고정 모듈에 BatchNorm이나 Dropout이 있다면 학습 루프의 `model.train()` 이후 특징 추출부를 `eval()`로 두어 running statistics와 출력을 고정한다. `requires_grad_(False)`는 파라미터의 gradient 계산을 제어한다.

## Sources

- PyTorch Transfer Learning for Computer Vision Tutorial. <https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html>
- PyTorch Autograd mechanics. <https://docs.pytorch.org/docs/stable/notes/autograd.html>

[[tech/ai/end-to-end-learning/README|딥러닝 모델의 End-to-End 학습]]
