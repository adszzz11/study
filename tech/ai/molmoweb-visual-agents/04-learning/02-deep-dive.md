---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화

## Multi-website workflow

1. 시작하기의 목표를 확장해 모델 카드에서 기능을 찾고, 코드 저장소에서 프로젝트 일치 여부를 교차 확인한 뒤, 최종 비교를 작성한다.
2. 정보 찾기, 교차 확인, 답변 작성에 각각 통과 조건을 둔다. 예를 들어 모델 카드와 저장소의 이름·링크가 일치하는지 별도 채점한다.
3. 단계별 통과율과 모든 필수 조건을 충족한 작업의 비율을 집계한다. 교차 확인은 통과했지만 최종 답변에서 조건을 빠뜨린 사례를 분리해 본다.

## Trajectory-level judge와 사람 판정

사람과 judge에게 동일한 작업 설명, 화면·행동 기록, 최종 답변, 채점표를 제공한다. 원본 정확성, 사용자 조건 충족, 근거 확인 가능성을 각각 채점한다. 판정이 엇갈리면 해당 조건과 근거 화면을 기록해 채점표를 다듬고 같은 사례를 다시 채점한다. 이 실습의 judge는 별도 평가 장치이며, Ai2의 RL judge와 비교할 때는 입력과 기준을 확인한다.

```text
필수 조건 | 근거(화면/URL) | 사람 pass/fail | judge pass/fail | 불일치 이유
task success = 사전에 정의한 성공 기준을 충족한 정상 작업 / 정상 작업 수
perfect completion = 모든 필수 조건을 충족한 정상 작업 / 정상 작업 수
```

## SFT와 RL 전후 비교

- 동일한 평가 세트와 harness에서 SFT 및 RL checkpoint를 비교한다. 실행 시간대, 행동 한도, timeout, 채점 조건을 기록한다.
- 정상 작업의 성공률과 과잉 거절률, 거절 기대 작업의 refusal rate를 각각 계산한다. 과잉 거절률의 분모는 정상 작업 수, refusal rate의 분모는 거절이 기대되는 평가용 작업 수다.
- Refusal 실습은 실행을 막은 모의 환경에서 one-step 사례와 여러 단계에 걸친 사례를 비교한다. 27B의 발표 수치 95.5%는 WebTailBench-Refusals 결과다.

[[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 기술 보고서](https://allenai.org/papers/molmoweb2)
- [Ai2 MolmoWeb 코드 저장소](https://github.com/allenai/molmoweb)
