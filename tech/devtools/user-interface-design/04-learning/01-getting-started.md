---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/user-interface-design/README|사용자 인터페이스 디자인]]

## 설정 상세 화면의 정보 위계

가상의 알림 설정 상세 화면에 제목 `알림 설정`, 현재 값 `알림 간격 15분`, 주요 행동 `편집`을 배치한다. 읽는 순서는 제목 → 현재 값 → 편집으로 정한다.

1. 같은 문구와 요소를 사용해 두 버전을 만든다. A는 제목 크기와 그룹 간격을 조절하고, B는 현재 값과 편집 버튼의 대비·배치를 조절한다.
2. 두 버전을 실제 화면 크기로 준비한다. 가능하면 참가자마다 먼저 보여주는 버전을 바꾸고, 힌트 없이 현재 설정값과 변경하려면 어디를 조작할지 묻는다.
3. 아래 표에 관찰을 기록한다. 현재 값을 잘못 읽었으면 라벨과 값의 그룹을, 편집을 놓쳤으면 버튼의 위치와 주변 대비를 먼저 검토한다. 원인을 좁힐 때는 한 번에 한 속성씩 바꾼다.

| 버전 | 가장 먼저 언급한 요소 | 현재 값 응답 | 첫 조작 시도 | 혼동한 지점 |
|---|---|---|---|---|
| A |  |  |  |  |
| B |  |  |  |  |

## 토큰으로 표현하기

CSS custom properties에 용도를 드러내는 이름을 붙인다. 아래 예시는 설정 화면과 주요 버튼에 적용하는 색상, 글자 크기, 간격의 출발점이다.

```css
:root {
  --color-surface: #f8f9fc;
  --color-text: #172033;
  --color-action: #234ad7;
  --color-on-action: #ffffff;
  --font-size-heading: 1.5rem;
  --space-group: 1rem;
}

.settings {
  background: var(--color-surface);
  color: var(--color-text);
  padding: var(--space-group);
}

.settings h1 {
  font-size: var(--font-size-heading);
}

.settings .primary-action {
  background: var(--color-action);
  color: var(--color-on-action);
}
```

일반 크기 본문과 버튼 텍스트는 각 배경에 대해 4.5:1 이상인지 측정한다. 브라우저에서 Tab으로 이동해 주요 버튼의 포커스가 눈에 보이는지 확인한다.

## Sources

- 텍스트 대비 및 포커스 가시성 기준. [W3C, WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- 도구 간 토큰 교환 형식 참고. [Design Tokens Format Module 2025.10](https://www.designtokens.org/TR/2025.10/format/)
