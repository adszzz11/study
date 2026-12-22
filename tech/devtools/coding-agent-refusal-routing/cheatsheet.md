---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# unrefuse Cheatsheet

[[tech/devtools/coding-agent-refusal-routing/README|학습 경로]]로 돌아가기

## 명령과 설정

```sh
# Pi
pi install git:github.com/day50-dev/unrefuse

# OpenCode 2.6+
opencode plugin add github:day50-dev/unrefuse

# Claude Code
claude plugin install unrefuse --marketplace day50-dev/unrefuse

# 저장소 루트에서 실행 (Node.js 24+)
npm test
```

| 항목 | 동작 |
|---|---|
| `UNREFUSE_AUTO=1` 또는 모델 선택 화면의 **Don't ask again** | 매번 확인하지 않고 후보를 순회한다. |
| `/elsewhere` | Claude Code의 자체 fallback 경로 이후 외부 모델에 텍스트 답변을 요청한다. |
| `/elsewhere auto` | Claude Code에서 Autopilot을 사용한다. |
| `OPENROUTER_API_KEY`, `DEEPSEEK_API_KEY`, `OPENAI_API_KEY` | 선택한 외부 provider의 자격 증명이다. |
| `UNREFUSE_BASE_URL` + `UNREFUSE_MODEL` | OpenAI-compatible endpoint와 모델을 지정한다. |

## 전환 시 확인할 항목

- 비용 추정치와 컨텍스트를 받는 provider를 확인한다. 전환마다 cache 없는 재전송이 발생한다.
- Claude Code 외부 응답은 텍스트로 제공된다. 파일 변경이나 명령 실행이 필요한 경우 tools를 쓸 수 있는 세션에서 수행한다.
- 오분류를 기록할 때는 `test/fixtures/replies.ts`의 라벨과 `npm test` 결과를 함께 확인한다.

## Sources

- [unrefuse README](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/README.md)
- [CONTRIBUTING](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/CONTRIBUTING.md)
- [응답 분류 fixture](https://github.com/day50-dev/unrefuse/blob/17ba4f4a930d2c33b366651cf21b79ceceabc2a9/test/fixtures/replies.ts)
