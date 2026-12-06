---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 딥러닝 모델의 End-to-End 학습

> **한 줄 정의**: End-to-End 학습은 최종 과제의 오차를 줄이도록, 원래 입력에서 최종 출력까지 이어지는 모델의 학습 가능한 구성 요소를 함께 최적화하는 방식이다.

## Overview

특징 추출부와 예측부를 따로 학습하면, 중간 단계에서 최종 예측에 필요한 정보가 사라질 수 있다. End-to-End 학습에서는 최종 loss의 gradient가 두 구성 요소에 전달되어 특징 추출부도 최종 과제에 맞춰 조정된다. 성능 개선 여부는 동일 조건의 baseline과 검증 데이터로 판단한다.

Aiffel AI Research Advanced Bootcamp 소개 영상은 00:32에 이 주제를 커리큘럼으로 제시하며 CT 기반 폐 기능 추정 연구 GPT-DBR을 보여준다. 아래 학습 경로는 이 과제를 개념 설명에 활용하고, 별도의 작은 이미지 실습으로 gradient와 파라미터 변화를 확인한다.

## Learning Path

- [ ] [[tech/ai/end-to-end-learning/01-overview|Overview]]에서 최종 loss와 gradient 경로를 이해한다.
- [ ] [[tech/ai/end-to-end-learning/02-ecosystem|Ecosystem]]에서 공동 학습, freeze, 단계별 학습을 비교한다.
- [ ] [[tech/ai/end-to-end-learning/03-references|References]]에서 영상의 근거와 PyTorch 보충 자료를 확인한다.
- [ ] [[tech/ai/end-to-end-learning/04-learning/01-getting-started|시작하기]]에서 한 번의 업데이트로 파라미터 변화를 확인한다.
- [ ] [[tech/ai/end-to-end-learning/04-learning/02-deep-dive|심화 실습]]에서 학습 조건을 통제하고 검증 성능을 비교한다.
- [ ] [[tech/ai/end-to-end-learning/05-projects|Projects]]에서 회귀와 검색 과제의 평가를 설계한다.
- [ ] [[tech/ai/end-to-end-learning/cheatsheet|Cheatsheet]]로 학습 설정과 실험 기록을 점검한다.

## When To Use

- 최종 과제의 정답과 loss를 정의할 수 있고, 그 목표에 맞춰 특징 표현을 조정할 여지가 있을 때
- 사전학습 모델의 표현을 새 과제에 적응시키는 효과를 고정 특징 추출기와 비교할 때

## When Not To Use

- 최종 정답을 충분히 확보하기 어렵거나 검증 분할에서 성능을 안정적으로 추정하기 어려울 때는 고정 특징 추출기부터 평가한다.
- 중간 단계마다 독립적인 품질 기준이나 교체 요구가 있다면 단계별 학습을 비교한다.
- 공동 학습의 메모리와 시간 비용에 비해 검증 지표 개선이 작다면 간단한 방식을 유지한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/llm-file-generation/README|.llm 파일들의 생성원리]]에서 PyTorch `state_dict`와 checkpoint 형식을 살펴볼 수 있다.

## Sources

- Aiffel AI Research Advanced Bootcamp 소개 영상 00:32에 관한 제공 요약. 원본 URL은 제공 자료에 없다.
- PyTorch의 Autograd mechanics. Gradient 계산과 `requires_grad`의 동작을 설명한다. <https://docs.pytorch.org/docs/stable/notes/autograd.html>
- PyTorch의 Transfer Learning for Computer Vision Tutorial. 전체 fine-tuning과 고정 특징 추출기를 비교한다. <https://docs.pytorch.org/tutorials/beginner/transfer_learning_tutorial.html>
