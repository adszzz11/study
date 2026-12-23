---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 분석 기록

```text
scan_id / strained_label / skill_version
initial_chain → observation → next_algorithm → stop_reason
candidate_id / evaluation / accepted_or_rejected / rationale
solved_or_unsolved / reference_agreement / gpu_hours
```

## 수치 읽기

| 수치 | 범위 |
| --- | --- |
| 약 25% | 전문가의 고정 체인이 해결한 strained scans 비율 |
| 전체 재구성 | ID01에서 전문가 지도 분석으로 훈련된 agent의 보고 결과 |
| 전문가 일치도가 비슷함 | 새 agent가 해결한 스캔에서 훈련된 agent와 비교 |
| 112 GPU-hours | 전체 훈련 분석 |
| 14.6 GPU-hours | `skills`만 받은 새 agent의 재분석. 훈련 분석 GPU 비용의 약 13% |

## 점검 항목

- [ ] 알고리즘 체인 변경 이유와 후보 채택 이유를 각각 기록했다.
- [ ] 전체 해결률, strained scan 해결률, 해결 사례의 일치도에 각 분모를 적었다.
- [ ] GPU 비용을 기록한 작업 범위와 해결 스캔 수를 함께 남겼다.
- [ ] 새 세션에 전달한 절차의 버전과 재분석 결과를 연결했다.

[[tech/ai/agentic-xray-phase-retrieval/README|학습 경로로 돌아가기]]

## Sources

- Simonne et al., arXiv:2612.35577. https://arxiv.org/abs/2612.35577
