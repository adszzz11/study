---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner 시작하기

## Spreadsheet trace에서 첫 수정안 만들기

같은 유형의 계산 작업에서 성공·실패 trace를 모은다. 실행 ID로 원본과 요약을 연결하고 작업 목표, skill 버전, 주요 행동 순서, 처음 갈라진 지점, outcome을 기록한다. 아래는 표의 본문에 수식을 채우는 작업을 가정한 예시다.

| 실행 | 행동 순서 | 첫 분기점 | Outcome |
|---|---|---|---|
| S1 | 헤더 확인 → 본문 범위 선택 → 쓰기 → 결과 확인 | 쓰기 전 헤더 경계 확인 | 정상 |
| F1 | 범위 선택 → 쓰기 → 헤더 확인 | 헤더가 선택 범위에 포함됨 | 잘못된 범위에 쓰기 |
| F2 | 헤더 확인 → 본문 범위 선택 → 쓰기 → 결과 확인 | 수식에서 고정 참조가 누락됨 | 본문 계산값 오류 |

F1과 F2는 모두 결과가 틀렸지만 필요한 수정은 다르다. F1은 범위 선택, F2는 수식 적용에 관한 cluster 후보로 기록한다. S1과 F1에는 모두 헤더 확인이 등장하므로 확인 시점과 그 결과에 따라 범위를 다시 선택했는지 비교한다.

## Skill edit 예시

```text
적용 조건: 헤더가 있는 표의 본문에 수식을 일괄 적용할 때
행동: 쓰기 전에 선택 범위의 첫 행이 헤더 다음 데이터 행인지 확인한다.
분기: 헤더가 포함되면 본문만 다시 선택하고 확인을 반복한다.
근거: S1의 쓰기 전 확인과 F1의 쓰기 후 확인을 원본 trace에서 대조한다.
```

실습 결과로 trace 요약, cluster별 실행 ID, 수정안 한 개를 남긴다. 수정에 쓰지 않은 trace는 심화 단계에서 검토한다.

- [[tech/ai/skillrefiner-offline-skill-refinement/04-learning/02-deep-dive|Deep Dive]]
- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
