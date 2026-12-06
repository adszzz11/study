---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

8×8 grayscale 이미지의 중앙 4×4 영역 평균 밝기를 예측한다. 합성 이미지 하나에서 계산한 스칼라 정답 하나를 사용한다. 모델은 이미지마다 스칼라를 출력하며 학습 loss는 MSE, 해석용 지표는 밝기 단위의 MAE다.

## 한 번의 업데이트 확인

PyTorch가 설치된 환경에서 다음 코드를 실행한다. 두 모델은 같은 초기 상태와 입력 배치를 사용한다.

```python
from copy import deepcopy

import torch
from torch import nn

torch.manual_seed(7)
images = torch.rand(16, 1, 8, 8)
targets = images[:, :, 2:6, 2:6].mean(dim=(2, 3))
initial = nn.Sequential(
    nn.Sequential(nn.Flatten(), nn.Linear(64, 16), nn.Tanh()),
    nn.Linear(16, 1),
)

for freeze in (True, False):
    model = deepcopy(initial)
    extractor, head = model
    extractor.requires_grad_(not freeze)
    optimizer = torch.optim.SGD(
        (param for param in model.parameters() if param.requires_grad),
        lr=0.1,
    )
    before = {name: param.detach().clone() for name, param in model.named_parameters()}

    optimizer.zero_grad()
    predictions = model(images)
    loss = nn.functional.mse_loss(predictions, targets)
    loss.backward()
    optimizer.step()

    for index, module in enumerate((extractor, head)):
        has_gradient = any(param.grad is not None for param in module.parameters())
        changed = any(
            not torch.equal(before[f"{index}.{name}"], param.detach())
            for name, param in module.named_parameters()
        )
        print(f"freeze={freeze}, module={index}, gradient={has_gradient}, updated={changed}")

    with torch.no_grad():
        batch_mae = nn.functional.l1_loss(model(images), targets)
    print(f"batch_mae={batch_mae.item():.4f}")
```

| 설정 | 특징 추출부 (`module=0`) | 예측부 (`module=1`) |
| --- | --- | --- |
| `freeze=True` | Gradient 없음, 파라미터 유지 | Gradient 있음, 파라미터 변경 |
| `freeze=False` | Gradient 있음, 파라미터 변경 | Gradient 있음, 파라미터 변경 |

이 실습의 MAE는 업데이트에 사용한 batch에서 계산한다. 일반화 성능은 [[tech/ai/end-to-end-learning/04-learning/02-deep-dive|심화 실습]]에서 별도 검증 이미지로 측정한다.

## Sources

- PyTorch Autograd mechanics. <https://docs.pytorch.org/docs/stable/notes/autograd.html>

[[tech/ai/end-to-end-learning/README|딥러닝 모델의 End-to-End 학습]]
