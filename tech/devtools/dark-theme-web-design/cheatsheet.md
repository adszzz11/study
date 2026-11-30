---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 다크 테마 Cheatsheet

| 역할 | 토큰 예시 | 점검 대상 |
|---|---|---|
| 표면 | `--surface-page`, `--surface-card`, `--surface-menu` | 페이지·카드·팝오버의 경계와 중첩 |
| 내용 | `--text-primary`, `--text-muted` | 각 표면 위 제목, 본문, 보조 정보 |
| 컨트롤 경계 | `--border-control` | 컨트롤을 식별하는 데 필요한 경계 |
| 상태 | `--surface-hover`, `--surface-selected`, `--focus-ring` | 선택 표시와 포커스 링의 동시 식별 |

```css
button[aria-pressed="true"] {
  background: var(--surface-selected);
}

button:focus-visible {
  outline: 2px solid var(--focus-ring);
  outline-offset: 2px;
}
```

## 구현·검증 체크리스트

- [ ] 일반 텍스트 **4.5:1**, 큰 텍스트 **3:1** 이상을 실제 배경과 비교한다.
- [ ] 컴포넌트·상태 식별에 필요한 시각 정보 및 의미 전달에 필요한 그래픽은 인접 색상과 **3:1** 이상을 확인한다.
- [ ] 선택, 오류, 경고, 성공은 문구 또는 의미 있는 기호로도 구분한다.
- [ ] `Tab`과 `Shift+Tab`으로 탐색해 포커스 링이 보이고 패널에 가려지지 않는지 확인한다.
- [ ] 색상 토큰을 수정한 뒤 해당 토큰이 쓰이는 표면과 상태의 조합을 다시 측정한다.
- [ ] 테마를 병행하면 시스템 자동 모드와 사용자 지정 모드의 우선순위를 확인하고 기본 폼 컨트롤도 검사한다.

[[tech/devtools/dark-theme-web-design/README|학습 경로]]

## Sources

- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [MDN :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible)
