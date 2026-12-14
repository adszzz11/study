---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## Exact reconstruction 검증

동일한 fixture를 두 경로에서 읽는다. 기준 경로는 격리된 테스트 서비스에 write sequence를 실제로 적용한다. 비교 경로는 동일한 write를 log에 보류하고 read 응답을 합성한다. 임시 ID가 다르면 실습에서 정의한 ID 매핑을 적용하고, 필드·순서·페이지 경계·오류 응답을 비교한다.

| Read | 검증 사례 |
|---|---|
| 단건 조회 | 연속 변경의 최종 상태와 삭제 뒤 조회 오류 |
| 필터 목록 | 상태 변경 후 기존 목록에서는 빠지고 새 목록에는 포함되는지 |
| 정렬 | 변경된 정렬 키와 동점 항목의 순서 |
| Pagination | 정렬상 첫 페이지에 새 항목을 삽입했을 때 뒤로 밀린 항목과 다음 페이지를 함께 비교 |
| 검색 | 공개 필드가 같은 새 항목 두 개의 순서가 숨겨진 ranking 신호에 의해 달라지는 사례 |

Pagination에서 합성에 필요한 기존 항목이 원래 응답 페이지 밖에 있으면, 비교 경로가 추가 데이터를 얻을 수 있는지 확인한다. 검색에서는 숨겨진 ranking 신호만 바꾼 두 fixture를 준비해, handler가 관찰한 입력은 같지만 기준 응답의 순서가 달라지는 사례를 재현한다.

## Controlled release 실패 실습

테스트 서비스의 두 번째 write 직전에 실패를 주입한 뒤, 같은 trajectory를 재시도한다. 추가로 서비스가 write를 적용한 직후 응답만 유실하는 경우를 시험한다. 다음 항목은 이 실습 API에서 정할 계약이다.

- 생성 성공 시 임시 ID와 서비스 ID의 매핑이 기록되고, 후속 update는 서비스 ID로 전송되는가
- 부분 성공 시 반환된 상태가 실제 반영된 write와 일치하는가
- 선택한 재시도 정책에서 같은 create가 중복 반영되는지, 중복 방지를 위해 서비스가 어떤 정보를 제공해야 하는가
- 원자적 반영을 목표로 한다면 실패 뒤 기준 서비스에서 전체 변경이 어떻게 보이는가

Read isolation도 따로 시험한다. A의 두 read 사이에 외부 writer로 fixture 기반 서비스의 값을 바꾸고, live read와 세션 write의 가시성을 각각 관찰한다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
