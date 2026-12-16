---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner Ecosystem

## 개선 근거를 수집하는 방식

| 접근 | 개선에 쓰는 정보 | 적합한 상황 | 비교 시 확인할 점 |
|---|---|---|---|
| SkillRefiner | 기존 skill, historical traces, observed outcomes | 운영 기록이 쌓이고 과거 환경 재현이 어려울 때 | 드문 실패의 포함 여부, outcome 판정의 일관성 |
| Rollout 기반 skill refinement | 후보 skill로 새로 생성한 실행과 결과 | 같은 조건에서 후보별 실행과 채점이 가능할 때 | 실행·채점 비용, 운영 조건 재현 가능성 |

## 초기 skill의 작성 주체

| 초기 skill | 비교에서의 역할 | 초록에서 확인하기 어려운 항목 |
|---|---|---|
| LLM-authored skill | LLM이 작성한 절차에서 refinement 전후 비교 | 초기 작성 방식, 과제별 개선 폭 |
| Human-authored skill | 사람이 작성한 절차에서 refinement 전후 비교 | 초기 품질, 과제별 개선 폭 |

저자들은 두 종류의 초기 skill에서 개선을 보고했다. 어떤 경쟁 방법과 비교했는지, 1.4–42배의 token 절감 배율이 각각 어떤 설정에서 나왔는지는 제공된 초록 자료에서 확인할 수 없다. 비용을 비교할 때는 refinement 단계에 집계한 호출과 token 범위를 맞춰야 한다.

- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
