---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames References

| 항목 | 내용 |
|---|---|
| 저자 | Bing Dai, Junlin Liu |
| 제목 | *Frames: The Prompt Cache as a Third Category of Agent Context, Beside Memory and Skills* |
| 식별자 | arXiv:2612.25352 |
| 제출일 | 2026-12-15 |

## 읽을 때 확인할 점

- **관측 범위** — 단일 개발자의 production workspace에서 코딩·생산성 agent harness를 관측했다. Token 분모는 전체 prompt token이며, 비용 분모는 input spend다.
- **비용 해석** — 제공된 초록에서 54~68% 범위의 세부 산정 방식과 Frames 도입 후 실측 절감률은 확인할 수 없다. 다른 workload를 평가할 때는 해당 환경의 사용량과 가격을 사용한다.
- **설계 해석** — 네 구성 요소는 논문의 제안이다. 이 학습 노트의 실습용 ledger 필드와 정책 비교 절차는 적용 예시다. 구현 시 provider의 사용량 필드 정의와 과금 조건을 확인한다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
- [DOI](https://doi.org/10.48550/arXiv.2612.25352)
