---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Visualize — AI Agent 기반 인터랙티브 3D·2D 학습 콘텐츠 생성 도구

> **한 줄 정의**: Visualize는 자연어 질문을 시뮬레이션 모델, 인터랙티브 3D·2D 시각화, 음성 해설, 실시간 수치 및 학습 과제가 포함된 독립형 HTML 콘텐츠로 변환하는 오픈소스 Agent Skill이다.

## Overview

용량이 3인 캐시에 A, B, C를 넣고 A를 다시 읽었다. 다음에 D를 넣으면 어느 항목이 사라질까?

Visualize로 이 질문을 다루면 학습자는 D를 넣기 직전에 실행을 멈추고 퇴출 대상을 예측할 수 있다. A를 다시 읽는 단계를 생략하고 재생하면 답이 B에서 A로 바뀐다. 두 실행을 비교하면 LRU가 **마지막 접근 시점**을 기준으로 삼는다는 사실이 눈에 보인다.

물리 장비는 3D 단면, 알고리즘은 2D 상태 전이로 살펴본다. Coding Agent가 모델과 테스트를 작성하고 장면과 해설을 HTML로 묶는다. 완성된 파일은 로컬에서 열거나 정적 웹 호스팅으로 공유할 수 있다.

## Learning Path

- [ ] [[tech/ai/visualize-agent-skill/01-overview|Overview]]에서 주제별로 관찰할 변수를 고른다.
- [ ] [[tech/ai/visualize-agent-skill/02-ecosystem|생태계 비교]]에서 학습 목적에 맞는 도구를 선택한다.
- [ ] [[tech/ai/visualize-agent-skill/04-learning/01-getting-started|시작하기]]를 따라 첫 LRU 수업을 검증한다.
- [ ] [[tech/ai/visualize-agent-skill/04-learning/02-deep-dive|심화 학습]]에서 모델과 화면이 같은 상태를 쓰는지 추적한다.
- [ ] [[tech/ai/visualize-agent-skill/05-projects|실습 프로젝트]]에서 예측을 뒤집는 입력을 설계한다.
- [ ] [[tech/ai/visualize-agent-skill/03-references|References]]에서 모델의 가정과 근거를 확인한다.
- [ ] [[tech/ai/visualize-agent-skill/cheatsheet|Cheatsheet]]로 배포 전 검사를 반복한다.

## When To Use

- 같은 입력에서 조건 하나만 바꿔 결과를 비교하는 수업
- 장비 내부를 회전해 보거나 병렬 작업의 대기 원인을 따라가는 설명
- 수업 후에도 학습자가 오프라인에서 다시 실험할 수 있어야 하는 워크숍

## When Not To Use

- 고정된 구성도 한 장으로 설명이 끝나는 경우
- 안전 설계나 운전 판단에 검증된 실측값이 필요한 경우
- 작은 모바일 화면에서만 수강해야 하고 별도 조작 테스트가 어려운 경우

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills 생태계]]

## Sources

- https://aaryan1524.github.io/Visualize/
- https://github.com/Aaryan1524/Visualize
