---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# ToolVisor 개요

## What

ToolVisor는 AI agent의 tool interface에서 write를 보류하고, live read 응답에 해당 세션의 write 효과를 반영한다. 예를 들어 agent가 아직 실서비스에 없는 객체를 생성한 뒤 수정할 때, shared runtime이 부여한 stable identity로 같은 객체를 가리킬 수 있다.

## Why

Training과 evaluation은 같은 호출 흐름을 반복하고, inference-time planning은 여러 후보 흐름을 비교한다. 후보마다 실제 write를 보내면 되돌리기 어려운 변경이 생기고, mock은 live state와 실제 서비스의 동작 변화를 따로 따라가야 한다. Interface virtualization은 기존 데이터는 live read로 가져오고 세션 변경만 합성한다.

## 핵심 구성

| 구성요소 | 역할 | handler와 runtime에서 볼 항목 |
|---|---|---|
| Session-private write log | 반영을 보류한 write의 효과를 세션별로 기록 | 같은 객체에 이어진 write의 적용 순서 |
| Live read와 응답 합성 | 현재 서비스 응답에 해당 세션의 write 효과를 반영 | 생성·수정·삭제가 단건 조회와 목록에 미치는 영향 |
| Shared runtime의 stable identity | 실제 서비스에 아직 생성되지 않은 객체를 일관되게 참조 | `create → get → update`에서 같은 객체를 가리키는지 |
| Service-specific handler | write가 read 결과에 미치는 영향을 정의 | 반환 필드, 필터, 정렬을 interface의 정보로 계산할 수 있는지 |
| Controlled release | 보류한 write를 실제 서비스에 반영하는 경로 | 부분 실패와 재시도의 계약은 초록에서 확인할 수 없음 |

**Exact reconstruction**은 보류한 write가 실제로 반영되었을 때 서비스가 반환할 응답과 합성 응답이 일치하는 경우다. 공개 필드로 필터링하는 목록은 새 항목의 포함 여부를 판단할 수 있다. 비공개 indexing이나 ranking에 의존하는 검색은 기존 검색 응답과 write log만으로 새 항목의 노출 여부나 순위를 결정하기 어려울 수 있다.

Session-private log는 보류된 변경의 가시성을 제한한다. 외부 상태가 바뀌는 동안 반복 조회의 일관성이 유지되는지, 여러 write가 원자적으로 반영되는지, 재시도가 중복 반영을 막는지는 초록에서 확인할 수 없다.

## 평가 결과

| 항목 | 저자 보고 | 측정 범위 |
|---|---|---|
| 배포 | Microsoft Copilot Tuning에서 26개 tool server의 713개 tool을 가상화. 2026년 11월 단일 tenant에서 1,228만 tool call 처리 | 월간 총량 |
| Model tuning | Mock 66.7% → virtualized tool 83.3% (+16.6%p) | Task pass rate |
| Skill tuning | Mock 38.2% → virtualized tool 48.0% (+9.8%p) | Model tuning과 별도의 task pass rate 평가 |
| Inference-time search | 48.6% → 77.0% (+28.4%p) | AutomationBench 600개 task에서 tree search 적용 전후 pass@1. Search budget과 세부 baseline은 초록에서 확인할 수 없음 |
| Latency | Production tuning trajectory 548개에서 trajectory당 tool latency 11% 감소 | 개별 call latency나 tail latency와는 측정 단위가 다름 |
| Handler 구현량 | Tool server당 중앙값 598줄 | 구현 규모 지표. 유지보수 비용은 별도 |
| Exact reconstruction | 도구의 96.5%에서 가능. 나머지는 주로 검색 도구 | 분모는 tool 수. 호출 빈도로 가중한 정확도는 별도 |

%p 차이는 초록에 표시된 비율을 빼서 계산했다.

- [[tech/ai/toolvisor-speculative-execution/README|ToolVisor 학습 경로]]

## Sources

- Suman Nath 외, *ToolVisor: Interface Virtualization for Speculative Tool Execution by AI Agents*. https://arxiv.org/abs/2612.17637
