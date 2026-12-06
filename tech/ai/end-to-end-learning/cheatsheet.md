---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# End-to-End 학습 Cheatsheet

| 점검 항목 | 기록할 내용 |
| --- | --- |
| 과제 | 입력, 최종 정답, 출력 형태와 단위 |
| 학습 목표 | 최종 loss와 그 loss로 업데이트할 파라미터 |
| 학습 경계 | 고정 전처리, 사전학습 가중치, freeze한 모듈 |
| Baseline | 같은 초기 가중치에서 예측부만 학습한 결과 |
| 평가 | 분할 단위, validation 지표, 학습 시간, 사례군별 오차 |

```text
forward → loss 계산 → backward → optimizer.step()
                        gradient     파라미터 갱신
```

- [ ] 업데이트 전후 파라미터를 비교해 freeze 설정이 실제로 적용되는지 확인한다.
- [ ] 회귀의 MAE와 검색의 `Hit@k`처럼 최종 출력에 맞는 지표를 선택한다.
- [ ] 훈련 loss와 검증 지표를 함께 기록하고, 공동 학습의 이득을 같은 조건의 baseline에서 측정한다.

## 기술스택 요약

- 영상의 사례는 CT 기반 폐 기능 추정과 교란 반응 기반 검색이다.
- 주요 구성은 입력 처리, 특징 추출, 과제별 출력, 최종 loss, backpropagation이다.
- 실습은 PyTorch에서 고정 특징 추출기와 공동 fine-tuning의 성능 및 학습 비용을 비교한다.
- 제공된 영상 요약에는 논문별 모델 아키텍처, 구현 프레임워크, 데이터셋, 성능 수치가 명시되지 않았다.

[[tech/ai/end-to-end-learning/README|딥러닝 모델의 End-to-End 학습]]
