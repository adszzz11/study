---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner Projects

아래 프로젝트는 과거 기록에서 수정 후보를 만든 뒤, 별도 표본에서 효과를 확인하는 실습이다.

| 프로젝트 | 비교할 실행 | Skill edit 후보 | 별도 평가 지표 |
|---|---|---|---|
| Spreadsheet agent의 쓰기 전 검증 | 헤더·인접 열에 잘못 쓴 실행과 정상 수정 실행 | 일괄 쓰기 전에 표 경계와 대상 범위를 대조하고 불일치하면 범위 재선택 | 잘못된 쓰기율, 불필요한 중단율 |
| Mathematical reasoning agent의 중간 검산 | 잘못된 중간값이 후속 단계로 전파된 실행과 정상 풀이 | 이후 단계가 의존하는 중간값을 확정하기 전에 원식에 대입 | 최종 정답률, 검산에 추가된 실행 token |
| Pull-request review agent의 근거 확인 | 변경 맥락을 놓친 지적과 검토자가 유효하다고 판정한 지적 | 변경된 동작을 지적하기 전에 관련 호출부와 테스트 맥락을 확인 | 유효한 지적 수, 잘못된 지적 수 |

각 프로젝트에서 초기 skill 버전, 익명화한 trace ID, outcome 판정 기준, 수정 전후 지침, 평가 표를 남긴다. PR review 실습에서는 검토자 판정과 모델의 자체 판단을 각각 기록한다.

- [[tech/ai/skillrefiner-offline-skill-refinement/04-learning/02-deep-dive|평가 설계]]
- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
