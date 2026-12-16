---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner Deep Dive

## 보류 trace에서 근거 확인

1. 수정안을 쓰기 전에 같은 유형의 실행 일부를 보류한다. 같은 작업의 재시도가 양쪽 표본에 걸치면 작업 단위로 묶어 분리한다.
2. 보류한 실패 trace에 같은 분기 조건이 나타나는지 확인한다. 오류가 수식 참조에서 시작됐다면 범위 확인 guardrail의 대상으로 집계하지 않는다.
3. 보류한 성공 trace에서 guardrail이 정상 경로를 지연하거나 중단시킬 조건을 찾는다. 헤더가 없는 범위까지 적용된다면 trigger를 좁힌다.

보류 trace로는 새 지침의 적용 조건과 기존 패턴의 재등장을 검토할 수 있다. 수정된 skill이 실행을 어떻게 바꿀지는 별도 평가에서 판정한다.

## 별도 평가 설계

평가 환경이 있다면 같은 작업 표본, agent 설정, 채점 기준에서 기존·수정 skill을 실행한다. 아래 항목은 spreadsheet 실습의 기록 예시다.

| 기록 | 집계 방법 |
|---|---|
| 과제 성공률 | 정확한 범위와 수식으로 완료한 작업 수 / 전체 작업 수 |
| 잘못된 쓰기율 | 대상 범위를 벗어난 쓰기가 있었던 작업 수 / 전체 작업 수 |
| 불필요한 중단율 | 수행 가능한 작업이 guardrail로 중단된 수 / 전체 작업 수 |
| Refinement token | 수정 단계에 사용한 호출 범위와 입력·출력 token 합계 |

실습에서 token 절감 배율을 계산한다면 동일한 집계 범위의 `baseline refinement tokens / candidate refinement tokens`를 사용한다. 평가 rollout의 token도 측정했다면 별도 열에 기록한다.

- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
