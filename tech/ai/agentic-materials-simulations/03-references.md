---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 논문 읽기와 근거 확인

**Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations** · arXiv:2612.47202

## 초록으로 확인할 수 있는 범위

| 주제 | 초록에 근거한 설명 | 원문에서 추가로 찾을 정보 |
|---|---|---|
| 과제 | 전자 밴드 구조와 포논 진동수 계산 | 재료 목록, 표본 수, 난도 구분 |
| 지식 제공 | Skills가 파라미터 선택을 지원 | Skill 내용, 호출 조건, 모델별 설정 |
| 실행 | 기존 workflow engine의 executable recipes 활용 | 엔진 이름, API, 실패 복구 방식 |
| 학습 | 추가 Reinforcement Learning 없이 지식과 절차 제공 | 다른 학습·검색 기법의 사용 여부 |
| 평가 | 여러 물성을 높은 정확도로 추정하며 효율 개선이 필요 | 기준값, 오차 함수, 비용 단위, 모델별 수치 |

## 결과를 인용하기 전

1. **Methods**에서 기준 계산의 조건과 Agent에 제공한 입력이 무엇인지 찾는다.
2. **Results**에서 성공한 실행만 집계했는지 확인한다. 실패 비용이 빠지면 효율이 실제보다 높게 보일 수 있다.
3. **Supplementary Material**이 있다면 재현에 필요한 Recipe와 설정 버전이 공개됐는지 확인한다.

이 목록은 후속 독해를 위한 질문이다. [[tech/ai/agentic-materials-simulations/04-learning/01-getting-started|시작하기]]의 숫자와 [[tech/ai/agentic-materials-simulations/05-projects|프로젝트]]의 실험 조건은 학습용으로 구성했으므로 논문 결과로 인용하지 않는다.

[[tech/ai/agentic-materials-simulations/README|학습 경로로 돌아가기]]

## Sources

- [Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202) — 초록 및 서지정보
