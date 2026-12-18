---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Generative UI 참고자료

## 장면 자료

제공 dossier는 「2027 UI/UX 트렌드 미리보기」의 00:07 장면을 요약한다. 잎과 꽃 위로 보이는 반투명 시계 숫자가 관찰의 근거다. 원본 URL은 제공되지 않았다. 입력, UI Spec, 검증 규칙, fallback은 이 화면을 바탕으로 만든 설계 제안이다.

## 읽는 순서

| 자료 | 확인할 내용 | 실습에서 연결할 부분 |
| --- | --- | --- |
| W3C WCAG 2.2 Contrast (Minimum) | 텍스트와 배경의 대비 기준, 글자 크기에 따른 예외 | 배경과 합성된 숫자 및 날짜의 대비 |
| Vercel AI SDK Generative User Interfaces | tool 결과를 UI 컴포넌트에 매핑하는 흐름 | 입력 해석과 컴포넌트 렌더링의 경계 |
| A2UI 프로젝트 | 선언형 UI 데이터와 클라이언트 컴포넌트 카탈로그 | 허용된 컴포넌트를 명세에 표현하는 방식 |
| Apple HIG Materials | 배경과 전경을 조합할 때 재질이 맡는 역할 | 반투명 숫자와 대비 보정 레이어의 조합 |

- [[tech/ai/generative-ui-analysis/README|학습 경로]]

## Sources

- 제공 dossier의 「2027 UI/UX 트렌드 미리보기」 00:07 장면 설명. 원본 URL 미제공.
- W3C WCAG 2.2, Understanding Contrast (Minimum). <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
- Vercel AI SDK, Generative User Interfaces. <https://ai-sdk.dev/docs/ai-sdk-ui/generative-user-interfaces>
- A2UI 프로젝트. <https://github.com/google/A2UI>
- Apple Human Interface Guidelines, Materials. <https://developer.apple.com/design/human-interface-guidelines/materials>
