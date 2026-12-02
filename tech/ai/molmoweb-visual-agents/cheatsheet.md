---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 항목 | 빠른 참조 |
|---|---|
| 모델 | Qwen3.5 기반 4B·9B·27B Visual Web Agent. |
| SFT | MolmoWebMix 2 약 34,000 trajectories. 1단계 기본 브라우징, 2단계 어려운 작업·multi-website·4,000 refusal examples. |
| Asynchronous RL | 완료된 브라우저 시도를 먼저 학습에 사용한다. 동기식 대비 약 3배는 학습 step 기준. |
| Trajectory-level judge | RL 피드백용으로 시도 전체를 단일 호출로 채점한다. |
| 27B 성능 | SFT → RL에서 Online-Mind2Web 64.8% → 75.3%, Odysseys perfect completion 37.8% → 46.0%. |
| 27B refusal | WebTailBench-Refusals에서 1단계 SFT → 2단계 SFT → RL 순으로 61.9% → 95.5% → 95.5%. |

## 실험 체크리스트

- [ ] 사용자 조건, 성공 기준, 시작 URL, 종료 조건을 기록했다.
- [ ] 모델 revision, harness 버전, 실행 시각, 행동 한도를 기록했다.
- [ ] 각 조건의 근거 화면·URL과 첫 실패 단계를 남겼다.
- [ ] 정상 작업의 성공·완전 수행·과잉 거절과 거절 기대 작업의 refusal을 각각 집계했다.
- [ ] 모델 비교에 동일 task set, judge, 시도 횟수를 적용했다.

[[tech/ai/molmoweb-visual-agents/02-ecosystem|모델 비교]] · [[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 기술 보고서](https://allenai.org/papers/molmoweb2)
