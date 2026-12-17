---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames 시작하기

## 1. Prefix의 byte stability 확인

반복 호출하는 prompt 하나를 고른다. 공통 지시문을 prefix에 두고 매번 달라지는 요청·실행 상태는 뒤에 조립한다. 아래 Python 예제는 같은 지시문을 반복 렌더링한 뒤, 공백과 직렬화 순서의 변화가 hash에 반영되는지 확인한다.

```python
import hashlib
import json

def render_prefix(instructions):
    return json.dumps(instructions, ensure_ascii=False, separators=(",", ":")).encode("utf-8")

def digest(prefix):
    return hashlib.sha256(prefix).hexdigest()

instructions = {"role": "system", "content": "변경 사항을 검토한다."}
prefix = render_prefix(instructions)

assert digest(prefix) == digest(render_prefix(instructions))
assert digest(prefix) != digest(prefix + b" ")
reordered = {"content": instructions["content"], "role": instructions["role"]}
assert digest(prefix) != digest(render_prefix(reordered))
```

실제 harness에서는 provider에 보낼 prefix를 조립하는 경로에서 검사한다. 같은 Frame 버전에서 hash가 변하면 공백, 렌더러 변경, 요청 상태 혼입을 확인한다. Hash는 렌더링 일치 여부를 검증한다. Cache 재사용 여부는 provider가 보고한 사용량에서 확인한다.

## 2. 재사용률과 비용 비중 집계

같은 기간의 ledger에서 호출 수, 전체 prompt token, cache-served token, input spend, cache write spend를 합산한다. 호출마다 계산한 비율을 평균 내는 대신 합계끼리 나눈다. Frame 버전별로도 같은 식을 적용한다.

| 지표 | 계산식 | 가상 예시 |
|---|---|---:|
| Cache-served token 비율 | `sum(cache_served_tokens) / sum(prompt_tokens)` | 9,000 / 10,000 = 90% |
| Cache write 비용 비중 | `sum(cache_write_spend) / sum(input_spend)` | $0.60 / $1.00 = 60% |

Provider별 필드 정의에 따라 전체 prompt token과 write 비용을 대응시킨다. 분모가 0이면 비율을 미산출로 표시하고, 사용량이나 비용이 누락된 호출의 수를 남긴다.

다음 실습은 [[tech/ai/agent-prompt-cache-frames/04-learning/02-deep-dive|정책 replay]]에서 이어간다. [[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
