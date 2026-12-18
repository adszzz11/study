---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## 영상 속 비교

| 비교 축 | Liquid Glass | Material 3 Expressive | 제공 요약에서 판단할 수 있는 범위 |
|---|---|---|---|
| 화면 유형 | 잠금 화면 비교에 등장 | 같은 비교에 등장 | 화면 유형이 같아 시각 확인 과업을 공통으로 정할 수 있다. |
| 배경 사진 | 어떤 사진인지 미기재 | 어떤 사진인지 미기재 | 자동차와 강아지 사진이 등장하며, 사진 차이가 관찰에 영향을 줄 수 있다. |
| 정보 위계와 가독성 | 크기·위치·대비 세부 정보 미기재 | 크기·위치·대비 세부 정보 미기재 | 읽기 시간과 오독의 차이는 측정이 필요하다. |
| 재질과 모션 | 효과·동작 미기재 | 효과·동작 미기재 | 정적 경계 처리와 상태 전환 효과는 별도 관찰이 필요하다. |
| 구현 생태계 | API·도구·지원 범위 미기재 | API·도구·지원 범위 미기재 | 도입 비용, 호환성, 성능은 공식 문서와 기기 테스트가 필요하다. |

## 프로토타입 대안

| 처리 | 적용 방식 | 확인할 점 |
|---|---|---|
| 직접 오버레이 | 사진 위에 글자를 놓는다. | 사진이 넓게 보인다. 글자 뒤가 밝거나 복잡할 때 오독이 생기는지 본다. |
| `scrim` | 시각 뒤에 반투명 어두운 레이어를 둔다. | 대비가 개선되는 범위와 그 영역에서 줄어드는 사진 디테일을 본다. |
| 단색 `surface` | 시각의 배경을 불투명한 단색 패널로 만든다. | 글자 영역의 대비를 일정하게 관리하고, 패널이 피사체를 얼마나 가리는지 본다. |

세 처리는 사진과 정보를 분리하는 정도를 실험하기 위한 시안이다. 두 플랫폼의 구현 지침을 적용하려면 [[tech/devtools/liquid-glass-material-expressive/03-references|References]]에 있는 자체 설계 자료를 확인한다.

[[tech/devtools/liquid-glass-material-expressive/README|학습 경로]]

## Sources

- 제공된 영상 요약 「2027 UI/UX 트렌드 미리보기」의 비교 구간 00:24, 00:29. 원본 URL 미제공.
- 플랫폼별 설계 맥락을 살펴볼 공식 자료. [Apple Developer · Liquid Glass](https://developer.apple.com/documentation/technologyoverviews/liquid-glass) · [Google Material Design · Building with M3 Expressive](https://m3.material.io/blog/building-with-m3-expressive)
