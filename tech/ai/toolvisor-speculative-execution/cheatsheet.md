---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# ToolVisor Cheatsheet

```text
write → stable identity로 참조할 수 있게 효과를 세션 log에 기록
read  → live 응답에 같은 세션의 write 효과를 합성
release → 선택한 write를 실제 서비스에 반영
```

| 개념 | 확인할 항목 |
|---|---|
| Read-your-writes | 같은 세션의 get과 list에 생성·수정·삭제가 보이는가 |
| Session isolation | 다른 세션의 보류된 변경이 응답에 섞이는가 |
| Stable identity | create에서 받은 임시 ID로 get과 update를 이어갈 수 있는가 |
| Exact reconstruction | 실제 적용 뒤 응답과 합성 응답의 필드·순서·페이지가 일치하는가 |
| Controlled release | 실패 후 실제 반영 상태를 확인할 수 있고 재시도 규칙이 정의됐는가 |

- **정확성 경계**는 tool interface가 노출하는 정보로 정해진다. 검색의 비공개 ranking은 재구성을 어렵게 할 수 있다.
- **96.5%**는 저자가 점검한 도구 중 exact reconstruction이 가능한 비율이다.
- **11% 감소**는 production tuning trajectory에서 trajectory당 tool latency의 변화다.
- Release를 구현할 때 ID 매핑, 부분 실패, 재시도 동작은 서비스 계약으로 정한다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
