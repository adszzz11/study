---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 다크 테마의 시각적 위계

## What

제공된 영상 장면 요약에 따르면 00:08에 3위로 소개된 Emil Kowalski의 이름 위에 어두운 Linear 웹페이지가 보인다. 1위로 소개된 Benji Taylor의 장면에는 여러 인터페이스를 모은 콜라주가 등장한다. Linear 장면은 어두운 명도 구성의 시각적 사례다. 테마 전환 지원, 접근성, CSS 구현 방식은 이 캡처만으로 확인할 수 없다.

## Why

페이지와 카드에는 영역의 경계가, 본문과 보조 정보에는 읽는 순서가, 버튼과 링크에는 조작 가능성이 드러나야 한다. 페이지와 카드의 명도가 비슷할 때는 여백과 경계선으로 영역을 구분해 본다. 카드 배경을 밝게 조정한다면 그 위의 보조 텍스트와 아이콘 대비도 다시 측정한다. 바뀐 표면이 여러 요소의 실제 배경이 되기 때문이다.

## 핵심 특징

| 계층 | 설계 대상 | 점검할 관계 |
|---|---|---|
| 표면 | 페이지, 카드, 메뉴, 모달 | 색상, 경계선, 여백으로 중첩된 영역의 경계와 앞뒤를 구분할 수 있는가 |
| 콘텐츠 | 제목, 본문, 보조 텍스트, 아이콘 | 중요도와 읽는 순서가 드러나고 각 요소가 실제 배경 위에서 읽히는가 |
| 상호작용 | `default`, `hover`, `focus`, `selected`, `disabled` | 선택된 행에 키보드 포커스가 놓여도 두 상태를 동시에 알아볼 수 있는가 |
| 피드백 | 오류, 경고, 성공 | 색상과 함께 문구나 아이콘으로 의미를 파악할 수 있는가 |

## Semantic design token

`--surface-page`, `--surface-card`, `--text-primary`, `--text-muted`, `--focus-ring`은 실습용 토큰이다. 컴포넌트는 역할 이름을 참조하고, 테마는 그 역할에 해당하는 색상값을 지정한다. 표면색이 달라지면 같은 `--text-muted`도 페이지, 카드, 선택된 행에서 각각 검토한다. 포커스 링은 실제로 맞닿는 안쪽과 바깥쪽 색을 확인한다.

[[tech/devtools/dark-theme-web-design/README|학습 경로]]

## Sources

- 제공 dossier의 영상 「미국 디자이너들이 뽑은 디자이너 TOP 3」 장면 요약. 원본 URL 미제공.
- [MDN CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [W3C WCAG 2.2](https://www.w3.org/TR/WCAG22/)
