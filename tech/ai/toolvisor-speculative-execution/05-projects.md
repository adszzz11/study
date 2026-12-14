---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 구현 범위 | 평가 지표 |
|---|---|---|
| Agent tuning용 가상 tool server | 로컬 항목 관리 API에서 `create → update → list` trajectory를 mock과 live-read overlay로 각각 실행 | Task pass rate, tool별 응답 일치율, trajectory당 tool latency |
| Write 경로를 탐색하는 inference planner | 작업 하나의 후보 trajectory를 격리된 세션에서 평가하고, 선택한 경로만 테스트 서비스에 반영 | 동일 search budget의 pass@1, 후보 간 변경 가시성, 선택한 경로의 실제 반영 결과 |
| Handler 적합성 테스트 도구 | 초기 상태와 write sequence를 고정해 적용 후 read와 합성 read를 비교 | 응답 동등성, 불일치 유형, 정확한 재구성에 필요한 interface 정보 |

- **Tuning**은 같은 task와 초기 상태를 쓰고 실행 환경만 바꾼다. Task가 완료됐는지와 각 tool 응답이 일치하는지를 별도로 기록한다.
- **Planner**는 분기에서 write log를 상속하는 방식과 release 실패 처리 규칙을 실습 계약으로 정의한다. 탈락한 후보가 다른 후보의 read나 서비스의 최종 상태에 영향을 주는지 검사한다.
- **Handler 테스트**는 단건 조회와 필터로 시작하고 정렬, pagination, 검색으로 확장한다. 불일치 기록에 초기 상태, write sequence, 두 read 응답을 남긴다. 검증 사례는 [[tech/ai/toolvisor-speculative-execution/04-learning/02-deep-dive|Deep Dive]]를 따른다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
