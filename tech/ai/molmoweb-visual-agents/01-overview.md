---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# MolmoWeb 2 Overview

## What

Visual Web Agent는 화면과 사용자 목표를 바탕으로 다음 브라우저 행동을 고른다. MolmoWeb 2는 이미지와 텍스트를 처리하는 Qwen3.5를 기반으로 클릭·입력·스크롤을 반복한다.

```text
사용자 목표와 현재 화면 → 행동 선택 → 브라우저 실행 → 갱신된 화면 확인
```

## Why

여러 사이트에서 옵션을 비교하는 작업에서는 조건을 한 번 놓치면 이후 탐색이 정상적으로 진행되어도 답이 틀릴 수 있다. 예를 들어 가격대를 제대로 찾았더라도 인원 조건이 다른 예약 슬롯을 가져오면 해당 후보는 실패다. Trajectory를 남기면 어느 화면에서 조건을 놓쳤는지 추적할 수 있다.

## 핵심 특징

| 구성 | 설계 | 관찰할 점 |
|---|---|---|
| Visual browser interaction | 4B·9B·27B 모델이 현재 화면을 보고 행동을 선택한다. | 페이지 상태가 바뀌면 같은 목표에서도 다음 행동이 달라진다. |
| MolmoWebMix 2 | 약 34,000개 trajectory를 구성했다. 공개 사이트 범위를 늘리고 기존 생성 에이전트가 어려워한 작업에 GLM-5.3-Flash를 사용했다. | 단일 사이트에서 익힌 기술을 새 UI나 여러 사이트를 거치는 탐색에 적용할 수 있는지 본다. |
| 두 단계 SFT | 1단계는 기본 브라우징, 2단계는 고난도 작업·multi-website workflow·refusal example을 포함한다. | 사이트를 바꾼 뒤에도 처음 조건을 유지하는지 확인한다. |
| Asynchronous RL | 일부 세션이 실행 중이어도 완료된 시도로 학습한다. | 발표의 약 3배는 동기식 대비 학습 step 속도다. 전체 학습 시간과 추론 지연은 별도로 측정한다. |
| Trajectory-level model judge | RL 피드백을 위해 한 번의 호출로 브라우징 시도 전체를 채점한다. | Online-Mind2Web 비교의 GPT-6 Luna는 benchmark 판정에 쓰였다. |
| Refusal SFT | 2단계에 4,000개 one-step refusal example을 추가했다. | 27B의 WebTailBench-Refusals는 61.9% → 95.5% → 95.5%였다. RL에서는 정상 작업의 성공을 보상했다. |

별도 평가에서 정상 요청의 과잉 거절과 여러 단계에 걸친 유해 요청의 거절을 확인한다. [[tech/ai/molmoweb-visual-agents/04-learning/02-deep-dive|심화 실습]] · [[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 기술 보고서](https://allenai.org/papers/molmoweb2)
