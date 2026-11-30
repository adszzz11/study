---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 · 대비와 상태 겹침

## 전경색과 실제 배경색

WCAG 2.2 AA에서 일반 텍스트는 최소 **4.5:1**, 큰 텍스트는 최소 **3:1**을 기준으로 확인한다. 큰 텍스트의 기준은 18pt 이상 또는 굵은 14pt 이상이다. 활성 UI 컴포넌트와 그 상태를 식별하는 데 필요한 시각 정보 및 의미 전달에 필요한 그래픽은 인접 색상과 최소 **3:1** 대비를 확인한다. 장식용 테두리까지 같은 기준을 일괄 적용할 필요는 없다.

| 전경 | 실제 배경 또는 인접 색상 | 확인 방법 |
|---|---|---|
| 보조 텍스트 | 페이지, 카드, 메뉴, 선택된 행 | 각 표면에 표시한 뒤 일반 텍스트 대비를 각각 측정한다 |
| 입력창 경계선 | 입력창이 놓인 표면 | 경계선에 의존해 입력창을 식별하는 경우 인접 색상과 비교한다 |
| 포커스 링 | 링 안쪽과 바깥쪽에 실제로 닿는 색 | 링 위치를 확인하고 `Tab`으로 메뉴나 패널에 가려지는지 점검한다 |
| 상태 아이콘 | 상태 배지나 행 배경 | 의미 전달에 필요한 아이콘의 대비를 측정하고 문구도 표시한다 |

반투명 색과 겹치는 표면은 최종 합성된 색으로 확인한다. 한 표면에서 대비가 부족하면 공통 토큰을 바꿔 모든 조합을 다시 측정하거나, 해당 표면에서 별도 역할이 필요한지 판단한다.

## 라이트·다크 적용 순서

시작하기의 팔레트를 `[data-theme="dark"]`에도 적용하고, 라이트 기본값을 둔다. 시스템 모드는 `data-theme` 속성을 제거해 표현한다. 아래는 표면과 브라우저 기본 UI에 적용하는 패턴이다. 나머지 텍스트, 경계선, 상태 토큰에도 같은 규칙을 적용한다.

```css
:root {
  color-scheme: light;
  --surface-page: #f5f7fb;
}

@media (prefers-color-scheme: dark) {
  :root:not([data-theme]) {
    color-scheme: dark;
    --surface-page: #12151c;
  }
}

:root[data-theme="dark"] {
  color-scheme: dark;
  --surface-page: #12151c;
}
```

## 상태 겹침 검증

- 선택된 행에 `Tab`으로 들어가 체크 표시나 상태 문구와 포커스 링을 동시에 확인한다.
- 포인터를 선택된 행 위로 옮겨 선택 표시가 유지되는지 확인한다.
- 상세 패널을 연 상태에서 키보드로 이동하고, 포커스가 패널에 가려지면 표시 위치나 포커스 이동을 점검한다.
- 비활성 버튼은 `disabled`의 기본 동작을 사용하고, 다음 행동에 필요한 안내 문구는 버튼 옆에 표시한다.
- 개발자 도구에서 시스템 라이트·다크를 바꿔 자동 모드가 따라가는지, 명시적으로 고른 테마는 유지되는지 확인한다.

[[tech/devtools/dark-theme-web-design/README|학습 경로]]

## Sources

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme)
- [MDN color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme)
