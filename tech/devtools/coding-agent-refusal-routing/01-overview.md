---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse Overview

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

## What

unrefuse는 코딩 에이전트의 응답 거부를 감지하고, 대체 모델을 제안하거나 Autopilot으로 후보를 순회하는 plugin이다. Pi와 OpenCode에서는 사용 가능한 기존 모델을 그대로 후보로 사용한다. OpenCode 지원 조건은 upstream README 기준 `2.6+`다.

## Why

Over-refusal이 발생하면 같은 요청을 다시 구성하고 모델을 선택하는 일이 반복된다. 전환 확인 단계에서 예상 비용과 provider를 확인할 수 있다. README에 따르면 전환마다 컨텍스트를 cache 없이 한 번 재전송하며, 이후에도 새 모델을 사용한다. Autopilot에서는 확인 단계가 생략되어 후보 수에 따라 재전송 횟수와 요청을 받는 provider의 범위가 커질 수 있다.

## 핵심 특징

| 단계 | 동작 | 운영상 의미 |
|---|---|---|
| Provider 신호 감지 | Anthropic `refusal`, OpenAI `content_filter`, Gemini `SAFETY`를 즉시 처리한다. | 응답 도중에 들어오는 명시적 중단도 감지한다. |
| 텍스트 분류 | 명시적 신호가 없으면 regex로 선별하고 저비용 모델이 응답 텍스트만 읽어 판정한다. | Regex가 놓친 응답은 분류 모델까지 도달하지 않는다. |
| 모델 선택 및 재실행 | 감지된 거부 응답을 컨텍스트에서 제외한 뒤 선택한 모델로 해당 턴을 재실행한다. | 거부 문구의 재전송을 피하고, 모델 전환에 필요한 컨텍스트를 다시 보낸다. |
| 연속 거부 처리 | 다음 후보를 제안한다. Autopilot은 응답을 받거나 후보를 모두 시도하면 종료한다. | 이미 시도한 모델을 다시 선택하지 않는다. |

Claude Code에서는 README에 나오는 Opus 5.6 → 5.5 자체 fallback을 사용자가 거절하거나 fallback 모델도 거부하면 toast와 `/elsewhere`가 나타난다. 외부 모델은 tool call 없이 텍스트로 답한다.

Upstream 문서는 동작 흐름을 설명한다. 실제 over-refusal 여부는 요청의 맥락과 기대 결과를 바탕으로 사람이 평가해야 한다. 수집 자료에는 감지 정확도나 전환 후 작업 성공률 측정치가 없다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
