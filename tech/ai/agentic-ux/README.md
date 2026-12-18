---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Agentic UX의 상태 표시와 사용자 제어

> **한 줄 정의**: Agentic UX는 사용자가 에이전트에 작업을 맡기고, 그 진행과 결과를 확인하며, 필요할 때 개입하는 경험을 설계하는 관점이다.

## Overview

‘2027 UI/UX 트렌드 미리보기’의 Agentic UX 장면에는 토글, 슬라이더, 날씨 아이콘이 등장한다. 제공된 요약에서 각 요소의 기능과 실제 에이전트 작업은 확인되지 않는다. 이 노트에서는 **설정 변경이 현재 작업과 다음 작업에 어떻게 반영되는지** 화면으로 전달하는 방법을 다룬다.

날씨 알림 실습에서는 현재 설정, 실행 시작 시의 적용값, 작업 상태를 별도로 표시한다. 고정된 날씨 샘플로 결과를 재현하고, 실행 중 설정 변경과 중지 요청이 실제 작업 상태에 맞게 표시되는지 확인한다.

## Learning Path

- [ ] [[tech/ai/agentic-ux/01-overview|Overview]] — 설정, 상태, 결과, 개입의 역할을 구분한다.
- [ ] [[tech/ai/agentic-ux/02-ecosystem|Ecosystem]] — 영상 속 네 주제의 설계 질문을 비교한다.
- [ ] [[tech/ai/agentic-ux/03-references|References]] — 영상 요약과 설계 보조 자료를 읽는다.
- [ ] [[tech/ai/agentic-ux/04-learning/01-getting-started|시작하기]] — 컨트롤의 적용 범위와 시점을 정한다.
- [ ] [[tech/ai/agentic-ux/04-learning/02-deep-dive|Deep Dive]] — 상태 전이와 중지 처리의 경계 사례를 검증한다.
- [ ] [[tech/ai/agentic-ux/05-projects|Projects]] — 날씨 알림 에이전트 프로토타입을 설계한다.
- [ ] [[tech/ai/agentic-ux/cheatsheet|Cheatsheet]] — 화면 문구와 검토 항목을 대조한다.

## When To Use

- 위임받은 작업이 백그라운드에서 실행되고 사용자가 진행 상태를 확인해야 할 때
- 사용자가 실행 중 권한이나 임곗값을 바꿀 수 있고 적용 시점에 따라 결과가 달라질 때
- 중지 요청 접수와 실제 작업 중지 사이에 시간 차가 있을 때

## When Not To Use

- 화면 밝기처럼 조작 결과가 즉시 반영되고 위임된 작업이 없다면 값과 반영 결과만 보여줘도 충분하다.
- 배경 위 숫자나 텍스트의 가독성을 검토하는 경우에는 대비와 읽기 순서에 초점을 둔다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agentic-design-patterns/README|Agentic Design Patterns]] — 에이전트의 실행 흐름을 설계할 때 함께 읽는다.

## Sources

- 제공 dossier — ‘2027 UI/UX 트렌드 미리보기’ 영상 요약. 원본 URL 미제공.
- Nielsen Norman Group — Visibility of System Status. https://www.nngroup.com/articles/visibility-system-status/
- W3C WCAG 2.2 — Understanding Status Messages. https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
