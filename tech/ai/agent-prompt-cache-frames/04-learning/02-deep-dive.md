---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames Deep Dive

## 호출별 cost/reset ledger

| 실습용 필드 | 기록할 내용 |
|---|---|
| `timestamp`, `call_id` | 호출 시각과 식별자. 같은 시각의 호출은 기록 순서도 보존한다. |
| `frame_name`, `frame_version`, `prefix_hash` | 호출에 사용한 버전과 실제 렌더링 결과의 식별자 |
| `sharing_scope`, `lifetime_policy` | 호출에 적용한 공유 범위와 수명 정책 |
| `provider`, `model`, `pricing_version` | 사용량 해석과 비용 재계산에 필요한 기준 |
| `prompt_tokens`, `cache_served_tokens`, `cache_write_tokens` | Provider가 보고한 사용량을 필드 정의에 맞춰 기록 |
| `input_spend`, `cache_write_spend` | 동일한 통화와 가격 기준을 적용한 입력 비용과 그중 write 비용 |
| `reset_state`, `reset_reason` | 확인된 초기화 여부와 근거. 원인을 모르면 `unknown`으로 기록 |

공유 범위는 prefix를 공유할 수 있는 호출 집합이다. 수명 정책은 그 집합 안에서 재사용을 허용하는 기간이다. Prefix가 달라졌거나 provider가 재사용을 보고하지 않은 경우, 증거를 바탕으로 reset 여부를 기록한다.

## 현행 정책부터 replay

1. Timestamp가 있는 호출 기록을 시간순으로 읽는다. 관측 구간 시작의 cache 상태를 알 수 없다면 초기 상태 가정을 적고, 초기 호출이 추정치에 미치는 영향을 확인한다.
2. 현행 공유·수명 정책으로 각 호출의 예상 cache 결과를 계산한다. 만료 기준, 가격, 추정에 사용한 provider 동작 가정을 결과에 남긴다.
3. 현행 정책의 추정 input spend, write spend, reset 횟수를 ledger와 대조한다. 차이가 집중된 버전과 시간대를 찾아 baseline 오차를 기록한다.
4. 같은 호출 기록과 가격으로 공유 범위 또는 수명 중 하나만 바꿔 다시 계산한다. 추정 비용의 변화와 baseline 오차를 함께 표시한다.

고정 트래픽 replay는 관측한 호출 내용과 순서·간격을 전제로 한다. 정책 변경이 prompt 내용이나 후속 호출 수를 바꾼다면, 변경된 호출 패턴의 비용은 별도의 실측으로 확인한다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
