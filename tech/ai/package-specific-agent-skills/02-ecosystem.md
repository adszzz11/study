---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 | Package 지식 전달 방식 | 검증 방식과 해석 |
|---|---|---|
| No-skill 실행 | 별도 package 전용 skill 없이 agent를 실행한다. | 동일 task에서 비교할 기준선을 만든다. `decoupler` 평균 성공률은 54%였다. |
| 단일 prompt로 skill 생성 | Codebase를 바탕으로 지침 초안을 한 번 생성한다. | 초기 문서의 성능을 측정한다. `decoupler`에서는 기준선 대비 성공률의 유의한 개선이 없었다. |
| 수동 작성·검토 | Maintainer가 API 사용법, 예제, 흔한 오류를 기존 package 문서에서 정리한다. | Maintainer 문서도 같은 task로 검증할 수 있다. 제공 자료에는 수동 작성 skill과의 직접 비교가 없다. |
| acumen 반복 최적화 | 실패 feedback을 반영해 skill을 고치고 validation으로 배포 후보를 고른다. | Held-out test와 다중 모델 평가를 통해 효과를 확인한다. 보고된 성능은 optimizer에 따라 달랐다. |

## 비교를 설계할 때

- 모든 조건에서 package 버전, 실행 모델, task prompt, 실행 예산, 성공 판정 기준을 고정한다.
- 단일 prompt 초안이나 maintainer 작성본을 반복 최적화의 시작점으로 쓸 수 있다. 시작점과 최종 후보를 같은 held-out task에서 평가하면 반복 수정 전후의 차이를 확인할 수 있다.
- Skill 작성 모델과 실행 모델을 각각 기록한다. 후보 간 평균 차이를 확인한 뒤 실제 배포 대상 모델별 결과를 살핀다.

[[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
