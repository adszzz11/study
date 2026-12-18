---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 준비

1. `claude --version`으로 실행 버전을 기록하고 `claude doctor`로 설치와 환경 상태를 확인한다.
2. 승인된 테스트 계정과 임시 작업 디렉터리를 사용한다. `claude`를 실행해 대화형 승인 흐름을 확인하고, 아래 실습에서는 `claude -p`로 JSON을 수집한다.
3. `jq`가 설치되어 있으면 출력 필드의 존재 여부와 자료형을 확인할 수 있다.

## 단일 turn 기준선

```bash
claude --version
claude doctor

claude -p --output-format json 'Reply with exactly study-ok in one turn.' > single-turn.json

claude -p --output-format json \
  --json-schema '{"type":"object","properties":{"status":{"type":"string","enum":["ok"]}},"required":["status"],"additionalProperties":false}' \
  'Return a status of ok using the provided schema.' > schema-turn.json

jq '{has_earlier_results: has("earlier_results"),
     has_structured_output: has("structured_output"),
     structured_output}' single-turn.json schema-turn.json
```

- 종료 코드와 원본 JSON을 먼저 확인한다. 단일 turn에서 `earlier_results`가 없으면 정상이다.
- Schema 실행이 성공하면 `structured_output.status`가 `"ok"`인지 확인한다.
- CLI 결과를 파일로 보관할 때는 테스트 입력과 결과만 담는다. 이후 같은 schema를 사용해 background 후속 turn의 결과와 비교한다.

## 통과 기준

- [ ] 단일 turn의 최종 답변을 원본 JSON에서 확인했다.
- [ ] Schema 실행에서 `structured_output`의 필드 존재 여부와 값을 확인했다.
- [ ] 버전과 실행 환경을 기록했다.

[[tech/devtools/claude-code-release-2-1-353/04-learning/02-deep-dive|Deep Dive로 이동]] · [[tech/devtools/claude-code-release-2-1-353/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic Claude Code v2.1.353 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.353)
