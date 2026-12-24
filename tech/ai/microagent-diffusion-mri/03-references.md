---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# MicroAgent 실험별 근거와 원문 확인 목록

## 초록에서 보고한 결과

아래 표는 제공된 dossier의 초록 요약을 기준으로 작성했다. 결과의 단위가 다른 행은 각각 독립적으로 읽는다.

| 데이터 또는 실험 | 보고된 결과 | 해석의 경계 |
|---|---|---|
| 이질적인 고가속 획득 조건 4개 | 기존 피팅과 비교 대상 Self-supervised 방법보다 DTI 지표 오차가 낮았다 | 조건별 절대 오차와 편차는 미확인 |
| 고가속 CHCP | 평가한 모든 NODDI 파라미터에서 오차가 줄었다 | 개별 파라미터의 개선 폭은 미확인 |
| Tumor Dataset, 5배 가속 | 종양 주변 백질 경로 복원이 정성적으로 개선됐다 | 임상 결과와 정량적 효과 크기는 판단할 수 없음 |
| 대표 Configuration Search | ICRL의 탐색 효율이 가장 높았다 | 비교 알고리즘, 예산, 소요 시간은 미확인 |
| Multi-resolution Phantom | Skill-free Agent 대비 DTI 지표 오차가 70% 넘게 감소했다 | 해당 Phantom과 대조군에 한정 |
| 같은 Phantom의 해상도 변화 | 학습된 Skill이 해상도에 따라 다른 구성을 생성했다 | 각 설계 축이 어떻게 바뀌었는지는 미확인 |

## 원문을 확보하면 확인할 항목

- [ ] **획득 조건** — 샘플링 방향 수, b-value, 공간 해상도, 가속 배율을 조건별로 기록한다.
- [ ] **평가 기준** — 참조 파라미터 생성법, 오차 함수, 복셀과 피험자에 대한 집계 순서를 확인한다.
- [ ] **탐색 과정** — 물리 제약식, Loss, Reward 항목과 결합 규칙, 탐색 종료 조건을 찾는다.
- [ ] **전이 검증** — Skill 구성에 쓰인 데이터와 평가 데이터의 분리 단위, Skill 저장·검색·갱신 방식을 확인한다.
- [ ] **재현성** — 공식 구현, 의존성, 실행 예산, 반복 횟수와 분산을 기록한다.

[[tech/ai/microagent-diffusion-mri/04-learning/01-getting-started|상대 오차 계산 연습]]에서 Phantom 결과의 분모를 확인할 수 있다.

## Sources

- [MicroAgent: Agentic Learning for Microstructure Quantification from Diffusion MRI](https://arxiv.org/abs/2612.36086) · 제공된 초록 요약 기준
