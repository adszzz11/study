---
date: 2026-12-05
tags: [tech]
type: tech-tool-study
status: draft
---

# SKILLTIDE — 운영 실행 기록을 활용한 ML 플랫폼 에이전트의 Skill 진화

> **한 줄 정의**: SKILLTIDE는 운영 실행 기록에서 작업의 완료 여부를 판정하고, 결함 원인에 맞춰 Skill을 국소 수정한 뒤, 지속 평가와 배포 후 검증으로 개선을 이어가는 LLM 에이전트 운영 체계다.

## Overview

Tencent의 엔터프라이즈 ML 플랫폼 에이전트는 학습·평가·배포를 자동화한다. 도구와 리소스가 바뀌면 재사용 절차를 담은 Skill도 함께 바뀌어야 한다. SKILLTIDE는 멀티턴 세션에서 사용자가 기대한 결과를 복원하고, 그 결과가 실제로 발생했는지 실행 기록으로 확인한다. 확인된 결함을 원인에 따라 수정하고, 과거 정상 동작과 배포 후 결과를 점검한다.

초록은 월간 활성 사용자 1,277명과 30개 팀을 대상으로 한 6개월 배포에서 최근 3개월간 Skill 관련 결함이 있는 작업 비율이 15.29%에서 3.05%로 감소했다고 보고한다.

## Learning Path

- [ ] [[tech/ai/skilltide-skill-evolution/01-overview|Overview]]에서 작업 경계, 완료 증거, 원인 귀속의 관계를 이해한다.
- [ ] [[tech/ai/skilltide-skill-evolution/02-ecosystem|Ecosystem]]에서 수동 수리, 고정 평가, replay, simulation의 적용 조건을 비교한다.
- [ ] [[tech/ai/skilltide-skill-evolution/03-references|References]]에서 운영 수치와 해석 범위를 확인한다.
- [ ] [[tech/ai/skilltide-skill-evolution/04-learning/01-getting-started|시작하기]]에서 멀티턴 세션을 작업 사례로 복원한다.
- [ ] [[tech/ai/skilltide-skill-evolution/04-learning/02-deep-dive|심화 실습]]에서 국소 수정과 회귀 평가를 설계한다.
- [ ] [[tech/ai/skilltide-skill-evolution/05-projects|Projects]]에서 적용 프로젝트와 검증 기준을 정한다.
- [ ] [[tech/ai/skilltide-skill-evolution/cheatsheet|Cheatsheet]]로 사례를 검토하고 평가 방식을 선택한다.

## When To Use

- 동일한 조회·학습·배포 절차를 여러 팀이 반복 사용하고, 도구와 리소스의 변경이 잦다.
- 세션과 도구 실행을 연결할 수 있고, 제출 ID나 평가 결과처럼 요청한 결과를 확인할 증거가 남는다.
- 조회는 현재 리소스에서 검증하고, 상태 변경 작업은 부작용 없이 반복 평가해야 한다.

## When Not To Use

- 대화와 실행을 연결할 식별자가 없어 작업 결과를 판정하기 어렵다. 이 경우 기록 수집과 연결부터 정비한다.
- 일회성 작업이거나 사례 수가 적어 도메인 전문가의 개별 검토로 수리할 수 있다.
- 새 동작에 대한 실행 이력이 부족하고 실제 상태 변경의 검증이 필수다. 별도의 검증 환경에서 결과를 확인해야 한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/writing-great-skills/README|Writing Great Skills]] · 반복 절차와 확인 가능한 완료 기준을 Skill에 작성하는 방법.

## Sources

- SKILLTIDE, arXiv 초록 · https://arxiv.org/abs/2612.04441
