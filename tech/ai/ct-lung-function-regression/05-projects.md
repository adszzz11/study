---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 구현 범위 | 산출물 |
|---|---|---|
| 수치 Decoding 비교 | 같은 CT encoder와 환자 분할에서 regression head와 토큰 decoder를 비교 | 환자별 예측, MAE·RMSE, 실패율, paired 절대오차 차이와 구간 추정 |
| 출력 표현과 제약 | 소수 자릿수와 구간 폭별 정답 왕복 오차 측정. 같은 모델에서 자유·제약 Decoding 비교 | 설정별 복원 오차, 유효율, 환자당 추론 시간 |
| 촬영과 검사 간격별 오차 | 확보한 메타데이터로 촬영 조건, 검사 간격, 참값 범위별 집계 | 하위 집단별 표본 수, 잔차 분포, 큰 오차·출력 실패 사례 검토표 |

## 완료 기준

- 실험 설정, 데이터 분할, 환자별 결과가 재현 가능한 형태로 보존된다. 공개 vault에는 합성 데이터 예제와 집계 결과를 사용한다.
- 각 결과 표에서 전체 건수, 유효 건수, 지표 단위를 확인할 수 있다.
- 임상 적용 가능성 검토에서는 사용 목적과 허용 오차를 먼저 정의하고 별도 환자 집단에서 성능 및 실패 양상을 평가한다.

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

[[tech/ai/ct-lung-function-regression/README|학습 경로로 돌아가기]]
