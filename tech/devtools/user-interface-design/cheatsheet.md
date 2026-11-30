---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/user-interface-design/README|사용자 인터페이스 디자인]]

## 빠른 검토

| 검토 대상 | 확인 질문 | 확인할 증거 |
|---|---|---|
| Visual hierarchy | 현재 상태와 주요 행동이 읽히는가? | 첫 언급 요소, 현재 값 응답, 첫 조작 시도 |
| Component consistency | 같은 역할의 요소를 화면마다 알아보는가? | 목록·상세·편집 화면에서 라벨, 스타일, 조작 방식 비교 |
| Interaction states | 조작이 가능한 시점과 결과를 구분하는가? | 포커스 표시, 중복 제출 방지, 저장 중 메시지, 성공과 오류 피드백 |
| Task flow | 오류가 나도 작업을 이어갈 수 있는가? | 입력 유지, 오류 필드 탐색, 수정·재시도, 변경값 확인 |

## 설계 확인 순서

- [ ] Design tokens에 배경, 본문, 주요 행동, 간격, 글자 크기 역할을 정의했다.
- [ ] 같은 역할의 Component에 공유 스타일과 동작을 적용하고 예외를 기록했다.
- [ ] 각 Screen에서 현재 상태와 다음 조작을 확인할 수 있다.
- [ ] Task flow에서 성공과 오류 복구를 각각 재현했다.
- [ ] 마우스와 키보드로 실행하고 본문·버튼 대비, 포커스, 오류 메시지를 확인했다.

## 리뷰 기록

```text
작업 시나리오:
화면 및 상태:
사용자가 처음 언급한 정보:
첫 조작과 실제 결과:
막힌 지점:
변경할 설계 요소:
다시 확인할 동작:
```

## Sources

- UI 검토 질문의 근거가 되는 사용성 원칙. [Nielsen Norman Group, 10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)
- 대비, 키보드, 포커스, 오류 식별 기준. [W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/)
