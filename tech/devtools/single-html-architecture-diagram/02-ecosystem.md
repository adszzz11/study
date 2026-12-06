---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/single-html-architecture-diagram/README|단일 HTML 파일로 표현하는 앱 아키텍처 다이어그램]]

같은 앱이라도 독자가 검토할 내용과 열람 환경에 따라 전달 형식이 달라진다. 아래 표는 표현 형식별 선택 기준을 정리한다.

| 표현 방식 | 적합한 상황 | 확인할 조건 |
| --- | --- | --- |
| 단일 HTML | 브라우저에서 구조도와 설명을 함께 읽거나 경로를 강조한다. | 외부 리소스 요청, 좁은 화면 가독성, 인쇄 결과 |
| 텍스트 기반 다이어그램, 예를 들어 Mermaid | 코드와 함께 구조 변경을 줄 단위로 리뷰한다. | 편집자와 독자가 사용하는 렌더러 지원 |
| 정적 이미지 또는 PDF | 고정 구도의 구조도를 첨부하거나 배포한다. | 수정할 원본, 재내보내기 방식, 축소 시 라벨 크기 |
| 구성 요소 표와 흐름 설명 | 요소가 적어 책임과 처리 순서를 문장으로 빠르게 전달한다. | 화면 여러 개가 같은 서버와 데이터를 공유할 때 관계를 설명하는 데 드는 분량 |

저장 API 분리를 리뷰한다면 코드 변경과 연결선 변경을 함께 비교할 수 있는 텍스트 원본이 편하다. 같은 변경을 비개발자와 검토할 때는 HTML 안에서 변경 전후 흐름, 실패 응답, 책임 표를 함께 읽을 수 있다. 회의록에 고정 구도로 붙여야 한다면 인쇄 결과를 확인한 PDF를 첨부한다.

## Sources

- 텍스트로 정의하는 다이어그램의 예. [Mermaid · Introduction](https://mermaid.js.org/intro/)
- HTML 문서의 인쇄 스타일. [MDN · Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing)
