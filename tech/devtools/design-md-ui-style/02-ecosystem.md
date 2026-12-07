---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 접근 | 확인할 수 있는 것 | 적용할 때의 기준 | 근거 |
| --- | --- | --- | --- |
| `DESIGN.md`의 색상·스타일 예시 | 어떤 값을 어떤 역할에 쓰는지 | 새 화면의 선택 기준과 화면 검토 의견을 기록한다. | dossier에 색상·스타일 예시가 나온다. |
| Stitch 모바일 앱 시안 | 특정 모바일 화면에서 요소가 어떻게 보이는지 | 화면의 강조와 배치가 의도대로 전달되는지 살핀다. | dossier에 시안이 나오며, 영상 속 문서와의 연동 여부는 확인되지 않았다. |
| 화면 시안 중심의 기록 | 화면의 배치, 시각적 계층, 요소 상태 | 자주 검토하는 상태를 시안으로 준비하고, 예시에 없는 상태의 규칙은 문서에 적는다. | 적용 방식 비교 |
| Design tokens / CSS custom properties | 구현에서 어떤 이름과 값을 참조하는지 | 코드에서 값을 재사용하고 문서에 각 이름의 사용 조건을 적는다. | 적용 방식 비교 |

## 함께 쓰는 예

1. 목록과 상세 화면의 시안에서 각각 어떤 동작이 가장 먼저 눈에 들어오는지 본다.
2. 문서에서 해당 동작이 `primary-action` 적용 조건을 충족하는지 확인한다.
3. 코드에서 두 화면의 해당 버튼이 같은 역할의 토큰을 참조하는지 확인한다.

## Sources

- Stitch와 DESIGN.md에 관한 Google Labs 공개 글. https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/
- Design Tokens Community Group. https://www.w3.org/community/design-tokens/
- CSS custom properties 적용 예시. https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_cascading_variables/Using_CSS_custom_properties

[[tech/devtools/design-md-ui-style/README|학습 경로]]
