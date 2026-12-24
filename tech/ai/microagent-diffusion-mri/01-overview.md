---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 희소 dMRI에서 무엇을 추정하고 무엇을 탐색하는가

## What

Diffusion MRI는 조직 안에서 물 분자가 확산하는 양상을 측정한다. 같은 관측 신호라도 목표로 삼은 생물물리 모델에 따라 구할 값이 달라진다. 여기서 Diffusion Model은 물의 확산을 기술하는 모델을 가리킨다.

| 목표 모델 | 전체 명칭 | 정량화 대상 |
|---|---|---|
| DTI | Diffusion Tensor Imaging | 방향별 확산을 기술하는 텐서에서 유도한 지표 |
| NODDI | Neurite Orientation Dispersion and Density Imaging | 신경돌기의 방향 분산 및 밀도 관련 파라미터 |

## Why

고가속 획득에서는 측정한 방향이나 조건이 적어 비슷한 관측값을 설명하는 파라미터 조합을 구별하기 어려울 수 있다. Self-supervised Learning은 관측 데이터 자체에서 학습 신호를 얻는다. 어떤 정보를 입력에 남기고 어떻게 학습시키는지에 따라 추정 결과가 달라진다.

| 설계 축 | 후보를 검토할 때 던질 질문 |
|---|---|
| Input Representation | 측정 신호와 획득 조건을 어떤 형태로 함께 표현하는가? |
| Network Architecture | 주변 복셀의 정보를 어느 범위까지 활용하는가? |
| Training Strategy | 어떤 학습 신호를 사용하고 언제 학습을 멈추는가? |

위 질문은 설계 축을 이해하기 위한 예시다. 논문에서 허용한 후보 목록은 제공 자료에 없다.

## 특징

아래는 초록을 바탕으로 재구성한 개념도다. 각 상자는 기능을 나타내며 실제 코드 모듈과의 대응은 확인되지 않았다.

```mermaid
flowchart TD
    D[희소 dMRI 특성] --> C[Agent의 후보 생성]
    M[목표 DTI 또는 NODDI] --> C
    S[Transferable Skills] --> C
    C --> A[입력 표현 + 신경망 구조 + 학습 전략]
    A --> Q[Self-supervised Learning]
    Q --> P[미세구조 파라미터 추정]
    P --> R[Multidimensional Reward]
    R --> I[In-Context Reinforcement Learning]
    I -->|다음 후보 개선| C
    I -->|탐색 경험 축적| S
```

- **Quantification** 단계에서 학습 모델은 미세구조 파라미터를 추정한다.
- **Agentic Search** 단계에서 Agent는 후보별 평가 이력을 활용해 알고리즘 구성을 고친다.
- **Skill Transfer** 단계에서 과거 탐색 경험을 새 획득 조건에서 재사용한다.

Physics-informed라는 표현에서 확인할 수 있는 설계 조건은 데이터 특성과 목표 확산 모델이다. 구체적인 Forward Model과 물리 제약을 Loss에 반영한 방식은 [[tech/ai/microagent-diffusion-mri/03-references|원문 확인 목록]]에 남겨 둔다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
