---
date: 2026-12-31
tags: [tech]
type: tech-tool-study
status: draft
---

# Multi-Agent Routing Cheatsheet

```text
N개 등록 → K개 검색 → M개 재정렬 결과 → 1개 선택
1 ≤ M ≤ K ≤ N
```

## 첫 실패 지점 찾기

| 관찰 | 먼저 확인할 것 | 다음 실험 |
|---|---|---|
| 정답이 Top-K에 없음 | 설명 누락, 색인 버전 | 설명 갱신 후 같은 K로 비교 |
| Top-K에는 있지만 Top-M에 없음 | 정답 순위와 경쟁 후보의 기능 | M 고정 후 재정렬 전후 비교 |
| Top-M에 있는데 오선택 | 기능 경계와 정답 위치 | 후보 순서를 바꿔 반복 |
| 목록 밖 ID 반환 | 출력 Schema와 ID 검증 | 실행 차단 후 허용 ID 검사 |
| 정확도는 높지만 느림 | 검색·재정렬·LLM 구간별 시간 | K와 M을 하나씩 줄여 측정 |
| 적합한 Agent가 없음 | 지원 범위와 요청의 모호성 | 보류 또는 추가 질문 경로 평가 |

## 지표를 읽는 법

- **Recall@K** = 검색 결과에 정답이 있는 요청 수 / 전체 요청 수
- **조건부 재정렬 통과율** = Top-M에 정답이 있는 요청 수 / Top-K에 정답이 있는 요청 수
- **Routing Accuracy** = 최종 정답 수 / 전체 요청 수
- **p95**는 전체 경로의 요청별 소요 시간 분포에서 구한다.

단일 정답과 재검색 없는 구조에서는 최종 Accuracy ≤ Recall@M ≤ Recall@K다. 반대 결과가 나오면 우선 분모와 후보 로그를 대조한다.

## 숫자 인용 전 확인

1,200+와 9,700+는 각각 내부·공개 평가의 Agent 규모다. 10%는 초록에 제시된 Opus 모델 대비 비용 비율이다. [[tech/ai/multi-agent-routing/03-references|근거 범위]]와 [[tech/ai/multi-agent-routing/README|학습 경로]]를 함께 확인한다.

## Sources

- [Zhang, Nguyen, Bhargava (2026) · arXiv 초록](https://arxiv.org/abs/2612.45484)
