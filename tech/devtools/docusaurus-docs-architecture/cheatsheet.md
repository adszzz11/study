---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Docusaurus Cheatsheet

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

## CLI

Classic npm 프로젝트의 예시다. 기존 프로젝트에서는 `package.json`의 scripts와 해당 Docusaurus 버전의 가이드를 확인한다.

```bash
npm run start                         # 개발 서버
npm run build                         # build/ 생성
npm run serve                         # 빌드 결과 미리보기
npm run docusaurus docs:version 1.0.0 # 문서와 sidebar 스냅샷 생성
```

## 변경 위치

| 변경 대상 | 편집 위치 |
|---|---|
| 문서 본문 | `docs/`의 `.md`, `.mdx` |
| 문서 ID, 제목, sidebar 레이블, URL 경로 | Front matter의 `id`, `title`, `sidebar_label`, `slug` |
| Sidebar 순서와 그룹 | `sidebars.js` 등 프로젝트 sidebar 설정 |
| Navbar, 배포 경로, preset | `docusaurus.config.js` 등 사이트 설정 |
| 최신 작업본과 발행 스냅샷 | `docs/`, `versioned_docs/`, `versioned_sidebars/`, `versions.json` |
| 다국어 콘텐츠 및 UI 문자열 | 사이트 설정의 `i18n`과 `i18n/` 콘텐츠 |

## 증상별 확인

| 증상 | 먼저 확인할 항목 |
|---|---|
| Sidebar에서 문서를 찾을 수 없다 | 수동 sidebar 목록의 문서 ID, 자동 생성 대상 경로, 현재 문서 버전 |
| 로컬에서는 열리는데 배포 URL에서 404가 난다 | 실제 배포 위치와 `baseUrl`, 호스팅의 경로 처리, 빌드 산출물 |
| 문서는 열리지만 이미지가 깨진다 | 자산 경로가 배포 하위 경로를 반영하는지, 파일이 빌드에 포함됐는지 |
| 개발 서버에서는 동작하는 MDX가 빌드에서 실패한다 | import 경로와 빌드 로그, 초기 렌더링 중 `window` 등 브라우저 전용 API 사용 여부 |
| 버전 전환 후 내용이 예상과 다르다 | URL의 버전, 수정한 파일이 작업본인지 스냅샷인지, 공유 컴포넌트 변경 여부 |

## 배포 전 확인

- [ ] 빌드 로그에서 깨진 링크와 자산 문제를 확인했다.
- [ ] 주요 문서의 직접 접속, 새로고침, 내부 링크, 이미지와 상호작용을 점검했다.
- [ ] 대상 릴리스와 언어로 전환하고 이전 공유 URL과 redirect를 확인했다.

## Sources

- [Installation](https://docusaurus.io/docs/installation)
- [Docs plugin](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-content-docs)
- [Versioning](https://docusaurus.io/docs/versioning)
- [Internationalization](https://docusaurus.io/docs/i18n/introduction)
- [Deployment](https://docusaurus.io/docs/deployment)
