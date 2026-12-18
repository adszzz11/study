---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Generative UI Cheatsheet

```text
Context → UI Spec → Validation → Renderer
                         ↓ 후보 없음
                  검증된 기본 레이아웃
```

| 항목 | 시계 화면에서 확인할 것 |
| --- | --- |
| Context | 시스템 시간, 화면 크기, 표시 설정, 실제 표시 영역의 배경 밝기와 복잡도 |
| UI Spec | 등록된 `Clock`, 허용된 위치·크기·색·투명도, 대비 보정 레이어 |
| Validation | 합성 후 대비, 숫자 잘림, 날짜와 겹침, 확대와 긴 시간 형식 |
| Renderer | 시간 값 갱신과 배치 재계산을 분리하고 통과한 명세를 표시 |
| Fallback | 복잡한 배경과 좁은 화면에서도 시간과 날짜가 읽히는 기본 화면 |

## 생성 범위를 정하는 순서

1. 고정 화면을 밝은 배경, 어두운 배경, 복잡한 배경에서 비교한다.
2. 스타일과 대비 보정 레이어를 바꿔 본다.
3. 스타일만으로 읽기 어려운 경우에 위치 후보를 평가한다.
4. 날짜나 날씨의 배치까지 바꾸면 필수 정보와 축소 순서를 정의한다.

## 비교 체크리스트

- [ ] 같은 배경에서 고정형, 스타일 적응형, 배치 적응형을 비교했다.
- [ ] 읽기 시간, 오독 횟수, 배경 전환 후 위치 탐색 시간을 기록했다.
- [ ] 모든 배치 후보가 실패하는 화면에서 fallback을 확인했다.
- [ ] 시간 갱신 중 숫자 폭이 달라져도 잘림이나 겹침이 발생하지 않는다.

- [[tech/ai/generative-ui-analysis/README|학습 경로]]

## Sources

- 제공 dossier의 아키텍처 및 검증 항목. 원본 URL 미제공.
- W3C WCAG 2.2, Understanding Contrast (Minimum). <https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html>
