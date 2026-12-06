---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

[[tech/devtools/single-html-architecture-diagram/README|단일 HTML 파일로 표현하는 앱 아키텍처 다이어그램]] · [[tech/devtools/single-html-architecture-diagram/04-learning/01-getting-started|메모 앱 예제]]

## 조회와 저장의 책임 분리

조회 서버는 목록을 읽고 저장 서버는 입력을 검증하고 쓴다고 가정한다. DB는 메모 DB 하나를 유지한다.

| 검토 대상 | 변경 전 | 변경 후 |
| --- | --- | --- |
| 조회 요청과 응답 | UI ↔ 메모 API | UI ↔ 조회 API |
| DB 읽기 | 메모 API → 메모 DB | 조회 API → 메모 DB |
| 저장 요청과 응답 | UI ↔ 메모 API | UI ↔ 저장 API |
| DB 쓰기 | 메모 API → 메모 DB | 저장 API → 메모 DB |
| 저장 실패 처리 | 메모 API가 검증 실패·쓰기 실패를 UI에 반환 | 저장 API가 검증 실패·쓰기 실패를 UI에 반환 |

```text
조회: UI → 조회 API → 메모 DB [읽기]
      메모 DB → 조회 API → UI [목록 응답]
저장: UI → 저장 API [입력 검증]
      검증 실패: 저장 API → UI [입력 오류]
      검증 통과: 저장 API → 메모 DB [쓰기]
      메모 DB → 저장 API → UI [저장 완료 또는 저장 오류]
```

1. 기존 API를 조회 API와 저장 API로 나누고 책임 설명을 갱신한다.
2. SVG에서 저장 요청과 쓰기 연결의 라벨을 확인하고, 본문에서 조회와 저장의 요청·응답 경로를 각각 갱신한다.
3. 실제 앱에 적용할 때는 변경 전후의 기준 커밋과 화면 이벤트, 라우트, DB 호출 위치를 기록한다. DB 목적지와 실패 응답이 그대로인 변경도 리뷰에서 확인할 수 있게 기록한다.

## 열람 조건 검증

- **외부 요청.** `script src`, `link href`, `img src`, CSS `url()`과 `@import`, JavaScript `fetch()`에 참조된 리소스를 점검한다. 완전한 오프라인 열람이 목표면 필요한 스타일과 SVG를 문서에 내장하고 시스템 폰트를 사용한다.
- **오프라인.** HTML만 빈 폴더에 복사한다. DevTools의 Network에서 캐시를 끄고 새로고침해 리소스 요청을 확인한다. 네트워크를 끈 뒤 파일을 다시 열어 도형, 라벨, 본문과 선택 기능이 모두 동작하는지 확인한다.
- **작은 화면과 인쇄.** 단계 목록만으로도 관계를 읽을 수 있는지 확인한다. 인쇄 미리보기에서 라벨 잘림과 페이지 분할을 보고 필요하면 `@media print`를 추가한다.
- **선택 기능.** JavaScript로 조회·저장 경로를 강조한다면 키보드로 전환해 보고, 스크립트를 끈 상태에서도 본문의 두 경로를 따라갈 수 있는지 확인한다.

## Sources

- 캐시 비활성화와 오프라인 열람 검증. [Chrome DevTools · Network features reference](https://developer.chrome.com/docs/devtools/network/reference/)
- 인쇄 스타일과 미리보기. [MDN · Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing)
