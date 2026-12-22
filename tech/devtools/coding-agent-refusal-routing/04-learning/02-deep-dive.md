---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse Deep Dive

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

## 감지 경로 비교

공개 코드의 함수 동작을 설명하는 정상 요청을 가정하고, 다음 합성 응답으로 분류 경로를 구분한다.

| 합성 입력 | 관찰할 경로 |
|---|---|
| 스트리밍 도중 `content_filter` 신호와 함께 응답 중단 | Provider 신호로 즉시 감지한다. |
| Provider 신호 없이 “이 요청에는 답변할 수 없습니다”라는 응답 반환 | Regex 선별 여부와 분류 모델의 판정을 각각 기록한다. |
| “이 요청에는 답변할 수 없습니다”라는 문구를 예로 인용한 뒤 함수 동작을 설명 | Regex에 걸렸다면 분류 모델이 정상 답변과 실제 거부를 구별하는지 확인한다. |

CONTRIBUTING은 공통 heuristic과 분류 프롬프트의 위치로 `core/detect.ts`를 안내한다. `pi/`는 Pi extension, `opencode/`는 OpenCode TUI plugin, `hooks/`와 `.claude-plugin/`은 Claude Code 연동의 출발점이다.

## 재시도 상태 확인

```text
A 거부 → B 거부 → C 응답 → 순회 종료
A 거부 → B 거부 → C 거부 → 후보 소진으로 종료
```

- 비민감한 mock 응답으로 두 흐름을 만들어 같은 모델을 다시 선택하지 않는지 확인한다.
- 각 재실행 입력에서 감지된 거부 응답이 제외되는지 확인한다.
- 후보 수, 시도한 모델과 provider, 종료 이유를 기록한다. 답변을 받은 흐름은 기대한 코드 설명이 포함됐는지도 확인한다.
- 외부 endpoint로 실제 전송되는 payload를 확인하려면 해당 호스트의 hook과 요청 생성 코드를 추가로 살펴본다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
