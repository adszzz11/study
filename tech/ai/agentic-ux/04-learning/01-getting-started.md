---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/ai/agentic-ux/README|Agentic UX의 상태 표시와 사용자 제어]]

## 컨트롤의 의미 쓰기

| 요소 | 화면 라벨 | 동작 |
|---|---|---|
| 토글 | 자동 평가 | 끄면 이후 자동 평가 시작을 막는다. 진행 중인 평가는 계속된다. |
| 슬라이더 | 알림 기준 강수 확률 0–100% | 변경값은 다음 평가부터 적용된다. |
| 날씨 아이콘 | 입력 강수 확률 60% | 평가에 사용하는 고정 샘플을 나타낸다. |
| 중지 버튼 | 평가 중지 | 현재 작업에 중지를 요청한다. |

## 설정과 상태 모델링

설정 영역에는 자동 평가 켜짐·꺼짐과 기준값을 표시한다. 작업 영역에는 `idle`(대기), `running`(실행 중), `completed`(완료), `failed`(실패), `cancelled`(중지 완료) 중 하나를 표시한다. 평가를 시작하면 적용 기준값도 함께 표시한다.

```text
현재 설정       자동 평가 켜짐 · 다음 평가 기준 70%
진행 중인 평가   입력 강수 확률 60% · 적용 기준 40%
사용자 개입      [평가 중지]
```

## 화면만 보고 예측하기

1. 자동 평가를 시작한 뒤 실행 중 토글을 끈 화면을 보여준다.
2. 사용자에게 현재 평가와 다음 자동 평가에 각각 어떤 변화가 생기는지 설명하도록 한다.
3. 실행 중 슬라이더 값을 바꾼 화면을 보여주고 이번 평가의 적용값과 다음 평가 기준값을 각각 찾을 수 있는지 확인한다.
4. 오해가 생기면 상태 문구나 레이블을 수정한 뒤 같은 흐름을 다시 확인한다.

## Sources

- W3C WAI-ARIA APG — Switch Pattern. https://www.w3.org/WAI/ARIA/apg/patterns/switch/
- W3C WAI-ARIA APG — Slider Pattern. https://www.w3.org/WAI/ARIA/apg/patterns/slider/
- Nielsen Norman Group — Visibility of System Status. https://www.nngroup.com/articles/visibility-system-status/
