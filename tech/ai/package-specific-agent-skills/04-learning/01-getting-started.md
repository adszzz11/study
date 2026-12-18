---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 1. 성공 판정부터 작성하기

익숙한 package의 버전을 고정하고 작은 입력과 기대 결과를 준비한다. 각 task의 성공은 **실행 완료**와 **산출물 검증**을 모두 통과했을 때 기록한다. 예를 들어 CSV 처리 package로 다음 과제를 만들 수 있다.

| Task | 실행 확인 | 결과 확인 |
|---|---|---|
| 설치 및 import | 새 환경에서 설치와 import가 완료된다. | 로드된 package 버전이 지정한 버전과 일치한다. |
| 대표 API 호출 | fixture를 읽고 그룹 집계를 실행한다. | 그룹 키와 합계가 기대 표와 일치한다. |
| 입력 형식 처리 | 빈 값이 있는 CSV를 파싱한다. | 행 수, column type, 결측값이 명세와 일치한다. |
| 결과 해석 | 집계 결과에서 최댓값을 가진 그룹을 찾는다. | 답에 그룹 이름과 해당 값이 함께 들어 있다. |

Task를 수정용, validation용, held-out test용으로 구분한다. 같은 fixture에서 값만 조금 바꾼 task가 여러 묶음에 걸쳐 있으면 일반화 평가가 쉬워질 수 있으므로, test에는 별도의 입력과 workflow 변형을 넣는다.

## 2. Baseline 실행하기

1. 수정용 task를 대상으로 no-skill 조건과 codebase에서 단일 prompt로 만든 초기 skill 조건을 실행한다.
2. 두 조건에 같은 task, 모델, package 버전, 실행 예산을 적용한다. 각 run은 독립 세션에서 시작한다.
3. 완료 판정에 따른 성공 여부와 agent trace의 skill 로드 이벤트를 기록한다. 로드 이벤트를 관측할 수 없는 run은 미로드와 구분한다.

다음은 run 기록 형식 예시다. 각 줄에 run 하나를 기록한다.

```csv
run_id,task_id,split,package_version,agent_model,skill_version,skill_loaded,success,cost_usd
run-001,csv-parse,development,1.2.0,model-a,none,na,false,0.10
run-002,csv-parse,development,1.2.0,model-a,draft-v1,true,true,0.11
```

`skill_loaded`는 skill이 제공되지 않으면 `na`, 관측할 수 없으면 `unknown`으로 기록한다. 실패한 run에도 비용과 첫 실패 원인을 남긴다.

[[tech/ai/package-specific-agent-skills/04-learning/02-deep-dive|심화]] · [[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
