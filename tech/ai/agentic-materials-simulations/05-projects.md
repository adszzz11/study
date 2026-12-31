---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects — Skills와 Recipes의 효과 분리하기

## 프로젝트 1 · 계산 의존성 지도

한 재료의 포논 진동수 계산을 예로 들어 아래 흐름을 채운다. 실제 논문의 Recipe를 복원한 절차가 아닌 설계 연습이다.

```text
구조 검증 → 계산 설정 선택 → 진동수 계산 → 모드 대응 → 오차 평가
```

- [ ] 각 단계에 필요한 입력, 생성할 출력, 실패 시 중단 조건을 한 줄씩 적는다.
- [ ] 설정을 바꾸면 어떤 결과를 폐기하고 어느 단계부터 다시 계산할지 표시한다.
- [ ] 기준값과 단위가 다른 출력이 들어오는 사례를 넣어 채점 전에 걸러지는지 확인한다.

**완료 기준**은 다른 사람이 지도를 보고 설정 선택의 근거와 결과를 다시 사용할 조건을 설명할 수 있는 것이다.

## 프로젝트 2 · 2×2 비교 실험

같은 모델과 simulator, 입력 구조, 기준값, 예산을 유지한다. 모든 조건에서 기본 계산 도구를 제공하고 전문 Skill과 사전 작성 Recipe의 제공 여부만 바꾼다.

| 조건 | Skill | Recipe | 비교 목적 |
|---|---|---|---|
| A | 없음 | 없음 | 범용 Agent의 기준 성능 |
| B | 있음 | 없음 | A와 비교해 설정 판단의 변화 확인 |
| C | 없음 | 있음 | A와 비교해 단계 누락과 재시도 변화 확인 |
| D | 있음 | 있음 | B 및 C와 비교해 결합 효과 확인 |

먼저 소규모 가상 로그로 집계를 검증한다. 실제 실험에서는 과제별 반복 횟수와 중단 기준을 사전에 정하고 routine과 advanced 결과를 나눠 보고한다.

```csv
task_id,condition,repeat,property,status,error,unit,core_hours,wall_seconds,retries
demo01,B,1,phonon,pass,0.02,THz,4,1800,1
demo01,C,1,phonon,timeout,,THz,6,2700,2
```

**제출물**은 조건별 통과율, 통과 1건당 비용, 실패 원인을 담은 표다. timeout의 오차는 결측으로 두고 비용은 포함한다. B와 A의 차이가 D와 C에서도 나타나는지 살펴보면 Recipe 유무에 따라 Skill의 효과가 달라지는지 검토할 수 있다.

[[tech/ai/agentic-materials-simulations/README|학습 경로로 돌아가기]]

## Sources

- [Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202) — 초록 및 서지정보
