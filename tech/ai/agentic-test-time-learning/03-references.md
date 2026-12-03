---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# 논문과 평가 결과 읽기

[[tech/ai/agentic-test-time-learning/README|학습 경로로 돌아가기]]

## 논문

Rui Zou, Yutao Zhu, Mengqi Wei, Ji-Rong Wen. *From Self-Correction to Self-Evolution: Agentic Test-Time Learning for Mathematical Reasoning*. 2026년 12월 2일 제출. [arXiv:2612.03069](https://arxiv.org/abs/2612.03069)

## 초록에서 확인한 결과

| 항목 | 저자 보고 |
|---|---|
| 평가 구성 | 4개 LLM과 5개 공개 수학 데이터셋을 사용한 same-pool 평가 |
| Skill 보조 초기 답변 | 비교한 RSI baseline보다 높은 평균 ACC |
| 추가 교정 후 최종 답변 | 비교 baseline 중 최고 평균 ACC보다 14.3%p 높은 평균 ACC |

## 본문에서 확인할 항목

- **집계와 편차** — 모델·데이터셋별 초기·최종 ACC, 평균 산출 방식, baseline 이름과 설정.
- **구성 요소별 기여** — 14.3%p는 SC2SE 최종 답변과 최고 비교 baseline의 차이다. 추가 교정만의 효과는 초기·최종 성적이 필요하며, skill 축적과 role calibration의 효과는 구성 요소별 비교가 필요하다.
- **재사용 범위와 비용** — same-pool의 문제 순서, skill의 재사용 범위, 조건별 호출 횟수와 토큰량.

## Sources

- [SC2SE 논문 초록 및 본문 링크](https://arxiv.org/abs/2612.03069)
