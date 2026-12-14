---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem 비교

| 접근 | Read와 write 처리 | 적용 조건과 비용 |
|---|---|---|
| ToolVisor | Live read에 session-private write 효과를 합성하고 실제 반영은 보류 | Live state와 read-your-writes가 함께 필요할 때. Interface가 제공하는 정보와 handler 구현에 의존 |
| Mock tool | 테스트용 상태와 로직으로 read와 write 처리 | 고정 fixture로 테스트를 재현하기 쉬움. 실제 데이터와 서비스 동작의 변화는 별도 유지보수 필요 |
| 복제 서비스 또는 sandbox tenant | 격리 환경에 실제 write를 보내고 그 환경에서 read | 필요한 서비스 동작과 데이터를 격리 환경에서 재현할 수 있을 때. 환경 제공과 데이터 동기화 비용 발생 |
| Service-native dry run 또는 transaction | 서비스의 preview, 미반영 조회, commit 이용 | 단일 write 유효성 확인에는 dry run으로 충분할 수 있음. Multi-step 작업에서는 후속 read의 pending write 가시성 확인 필요 |
| 직접 실행 후 보상 작업 | Live service에 write한 뒤 필요하면 보상 write 실행 | 보상이 가능한 업무에 적용. 중간 상태가 외부에 노출되며 비가역적 효과에는 적용 범위가 제한됨 |

저자가 tuning 실험에서 사용한 직접 비교 대상은 mock이다. 나머지 행은 시스템 설계에서 검토할 대안이다. [arXiv 초록](https://arxiv.org/abs/2612.17637)

예를 들어 상태 필터가 있는 업무 목록에서는 공개된 상태 값으로 생성과 수정의 효과를 합성할 수 있다. 비공개 인덱싱 규칙까지 검증해야 하는 검색 흐름에서는 필요한 동작과 데이터를 갖춘 sandbox tenant를 검토할 수 있다. 서비스에 transaction이 있다면 같은 transaction 안에서 agent의 후속 tool call이 앞선 write를 읽을 수 있는지 먼저 확인한다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
