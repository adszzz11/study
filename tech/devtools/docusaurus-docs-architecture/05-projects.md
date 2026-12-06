---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 실전 프로젝트

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

| 프로젝트 | 구현 범위 | 완료 기준 |
|---|---|---|
| **오픈소스 SDK 문서** | 설치, 첫 API 호출, 오류 대응, 업그레이드 가이드를 작성하고 릴리스 두 개의 문서를 제공한다. | 독자가 자기 SDK 버전을 선택해 해당 예제를 실행할 수 있다. 공유된 이전 URL도 의도한 페이지로 연결된다. |
| **플랫폼 온보딩 포털** | 계정 설정, 개발 환경, 첫 배포, 장애 대응을 실제 작업 순서에 맞춰 sidebar에 배치한다. | 신규 팀원이 포털을 따라 첫 배포를 마치고, 실패한 단계에서 관련 문제 해결 문서로 이동한다. |
| **제품 문서 이전** | 기존 URL을 대상 URL에 매핑하고 자주 참조되는 페이지부터 이전한다. 경로가 바뀌면 redirect를 검토한다. | 이전에 공유한 주요 URL에서 올바른 콘텐츠에 도달하고 새 페이지의 내부 링크와 이미지가 동작한다. |

## 검수 기록

| 확인 대상 | 남길 증거 |
|---|---|
| SDK 버전별 예제 | SDK 버전, 문서 URL, 실행 명령과 결과 |
| 온보딩 경로 | 첫 배포에 성공한 단계와 오류에서 찾아간 문서 |
| URL 이전 | 기존 URL, 기대 도착 URL, 실제 응답과 도착 페이지 |
| 유지보수 | 지원할 버전·언어, 수정 담당자, 지원 종료 기준 |

호스팅의 redirect 지원과 우선순위는 미리보기 환경에서 확인한다. 검색을 사용한다면 릴리스 전환 및 이전 이후의 결과도 점검한다. [[tech/devtools/docusaurus-docs-architecture/cheatsheet|Cheatsheet]]

## Sources

- [Versioning](https://docusaurus.io/docs/versioning)
- [Sidebar](https://docusaurus.io/docs/sidebar)
- [Deployment](https://docusaurus.io/docs/deployment)
- [Client redirects plugin](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-client-redirects)
