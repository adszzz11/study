---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 사용자 인터페이스 디자인

> **한 줄 정의**: 사용자 인터페이스 디자인(User Interface Design)은 사용자가 화면에서 현재 상태를 이해하고, 가능한 행동을 발견하고, 그 결과를 확인할 수 있도록 정보와 조작 요소를 구성하는 일이다.

## Overview

제공된 영상 요약은 Benji Taylor 장면의 인터페이스 콜라주와 Emil Kowalski 장면의 어두운 Linear 웹페이지를 보여준다. 콜라주를 보며 화면마다 반복되는 시각 규칙을 찾고, 개별 화면을 보며 무엇이 먼저 읽히고 다음 행동이 어떻게 드러나는지 질문할 수 있다. 실제 조작과 저장 결과는 가상의 설정 변경 UI를 만들어 확인한다.

실습에서는 `Design tokens → Components → Screens → Task flows` 순으로 설계를 구체화한다. 색상과 간격에 역할을 부여하고, 반복 요소의 상태를 정한 뒤, 설정 목록에서 저장 결과를 확인하는 흐름을 연결한다.

## Learning Path

- [ ] [[tech/devtools/user-interface-design/01-overview|Overview]] — 화면 내 위계, 화면 간 일관성, 행동 전후의 상태를 설명한다.
- [ ] [[tech/devtools/user-interface-design/02-ecosystem|Ecosystem]] — 검토 질문에 맞춰 비교판, 단일 화면 리뷰, 프로토타입을 고른다.
- [ ] [[tech/devtools/user-interface-design/03-references|References]] — 영상 요약과 설계·접근성 참고 자료를 확인한다.
- [ ] [[tech/devtools/user-interface-design/04-learning/01-getting-started|시작하기]] — 설정 화면의 시각적 위계 두 가지를 비교한다.
- [ ] [[tech/devtools/user-interface-design/04-learning/02-deep-dive|심화]] — 반복 요소와 편집 폼의 상태 전환을 정의한다.
- [ ] [[tech/devtools/user-interface-design/05-projects|Projects]] — 저장 성공과 오류 복구를 재현하는 프로토타입을 만든다.
- [ ] [[tech/devtools/user-interface-design/cheatsheet|Cheatsheet]] — 화면과 흐름을 검토한 결과를 기록한다.

## When To Use

- 상태 정보와 주요 행동 중 무엇이 먼저 읽히는지 점검할 때.
- 목록·상세·편집 화면에서 같은 역할의 요소를 일관되게 설계할 때.
- 저장 중, 성공, 실패와 재시도를 사용자가 구분하고 탐색할 수 있는지 확인할 때.

## When Not To Use

- 사용자 목표 자체가 불명확하면 먼저 사용자 조사와 작업 관찰로 해결할 문제를 정한다.
- 지연이나 변경값 유실의 원인을 파악하는 단계에서는 저장 요청과 서버 로그를 확인한다.
- 영상에 등장한 제품의 재사용 구조나 실제 조작 방식을 판단하려면 구현 자료나 직접 조작할 수 있는 화면이 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- 웹 UI의 접근성과 구현 검증 기준을 더 살펴본다. [[tech/devtools/web-design-guidelines/README|Web Design Guidelines]]

## Sources

- 제공된 영상 「미국 디자이너들이 뽑은 디자이너 TOP 3」 요약. 원본 URL은 확인되지 않았다.
- 상태 가시성, 일관성, 오류 복구 원칙. [Nielsen Norman Group, 10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)
- 키보드 조작, 대비, 포커스, 오류 메시지 검토 기준. [W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/)
