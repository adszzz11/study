---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

Agent Skills의 progressive disclosure에서는 selector에 스킬 이름과 설명을 먼저 보여 준다. selector가 출력한 스킬 이름이 다음에 로드할 절차를 지정한다.

```text
과제 입력 + 스킬 이름·설명 → VLM selector → 스킬 이름 출력 → 선택된 절차 로드
```

## Why

세 VLM과 두 embodied skill library의 평균 선택 정확도는 43%였다. 같은 오선택이라도 과제가 요구하는 행동을 파악하는 단계에서 생겼을 수도 있고, 과제 관련 정보가 남아 있는 상태에서 후보 metadata를 해석하거나 비교하는 단계에서 생겼을 수도 있다. 초록의 집계 수치만으로 두 원인의 비중을 산정할 수 없다.

## 핵심 특징

1. **Linear probing.** 이름 출력 직전 hidden state를 입력받은 별도 linear probe가 64~86%의 과제에서 정답을 판별했다. probe 정확도는 내부 표현에서 정답을 읽을 수 있는지를 측정한다. selector가 해당 정보를 사용했는지를 보려면 출력에 미친 영향을 확인해야 한다.
2. **Contrastive activation steering.** 연구에서 사용한 hidden state 개입은 선택 정확도를 평균 1.6%p 높였다. 이 변화량은 해당 개입의 평균 효과다.
3. **라이브러리 개입.** 과제와 모델을 고정하고 정답이 될 수 없는 후보를 제거하자 선택 정확도가 13~24%p 올랐다. 정답 항목과 유사 후보의 이름만 교환했을 때는 정답 설명이 붙은 항목보다 정답 이름이 붙은 항목을 더 자주 골랐다.
4. **Supervision.** Token-level 또는 representation-level supervision 후 대부분의 설정에서 선택이 개선됐고, instruction-level probe 정확도는 대체로 안정적이었다. Qwen3-VL-8B에서는 학습 후 설명 사용이 늘었으며, EB-ALF에서 특히 뚜렷했다. 이름에 대한 민감도도 관찰됐다. probe 점수가 비슷해도 내부 표현의 다른 특성은 달라질 수 있다.

[[tech/ai/embodied-skill-selection/README|학습 경로로 돌아가기]]

## Sources

- [From Internal Evidence to Behavioral Commitment in Embodied Skill Selection](https://arxiv.org/abs/2612.00018)
