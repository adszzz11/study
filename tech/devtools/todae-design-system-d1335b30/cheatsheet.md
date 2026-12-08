---
date: 2026-09-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 필요한 작업 | 먼저 볼 항목 | 확인할 점 |
|---|---|---|
| 공통 색상·간격 변경 | DTCG tokens, Playground | 변경이 적용되는 부품과 상태 |
| 화면 단위 스타일 조정 | CSS layers | 우선순위와 적용 범위 |
| 키보드 탐색과 포커스 이동 | `useRovingFocus`, `useFocusHandoff`, `useModalLayer` | 방향키 처리, 닫기 후 포커스 복귀 |
| 자체 마크업에 선택 동작 연결 | `useCombobox` | 접근성 이름, 강조 옵션, 확정된 값 |
| 필터와 결과 조합 | `Filter bar`, `Data table`, `Pagination`, `EmptyState` | 읽기 조건과 페이지 상태의 일치, 빈 결과에서의 복구 |
| 날짜·시간·숫자 입출력 | Utilities | 표시 문자열과 저장 값 사이의 변환 |

- 공통 마크업과 동작은 Components로 시작한다. 필요한 인터랙션만 가져올 때는 headless hooks를 살핀다.
- 여러 부품을 묶는 제품 흐름은 recipe에서 출발한다. 조회 조건, 권한, 저장과 실패 처리 정책은 앱에서 정한다.
- 배포 표기에는 MIT와 수집본 버전 `0.13.0`이 포함된다.

[[tech/devtools/todae-design-system-d1335b30/README|Todae 디자인 시스템 기반]]

## Sources

- [Todae 한국어 랜딩 페이지](https://todae.omsoo.design/ko)
