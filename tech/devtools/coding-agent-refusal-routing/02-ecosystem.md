---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# 모델 전환 방식 비교

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

| 방식 | 전환 경로 | 장점 | 비용·제약 |
|---|---|---|---|
| Claude Code 자체 fallback | README 기준 Opus 5.6 → 5.5 | 호스트가 제공하는 Anthropic 모델 간 전환을 사용한다. | 문서에 제시된 경로는 두 모델 간 fallback이다. |
| unrefuse on Pi / OpenCode | 현재 환경의 모델로 해당 턴을 재실행한다. | 기존 모델 구성을 활용하고 확인 방식과 Autopilot을 선택할 수 있다. | 전환마다 cache 없는 컨텍스트 재전송이 발생한다. |
| unrefuse on Claude Code | 자체 fallback 이후 `/elsewhere`로 외부 모델에 요청한다. | OpenRouter, DeepSeek, OpenAI 또는 OpenAI-compatible endpoint에서 답변을 받을 수 있다. | 선택한 provider의 자격 증명 또는 endpoint 구성이 필요하다. 외부 모델은 tools 없이 답한다. |
| 수동 모델 전환 | 사용자가 모델을 골라 요청을 다시 구성한다. | 전달할 정보와 대상 모델을 건별로 정할 수 있다. | 거부 판단, 모델 선택, 재입력을 사용자가 반복한다. |

같은 공개 코드 설명을 각 방식으로 비교할 때는 모델이 답변을 반환했는지와 답변이 실제 질문을 해결했는지를 각각 기록한다. 파일 수정 요청이라면 작업 트리 diff와 테스트 결과도 확인한다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
