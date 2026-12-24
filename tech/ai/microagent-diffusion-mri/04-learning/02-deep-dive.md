---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive — 한 번의 탐색과 데이터 간 전이

## 후보 구성

아래 수식과 의사코드는 초록의 개념을 설명하기 위해 만든 것이다. 논문 원문 수식이나 공식 API로 인용할 수 없다.

$$
c = \pi(D,M,S), \qquad c=(R,A,T)
$$

$D$는 획득 조건을 포함한 dMRI 특성, $M$은 목표 확산 모델, $S$는 과거 탐색에서 얻은 Skill이다. 정책 $\pi$가 입력 표현 $R$, 신경망 구조 $A$, 학습 전략 $T$를 제안한다.

## In-Context Reinforcement Learning

한 데이터에서 이미 평가한 후보와 그 결과를 순서대로 모으면 탐색 이력 $H_t$가 된다.

$$
\mathbf r(c)=[r_1(c),\ldots,r_k(c)], \qquad
H_t=((c_i,\mathbf r(c_i)))_{i=1}^{t}
$$

$$
c_{t+1}=\pi(D,M,S,H_t)
$$

```text
H ← 빈 이력
탐색 예산이 남아 있는 동안
    c ← 데이터 특성, 목표 모델, Skill, H를 바탕으로 제안
    추정값 ← c에 따라 Self-supervised 학습 후 정량화
    r ← 후보를 여러 기준으로 평가한 피드백
    H ← H 끝에 (c, r) 추가
다음 데이터에서 활용할 Skill로 탐색 경험 정리
```

후보 내부의 학습은 관측 신호에서 파라미터를 추정한다. 바깥쪽 탐색은 후보 평가 결과를 받아 다음 설계를 바꾼다. Agent 가중치의 갱신 여부는 제공 자료로 판단하기 어렵다.

## Multidimensional Reward 읽기

가령 두 평가값에서 큰 값이 더 좋다고 하자. 가상 후보 A가 (0.9, 0.4), B가 (0.7, 0.8)이면 첫 기준은 A를, 둘째 기준은 B를 선호한다. 단순 평균으로는 B가 앞서지만 첫 기준에 80%를 배정하면 A가 앞선다.

이 예시처럼 결합 규칙이 선택을 바꿀 수 있다. 원문에서 각 항목의 단위와 방향, 정규화, 가중치, 충돌 처리, 정답이 부족할 때의 신뢰성을 확인해야 한다. 정확도·물리적 일관성·실행 비용이 실제 Reward에 들어갔는지는 미확인이다.

## Transferable Skills

현재 탐색의 이력 $H_t$와 다른 데이터에서도 사용할 경험 $S$를 구별하자. 새 해상도에서 이력은 비어 있어도 이전에 축적한 Skill은 첫 후보 제안에 활용할 수 있다는 것이 이 개념도의 해석이다.

Phantom에서 해상도별로 다른 구성이 생성됐다는 관찰은 적응성을 뒷받침한다. 어느 축의 변화가 오차 감소를 이끌었는지 알려면 [[tech/ai/microagent-diffusion-mri/05-projects|설계 축별 비교]]가 필요하다. Skill의 표현 형식이나 검색 알고리즘은 알려진 것으로 가정하지 않는다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
