---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 기술스택 요약

- 입력은 환자별 CT 정보, 지도 신호는 같은 환자의 폐 기능 측정값이다.
- 실습 모델은 CT encoder, projection layer, 조건부 LM decoder를 사용한다.
- 출력은 고정 소수점 토큰이나 구간 토큰으로 생성하며 지표의 원 단위로 복원한다.
- 동일 환자 분할에서 regression head와 MAE, RMSE, 파싱 실패율을 비교한다.
- 공개 논문의 실험 입력은 qCT·radiomics 특징이다. [MICCAI 공개 초록](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

## 실험 전후 체크리스트

- [ ] 목표 지표·단위·검사 간격·반복 검사 선택 기준을 기록했다.
- [ ] 환자별 영상과 검사값이 한 분할에 속하며 학습 중앙값으로 baseline을 만들었다.
- [ ] 소수점 반올림·경계값·잘못된 출력·구간 복원을 점검했다.
- [ ] 자유·제약 Decoding의 유효 건수와 전체 평가 건수를 기록했다.
- [ ] 원 단위 MAE·RMSE, 환자 수준 오차 차이, 추론 시간을 함께 확인했다.

```text
residual = prediction - target
MAE = mean(abs(residual))
RMSE = sqrt(mean(residual^2))
parse_failure_rate = failed / evaluated
```

## Sources

- GPT-DBR 논문 서지 및 초록. [MICCAI 2026 EMERGE Workshop](https://papers.miccai.org/miccai-2026-sat/EMERGE_027.html)

[[tech/ai/ct-lung-function-regression/README|학습 경로로 돌아가기]]
