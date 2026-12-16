---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner — Historical Agent Traces 기반 Offline Skill Refinement

> **한 줄 정의**: SkillRefiner는 배포된 agent의 실행 기록과 관측 결과에서 반복되는 성공·실패 패턴을 찾아, 새로운 rollout을 생성하지 않고 기존 skill의 절차적 지침을 개선하는 방법이다.

## Overview

배포된 skill과 historical execution traces, observed outcomes를 입력으로 사용한다. 긴 trajectory를 요약하고 반복 행동과 failure mode를 clustering한 뒤, 성공 사례의 절차를 강화하고 실패 사례에서 도출한 guardrail을 supporting evidence와 대조한다.

저자들은 spreadsheet manipulation, mathematical reasoning, production pull-request review에서 LLM-authored skill과 human-authored skill의 개선을 보고했다. 경쟁 방법 대비 보고된 1.4–42배는 **refinement 단계의 token 절감 배율**이다. 과제별 성능 변화량과 token 집계 범위는 제공된 초록 자료에서 확인할 수 없다.

## Learning Path

- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/01-overview|Overview]] — 입력과 refinement 흐름 이해
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/02-ecosystem|Ecosystem]] — rollout 기반 접근과 비교
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/03-references|References]] — 초록의 주장과 확인할 세부 사항 정리
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/04-learning/01-getting-started|시작하기]] — 예제 trace를 묶고 첫 skill edit 작성
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/04-learning/02-deep-dive|Deep Dive]] — 보류 trace와 별도 평가로 수정안 검토
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/05-projects|Projects]] — 세 도메인에 적용할 미니 프로젝트 설계
- [ ] [[tech/ai/skillrefiner-offline-skill-refinement/cheatsheet|Cheatsheet]] — 입력·수정·평가 체크리스트

## When To Use

- 동일 skill의 반복 작업에서 실행 기록과 관측 결과를 실행 단위로 연결할 수 있을 때
- 운영 환경을 재현하기 어렵거나 결과 판정이 배포 후에 들어올 때
- 반복되는 실패에서 수정할 절차와 적용 조건을 좁히고 싶을 때

## When Not To Use

- trace와 outcome을 연결할 수 없거나 관심 실패 유형의 표본이 너무 적을 때
- 배포 조건이 크게 바뀌어 과거 실행의 분기 조건을 현재에 적용하기 어려울 때
- 수정한 skill의 효과를 입증해야 하는데 별도 평가 수단이 없을 때는 증거 검토와 수정 후보 작성까지만 진행한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/writing-great-skills/README|Writing Great Skills]] — 분기와 완료 기준을 skill 지침에 표현하는 방법

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
