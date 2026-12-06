---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 | 모델 출력 | 비교에서 확인할 점 |
|---|---|---|
| 학습 집합 중앙값 baseline | 모든 환자에게 같은 연속값 | MAE에서 영상 정보가 기여하는 정도 |
| 추출 특징 + 전통적 회귀 | qCT·radiomics 등의 특징을 입력으로 하는 연속값 | 사전 정의 특징으로 얻는 성능 |
| CT encoder + regression head | 직접 예측한 연속값 | 수치 편차를 MAE·MSE 같은 손실에 직접 반영하는 방식 |
| CT encoder + 구간 분류 head | 구간 확률 또는 대표값 | 구간 폭과 대표값이 복원 오차에 미치는 영향 |
| CT encoder + LM decoder | 조건부 수치 토큰열 | 수치 오차, 파싱 실패율, 출력 정밀도, 추론 시간 |

## 비교 순서

1. 같은 환자 분할, 검사 연결 규칙, 목표값 및 평가 조건을 고정한다. 전처리의 데이터 의존 파라미터는 학습 집합에서 적합한다.
2. 같은 고정 encoder의 표현에 각 출력부를 붙인다. 구간 분류와 구간 토큰 생성에는 동일한 경계와 대표값을 사용한다.
3. 별도로 End-to-End 조건에서 전체 모델을 학습한다. 초기화, 학습 예산, 탐색 범위와 validation 기반 선택 기준을 기록한다.
4. 모델마다 전체 건수와 유효 건수를 포함해 보고한다. 유효 사례의 선택 효과는 공통 유효 환자에서의 paired 비교로 함께 확인한다.

실험 설계와 지표 계산은 [[tech/ai/ct-lung-function-regression/04-learning/02-deep-dive|Deep Dive]]에 정리했다.

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

[[tech/ai/ct-lung-function-regression/README|학습 경로로 돌아가기]]
