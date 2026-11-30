---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 테마 접근법 비교

| 접근 | 구성 | 적합한 조건 | 검토할 비용 |
|---|---|---|---|
| 다크 전용 | 어두운 팔레트 한 세트를 적용 | 어두운 시각 정체성이 고정된 사이트나 시안 | 중첩 표면, 보조 정보, 모든 상태의 대비를 한 팔레트에서 해결한다 |
| 라이트 전용 | 밝은 팔레트 한 세트를 적용 | 밝은 시각 정체성이 고정된 사이트나 비교 시안 | 밝은 표면 위에서 카드 경계와 보조 정보의 위계를 조정한다 |
| 라이트·다크 병행 | 컴포넌트와 토큰 이름을 공유하고 테마별 값을 정의 | 시스템 선호도나 사용자 설정에 따라 두 테마를 제공하는 제품 | 양쪽 테마의 상태를 검증하고 테마 선택의 우선순위를 정한다 |

## 병행 지원 시 결정할 것

- **시스템 선호도**는 `prefers-color-scheme`으로 읽는다. 컴포넌트에는 동일한 역할 토큰을 사용한다.
- **제품 내 테마 선택**을 제공한다면 사용자 지정 라이트·다크를 시스템 설정보다 우선하고, ‘시스템’ 선택에서는 운영체제 설정을 따르도록 정할 수 있다.
- **기본 컨트롤**은 `color-scheme`을 적용해 브라우저가 그리는 입력창 및 스크롤바의 색상 체계를 현재 테마와 맞춘다. 페이지, 카드 등 작성자 스타일에는 별도로 토큰을 적용한다.

영상에는 어두운 Linear 페이지 한 장면이 제시된다. 제품이 위 세 접근 중 어느 것을 채택했는지는 확인되지 않는다.

[[tech/devtools/dark-theme-web-design/README|학습 경로]]

## Sources

- [MDN prefers-color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/At-rules/@media/prefers-color-scheme)
- [MDN color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme)
