---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/ai/agentic-ux/README|Agentic UX의 상태 표시와 사용자 제어]]

| 항목 | 확인할 질문 | 문구 예시 |
|---|---|---|
| 토글 | 어떤 동작을 허용하며 진행 중인 작업은 어떻게 되는가? | 자동 평가 꺼짐 · 현재 평가는 계속 진행 |
| 슬라이더 | 단위와 변경값의 적용 시점은 언제인가? | 다음 평가의 알림 기준 70% |
| 실행 상태 | 작업이 어디까지 진행됐으며 어떤 기준값을 쓰는가? | 평가 중 · 이번 평가 기준 40% |
| 날씨 아이콘 | 무엇을 나타내는 값인가? | 입력 강수 확률 60% |
| 결과 카드 | 사용자가 입력과 기준값으로 결과를 설명할 수 있는가? | 알림 생성 · 강수 확률 60%가 기준 40% 이상 |
| 중지 상태 | 요청 접수와 실제 중지 완료가 화면에서 구분되는가? | 중지 요청됨 → 중지 완료 |

- [ ] 실행 시작 시 적용값을 저장한다.
- [ ] 실행 중 설정을 바꾸고 작업의 적용값과 현재 설정이 각각 올바른지 확인한다.
- [ ] 실패와 중지 완료를 구분하고 상태 갱신 시 포커스가 유지되는지 확인한다.
- [ ] 사용자가 이번 평가의 결과와 다음 평가의 예상 결과를 설명할 수 있는지 확인한다.

## Sources

- Nielsen Norman Group — Visibility of System Status. https://www.nngroup.com/articles/visibility-system-status/
- Nielsen Norman Group — User Control and Freedom. https://www.nngroup.com/articles/user-control-and-freedom/
- W3C WCAG 2.2 — Understanding Status Messages. https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
