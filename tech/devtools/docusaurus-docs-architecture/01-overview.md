---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Docusaurus 개요와 아키텍처

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

## What

Docusaurus는 Node.js에서 콘텐츠를 읽어 정적 HTML과 JavaScript 자산을 생성한다. 최초 페이지는 빌드된 HTML로 제공되고, 브라우저에서 React가 이벤트 처리와 페이지 전환을 이어받는다.

```text
Markdown / MDX + front matter
  → 콘텐츠 플러그인에서 문서와 route 구성
  → theme에서 navbar, sidebar, 문서 본문 렌더링
  → 정적 HTML 및 JavaScript 빌드
  → 정적 호스팅과 브라우저에서 제공
```

## Why

공개 API 문서는 SDK 저장소, 고객 안내, 이슈에서 특정 URL로 직접 참조된다. 문서의 가치는 페이지 수보다 사용자가 맞는 버전을 찾고 작업을 이어갈 수 있는지에 달려 있다. 출시 전에 코드와 문서를 함께 리뷰하고, 출시 시 문서 스냅샷을 검증하면 이전 릴리스 사용자에게 다음 릴리스 설정이 안내되는 문제를 줄일 수 있다.

## Features

| 계층 | 역할 | 설계할 때 볼 점 |
|---|---|---|
| 콘텐츠 | Markdown, MDX와 front matter로 본문, 제목, 문서 식별자를 정의한다. | 복사만 필요한 예제는 코드 블록을 쓰고, 설정 선택에 따라 결과가 바뀌는 예제에 MDX 컴포넌트를 쓴다. |
| 플러그인과 routing | Docs, Blog, Pages가 각각 문서 모음, 게시물, 독립 페이지의 route를 만든다. | 문서 ID와 sidebar 위치, 제목, 공개 URL을 각각 확인한다. |
| Theme과 preset | Theme이 공통 UI를 렌더링하고 preset이 플러그인과 theme 구성을 묶는다. | 설정과 CSS로 가능한 범위를 파악한다. Theme 컴포넌트를 swizzle하면 업그레이드 시 재정의한 컴포넌트도 검토한다. |
| 빌드·배포 | 정적 산출물을 생성해 호스팅한다. | 배포 하위 경로와 `baseUrl`을 맞추고 직접 접속, 새로고침, 자산 로딩을 확인한다. |
| 버전·다국어 | 릴리스별 문서와 sidebar를 보존하고 locale별 콘텐츠와 UI 문자열을 제공한다. | 지원 버전과 locale 조합이 늘면 수정, 번역, 링크 점검 범위도 늘어난다. |

## 운영 기준

- **URL 수명** — sidebar 개편 시 공유된 URL을 보존한다. 경로를 변경해야 하면 이전 URL에서 새 페이지로 연결되는지 실제 호스팅에서 확인한다.
- **지원 범위** — 릴리스 발행 전 지원 기간과 구버전에 반영할 수정 범위를 정한다.
- **검색** — 색인할 버전과 locale을 정하고, 같은 제목의 결과가 섞일 때 버전과 언어를 식별할 수 있는지 확인한다. 검색 제공자의 색인 정책과 호스팅의 redirect 지원은 환경별로 확인한다.

## Sources

- [Docusaurus Introduction](https://docusaurus.io/docs)
- [Plugins](https://docusaurus.io/docs/advanced/plugins)
- [Docs plugin](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-content-docs)
- [Swizzling](https://docusaurus.io/docs/swizzling)
- [Versioning](https://docusaurus.io/docs/versioning)
- [Internationalization](https://docusaurus.io/docs/i18n/introduction)
- [Search](https://docusaurus.io/docs/search)
