---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 전문가 분석에서 학습한 Language-model agent의 Coherent X-ray Diffraction 재구성

> **한 줄 정의**: 전문가 지도 분석에서 추출한 재사용 절차인 `skills`를 바탕으로, language-model agent가 스캔별 phase retrieval 알고리즘 조합과 재구성 후보를 선택하는 접근이다.

## Overview

Coherent X-ray diffraction imaging(CDI)은 결정 내부 strain을 나노미터 공간 분해능으로 매핑한다. 회절 강도만 측정하면 위상 정보가 빠지므로, 구조를 복원하려면 non-convex phase retrieval을 수행해야 한다. 스캔별로 알고리즘 체인을 조정하고 결과 후보를 평가하는 일이 분석의 병목이다.

ESRF ID01에서 전문가의 알고리즘 순서를 고정한 비교군은 strained scans의 약 25%를 해결했다. 저자들은 전문가 지도 분석으로 훈련한 agent가 데이터셋 전체를 재구성했다고 보고한다. `skills`만 전달받은 새 agent는 처음부터 재분석했고, 자신이 해결한 스캔에서 전문가 결과와의 일치도가 훈련된 agent에 근접했다.

- **데이터·물리** — ESRF ID01의 coherent X-ray diffraction 데이터와 결정 내부 strain.
- **계산** — Non-convex phase retrieval, 스캔별 알고리즘 체인 조정, 재구성 후보 선택.
- **AI** — 전문가 분석에서 추출한 절차의 전달과 재사용. 모델명과 `skills` 형식은 초록에 미기재.
- **실험·운영** — 전체 훈련 분석 112 GPU-hours, 새 agent의 재분석 14.6 GPU-hours. 저자들은 beamline 사용자 피드백으로 `skills`를 확장한다고 보고한다.

## Learning Path

- [ ] [[tech/ai/agentic-xray-phase-retrieval/01-overview|Overview]]에서 스캔별 의사결정이 필요한 이유를 파악한다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/02-ecosystem|Ecosystem]]에서 네 가지 실험 접근과 지표의 분모를 비교한다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/03-references|References]]에서 초록이 뒷받침하는 주장과 확인할 항목을 읽는다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/04-learning/01-getting-started|시작하기]]에서 모의 스캔의 체인 조정과 후보 채택을 기록한다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/04-learning/02-deep-dive|심화 실습]]에서 `skill`을 새 세션에 전달하고 해결률과 일치도를 집계한다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/05-projects|Projects]]에서 벤치마크, 절차 버전 관리, 피드백 검증 중 하나를 설계한다.
- [ ] [[tech/ai/agentic-xray-phase-retrieval/cheatsheet|Cheatsheet]]로 결정 기록과 결과 보고 항목을 점검한다.

## When To Use

- 스캔별 특성에 따라 분석 체인과 후보 채택 기준을 조정해야 할 때.
- 전문가의 반복 판단을 검토 가능한 절차로 남기고 새 세션에서 재사용할 때.
- 고정 체인과 적응형 절차를 같은 입력으로 비교할 때.

## When Not To Use

- 새 beamline에 바로 배포해야 하지만, 해당 데이터로 해결률과 결과 품질을 검증할 수 없을 때.
- 정해진 분석 절차로 충분하고, 스캔별 분기가 평가 목적에 필요하지 않을 때.
- GPU-hours 두 수치만으로 동일 범위의 처리 시간이나 예산을 산정해야 할 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/writing-great-skills/README|Writing Great Skills]] — 재사용 절차와 검증 가능한 완료 기준을 설계하는 관점.

## Sources

- Simonne et al., arXiv:2612.35577. https://arxiv.org/abs/2612.35577
