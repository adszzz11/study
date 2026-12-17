---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Frames Ecosystem

| 접근 | 관리하거나 관측하는 대상 | 답하는 질문 | Frames와 함께 쓰는 방법 |
|---|---|---|---|
| Memory | 에이전트가 아는 정보 | 이 호출에 어떤 정보가 필요한가? | 변경이 드문 정보는 prefix 후보로 검토하고, 호출별 검색 결과는 동적으로 조립한다. |
| Skills | 절차와 작업 방식 | 이 작업을 어떻게 수행하는가? | 반복해서 쓰는 Skill 지시문을 prefix 후보로 삼고, Skill 개정 시 영향받는 Frame 버전을 확인한다. |
| Provider prompt cache | 실제 재사용과 쓰기 | 이 호출에서 어느 입력이 cache 처리됐는가? | 보고된 token과 입력 비용을 ledger에 연결해 정책의 실행 결과를 본다. |
| Hit-rate dashboard | Cache에서 제공된 token 비율 | 전체 입력 중 얼마나 재사용됐는가? | Write spend와 reset을 같은 기간에 표시해 높은 hit rate에서 발생하는 비용을 추적한다. |
| Frames | Prefix 버전, 공유 범위, 수명과 비용 | 이 재사용 정책이 현재 트래픽의 비용에 어떤 영향을 주는가? | Memory·Skills가 선택한 내용, provider 관측값, 정책 replay를 연결한다. |

코딩 agent의 예로, 반복되는 PR 검토 절차는 Skill에서 가져와 공통 prefix에 두고, 이번 PR의 diff와 저장소별 검색 결과는 뒤에 조립한다. Frame은 prefix 버전과 공유 범위를 기록한다. Provider가 반환한 사용량을 ledger에 쌓으면, Skill 개정 후 새 버전의 cache write를 추적할 수 있다.

[[tech/ai/agent-prompt-cache-frames/README|학습 경로]]

## Sources

- [arXiv 초록](https://arxiv.org/abs/2612.25352)
