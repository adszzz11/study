---
date: 2026-12-31
tags: [tech]
type: tech-tool-study
status: draft
---

# 논문 읽기와 근거 범위

**Yue Zhang, Nhan Nguyen, Radhika Bhargava**. *How Many Agents Can an LLM Route Over? Accuracy, Latency, and Cost in a Production Multi-Agent Routing System*. arXiv:2612.45484, 2026-12-28 제출.

## 초록에서 확인한 결과

| 평가 맥락 | 보고 내용 | 해석할 때 주의할 점 |
|---|---|---|
| 내부 데이터 | AWS Support 운영 트래픽에서 구성, Sub-agent 1,200개 이상 | 요청 건수와 구별한다. |
| 모델 비교 | 3단계 구성으로 Haiku 4.5의 Routing 성능을 Opus 4.8 수준으로 높임 | 모든 작업에서 두 모델의 능력이 같다고 일반화할 수 없다. |
| 비용 비교 | Opus 모델 비용의 10% 수준 | 검색·재정렬·인프라까지 합친 총비용 절감률은 확인되지 않는다. |
| 공개 Benchmark | Sub-agent 9,700개 이상에서 Fine-tuned 모델과 유사한 성능 | 내부 데이터의 모델·비용 비교와 별개다. |

## 본문을 읽을 때 확인할 질문

- Accuracy의 정답은 단일 ID인가, 복수의 허용 가능한 ID인가?
- 후보 개수와 설명 길이를 독립적으로 바꿨는가? 후보 순서도 통제했는가?
- 지연시간에 색인 조회와 재정렬이 포함되는가? 어떤 분위수를 사용했는가?
- 모델별 수용 한계를 어떤 성능 하락 기준으로 정했는가?

이 자료는 초록 범위에서 정리했다. [[tech/ai/multi-agent-routing/04-learning/01-getting-started|실습의 점수와 JSON]] 및 [[tech/ai/multi-agent-routing/04-learning/02-deep-dive|평가식과 예시 수치]]는 학습용으로 구성했다.

## Sources

- [Zhang, Nguyen, Bhargava (2026) · arXiv 초록](https://arxiv.org/abs/2612.45484)
