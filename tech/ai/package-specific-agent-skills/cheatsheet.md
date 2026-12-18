---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 평가 순서

- [ ] Package 버전, agent model, 실행 예산, 결과 판정 기준을 고정한다.
- [ ] 수정용 task, validation, held-out test를 나눈다.
- [ ] 같은 조건에서 no-skill과 단일 prompt 초안을 실행한다.
- [ ] Task ID, 실행 모델, skill 버전, 로드 여부, 성공 여부, run당 비용을 남긴다.
- [ ] 미로드 실패는 description을, 로드 후 실패는 입력 전제·API 사용법·결과 해석을 점검한다.
- [ ] Validation에서 버전을 선택하고 held-out test에서 같은 baseline과 비교한다.
- [ ] 평균과 함께 모델별·task별 결과를 살피고 package와 skill 버전을 기록한다.

## 지표 읽기

| 지표 | 계산과 해석 |
|---|---|
| Task 성공률 | 성공 run ÷ 평가 run. 모델별·task별 집계의 분모를 함께 보고한다. |
| Skill 로드율 | 로드 run ÷ skill이 제공되고 로드 여부를 관측한 run. 관측 불가 건수는 별도 기록한다. |
| 평균 run 비용 | 측정한 실행 비용의 합 ÷ 비용을 기록한 run 수. Skill을 만드는 데 든 비용은 별도로 집계한다. |
| 성공률 차이 | 후보 성공률에서 baseline 성공률을 빼서 %p로 표시한다. 예를 들어 93% − 54% = 39%p다. |

## 기술스택 요약

- **대상** — Python package `decoupler`와 omics enrichment analysis task.
- **개선 방식** — 실행 실패를 반영한 skill 문서 개정과 선택적 wiki-style long-term memory.
- **모델 구성** — Claude Fable 5.1과 GPT-6 Astra로 각각 최적화하고 Anthropic·OpenAI의 agent model 7개에서 평가.
- **검증과 배포** — Validation으로 후보를 선택하고 held-out test에서 성공률·로드율·run당 비용을 측정한 뒤 package와 함께 배포 가능.

[[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
