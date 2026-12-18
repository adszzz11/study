---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

acumen은 특정 package를 사용하는 coding agent의 실행 결과를 바탕으로 skill 문서를 수정하고, 별도 task에서 검증하는 framework다. 모델 파라미터는 고정하며 최적화 대상은 agent가 읽는 문서다. 선택한 문서는 package와 함께 배포할 수 있다.

## Why

- **Skill loading**은 agent가 지침을 활용할 기회가 있었는지 보여준다. 지침을 정확하게 작성했어도 agent가 로드하지 않으면 해당 run에는 반영되지 않는다.
- **Task success**는 실제 결과가 요구 사항을 충족했는지 보여준다. 자주 로드되는 지침도 입력 전제나 결과 해석처럼 실제 실패가 발생하는 지점을 다뤄야 한다.
- **Execution cost**는 실행에 드는 자원 부담을 보여준다. 성공률과 함께 기록하면 운영 시 후보 간 차이를 비교할 수 있다.

## Workflow

```text
대표 task와 성공 판정 정의
  → baseline 실행 및 실패 수집
  → 실패 feedback으로 skill 반복 수정
  → validation에서 배포 후보 선택
  → held-out test에서 성공률·로드율·run당 비용 측정
  → 선택한 skill을 package와 함께 배포
```

Wiki-style long-term memory를 반복 수정 과정에 선택적으로 사용할 수 있다. 제공 자료에는 memory만의 효과를 측정한 결과가 없다. Claude Fable 5.1과 GPT-6 Astra는 각각 skill을 생성하고 최적화하는 역할을 맡았으며, 완성된 skill은 Anthropic과 OpenAI의 총 7개 agent model에서 평가됐다.

## decoupler 평가

| 조건 | 평균 held-out task 성공률 | 평균 skill 로드율 |
|---|---:|---:|
| No skill | 54% | 해당 없음 |
| 단일 prompt로 생성한 미최적화 skill | 수치 미제공, no-skill 대비 유의한 개선 없음 | 45% |
| Claude Fable 5.1로 최적화 | 93% | 85% |
| GPT-6 Astra로 최적화 | 62% | 56% |

- Claude Fable 5.1 조건의 성공률은 no-skill 대비 **39%p**, 로드율은 미최적화 skill 대비 **40%p** 높았다. 연구진은 평가한 7개 모델 모두에서 성능이 개선됐고 run당 평균 비용이 증가하지 않았다고 보고했다.
- GPT-6 Astra 조건의 성공률은 no-skill 대비 **8%p** 높았다. 최적화 조건 간 성공률 차이는 **31%p**였으며, 다른 package에서 같은 모델 순위나 개선 폭이 유지되는지는 확인이 필요하다.
- 집계된 성공률과 로드율만으로는 로드 빈도 증가가 만든 효과와 로드된 지침의 개선이 만든 효과를 나눠 추정하기 어렵다. 제공 자료에는 skill 생성·반복 최적화 총비용과 모델별 비용 분포도 제시되지 않았다.

[[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
