---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/user-interface-design/README|사용자 인터페이스 디자인]]

## 영상 사례

제공된 「미국 디자이너들이 뽑은 디자이너 TOP 3」 요약을 화면 관찰의 근거로 사용했다. 수집 자료에 원본 URL이 없다. 순위 기준, 인터페이스의 Design System 도입 여부, 실제 상태 전환은 확인되지 않았다.

## 읽는 순서

1. Nielsen의 원칙 중 상태 가시성, 일관성, 오류 복구를 읽고 설정 화면에서 관찰할 질문을 하나씩 적는다.
2. WCAG 2.2의 Contrast (Minimum), Keyboard, Focus Visible, Error Identification, Status Messages를 확인하고 실습의 브라우저 점검 항목으로 옮긴다.
3. WAI의 폼 안내에서 제출 결과와 필드별 오류를 전달하는 예를 읽고 편집 폼에 적용한다.
4. Design Tokens Format Module은 여러 도구 사이에서 토큰을 교환할 때 참고한다. 실습에서는 CSS custom properties로 토큰 역할을 표현한다.

## Sources

- 사용자에게 진행 상황과 결과를 알리고 오류 수정을 돕는 설계 원칙. [Nielsen Norman Group, 10 Usability Heuristics for User Interface Design](https://www.nngroup.com/articles/ten-usability-heuristics/)
- 웹 접근성 성공 기준. [W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 폼 제출 결과와 필드별 오류를 전달하는 방법. [W3C WAI, User Notification](https://www.w3.org/WAI/tutorials/forms/notifications/)
- Design Tokens Community Group의 도구 간 교환 형식. [Design Tokens Format Module 2025.10](https://www.designtokens.org/TR/2025.10/format/)
