---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/user-interface-design/README|사용자 인터페이스 디자인]]

## What

UI 디자인은 화면에서 읽어야 할 정보와 조작할 요소를 배치하고, 사용자의 행동에 따라 화면이 어떻게 반응할지 정한다. 설정 UI에서는 현재 값, 변경을 시작하는 버튼, 저장 결과가 그 대상이다.

## Why

제공된 영상 요약에 따르면 영상은 1위 Benji Taylor와 함께 여러 인터페이스를 모은 콜라주를, 3위 Emil Kowalski와 함께 어두운 색상의 Linear 웹페이지를 보여준다. 마지막 장면에는 노트북을 바라보는 인물과 `thehosooyoo` 계정명이 나온다. 순위 선정 기준, 실제 상호작용, 제작 도구와 구현 스택은 요약에서 확인할 수 없다.

콜라주는 화면 간에 반복되는 타이포그래피와 조작 요소를 찾는 출발점이다. 개별 웹페이지는 화면 안의 읽는 순서와 다음 행동을 검토하는 출발점이다. 조작 방식이 화면마다 일관되어도 주요 행동이 배경에 묻힐 수 있다. 화면 위계가 명확해도 저장 뒤에 피드백이 빠지면 사용자는 변경이 반영됐는지 판단하기 어렵다.

## 핵심 특징

| 설계 레이어 | 검토 질문 | 확인 방법 |
|---|---|---|
| Visual hierarchy | 무엇을 먼저 읽고 어디서 다음 행동을 찾는가? | 어두운 배경이라는 관찰에서 출발해, 실습 화면의 배경·본문·주요 행동 간 대비를 비교한다. |
| Component consistency | 같은 역할의 요소를 화면이 바뀌어도 찾을 수 있는가? | 목록·상세·편집 화면을 나란히 두고 제목, 간격, 버튼과 상태 표시를 비교한다. |
| Interaction states | 실행 가능 여부와 실행 결과를 어떻게 알 수 있는가? | `default`, `focus`, `loading`, `success`, `error` 상태에서 보이는 정보와 다음 행동을 확인한다. |
| Task flow | 시작 지점에서 결과 확인까지 어떻게 이동하는가? | 화면을 작업 순서로 배열하고 각 전환을 일으키는 행동과 전환 후 남는 정보를 기록한다. |

```text
Design tokens → Components → Screens → Task flows
```

- Design tokens에서 색상, 간격, 글자 크기에 역할을 부여한다.
- Components에서 공유 동작과 상태를 정의한다. 저장 버튼에는 키보드 포커스와 제출 중 표시가 필요하다.
- Screens에서 정보와 조작 요소를 배치한다. 상세 화면에서는 현재 값과 편집 진입점을 구분한다.
- Task flows에서 화면을 연결한다. 잘못된 입력으로 저장에 실패한 뒤 입력을 수정해 다시 제출하는 경로도 그린다.

## Sources

- 제공된 영상 요약. 화면에 표시된 사례와 계정명의 근거이며 원본 URL은 확인되지 않았다.
- 상태 가시성과 일관성에 관한 설계 원칙. [Nielsen Norman Group, 10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)
