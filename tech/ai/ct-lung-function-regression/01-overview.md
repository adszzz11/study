---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

CT 기반 회귀는 환자의 CT 정보에서 연속형 폐 기능 측정값을 예측하는 문제다. 수치 Decoding을 사용하면 decoder가 `2.40` 같은 표현을 생성하고, parser가 이를 목표 지표의 단위로 복원한다. 공개 초록의 GPT-DBR은 구조화된 qCT·radiomics 특징을 사용했다. [MICCAI 공개 초록](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

## Why

같은 영상 정보가 주어졌을 때 토큰 생성 방식이 직접 회귀와 비교해 예측 오차와 실패 양상을 어떻게 바꾸는지 확인할 수 있다. 같은 환자의 CT와 검사값을 연결하더라도 검사 간격, 촬영 조건, 반복 검사 선택 규칙에 따라 학습 쌍이 달라진다. 출력부 비교 전에 이 조건을 고정한다.

## 실습용 참조 아키텍처

| 단계 | 가능한 설계 | 점검할 항목 |
|---|---|---|
| CT 전처리 | 방향, spacing, intensity 범위를 일관되게 처리 | 전처리 기록, 반복 촬영과 슬라이스의 분할 경계 |
| CT encoder | 2D 슬라이스 특징 집계 또는 3D 볼륨 처리 | 전달되는 공간 정보와 메모리 요구량 |
| 조건 연결 | projection layer로 영상 특징을 decoder 입력에 맞춤 | 특징 압축 정도, encoder 고정·공동 학습 여부 |
| 수치 Decoding | 고정 소수점 또는 구간 ID 생성 | 정밀도, 구간 경계, 대표값 |
| 수치 복원 | 형식과 범위를 확인한 후 원 단위로 변환 | 파싱 성공률, 실패 건수, 수치 오차 |

## 특징

- 참값 `2.40`에 대한 `2.41`과 `2.90`의 절대오차는 각각 `0.01`과 `0.50`이다. Token-level cross-entropy는 정답 토큰에 부여한 확률을 학습한다. 두 출력의 수치적 거리는 환자 수준 MAE·RMSE로 확인한다.
- Constrained decoding은 허용된 소수점 표현 또는 구간 ID만 생성하도록 제한한다. 형식의 효과는 유효율로, 예측의 효과는 복원값 오차로 측정한다.
- 구간 ID를 대표값으로 복원하면 정답 ID를 생성한 경우에도 양자화 오차가 생길 수 있다.

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

[[tech/ai/ct-lung-function-regression/README|학습 경로로 돌아가기]]
