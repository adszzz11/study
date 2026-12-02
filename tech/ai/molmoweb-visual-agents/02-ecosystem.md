---
date: 2026-12-03
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## 모델별 발표 수치

| 모델 | Online-Mind2Web task success | Odysseys perfect completion | WebVoyager | 선택 시 고려할 점 |
|---|---:|---:|---:|---|
| MolmoWeb 2 27B | **75.3%** | **46.0%** | 94.2% | 발표의 Online-Mind2Web 비교와 공개 학습 레시피 모델의 Odysseys 비교에서 최고점을 기록했다. |
| MolmoWeb 2 4B | 60.3% | — | — | Online-Mind2Web에서 27B와 15.0%p 차이다. 비용과 지연은 대상 환경에서 측정한다. |
| GLM-5.3-Flash | 70.7% | — | **95.4%** | WebVoyager에서 27B보다 1.2%p 높다. MolmoWebMix 2 고난도 사례 생성에도 사용됐다. |
| Claude Opus 4.6 | 65.8% | 44.5% (보고값) | — | 27B와 Odysseys 보고값 차이는 1.5%p다. 파라미터 수 미공개로 크기별 frontier에서 제외됐다. |

표는 발표 글 본문의 수치를 사용한다. `—`는 본문에서 수치를 제시하지 않은 칸이다. Online-Mind2Web의 위 비교에는 GPT-6 Luna judge가 사용됐다.

## 비교 조건

- **지표** · Online-Mind2Web은 실시간 웹의 task success, Odysseys는 복잡한 작업의 perfect completion, WebVoyager는 실시간 웹의 일상 작업을 평가한다.
- **Pareto frontier** · 발표 도표에서 크기가 공개된 비교 대상 가운데 MolmoWeb 2의 세 크기가 파라미터 수 대비 task success의 frontier를 이뤘다. 운영 비용을 비교하려면 동일 환경에서 처리 시간과 자원 사용량을 기록한다.
- **재평가** · 라이브 사이트의 내용과 UI는 바뀐다. 작은 점수 차이를 해석할 때는 같은 task set, judge, 실행 시점, 시도 횟수, 제한 시간을 적용한다.
- **실행 방식** · 화면 해석이 필요한 작업에는 Visual Web Agent를 검토한다. 정형 조회는 공식 API, 예측 가능한 고정 페이지는 브라우저 스크립트도 후보가 된다.

[[tech/ai/molmoweb-visual-agents/README|학습 경로]]

## Sources

- [Ai2 발표 글 · Hugging Face](https://huggingface.co/blog/allenai/molmoweb2)
- [MolmoWeb 2 기술 보고서](https://allenai.org/papers/molmoweb2)
