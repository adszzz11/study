---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 문서 사이트 도구 비교

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

| 도구 | 작성 방식 | 적합한 상황 | 검토할 점 |
|---|---|---|---|
| **Docusaurus** | React, Markdown, MDX | 여러 제품 릴리스의 문서와 React 데모를 함께 제공 | 스냅샷 유지 비용, theme 재정의 범위 |
| **MkDocs** | Python, Markdown, YAML 설정, theme과 plugin | Python 도구 체인에 익숙한 팀의 Markdown 중심 프로젝트 문서 | 필요한 검색·탐색·버전 운영을 지원하는 확장 |
| **VitePress** | Vite, Vue, Markdown | Vue 컴포넌트로 문서 안에 데모를 제공하거나 Vue 도구 체인을 활용 | 릴리스별 산출물 보존, 배포 및 공개 URL 정책 |
| **Sphinx** | Python, reStructuredText 또는 MyST Markdown | API reference 자동 생성과 문서·심볼 간 교차 참조가 중요한 프로젝트 | 작성 문법 학습, 확장 설정 및 유지 비용 |

## 선택 실험

- **작성 방식** — 동일한 Quickstart를 작성해 Markdown 편집, 미리보기, PR 리뷰에 드는 단계를 비교한다.
- **버전 운영** — 이전 SDK 릴리스에서 공유한 문서 URL을 기록하고 두 번째 릴리스 배포 후에도 접근할 수 있는지 비교한다.
- **상호작용** — 설정 두 가지를 선택할 수 있는 데모 하나를 넣어 의존성, 정적 빌드, 키보드 사용성을 비교한다.

Markdown 편집이 대부분인 팀이라면 일상 편집과 리뷰의 비용을 우선한다. 릴리스별 참조 문서와 React 데모를 모두 운영해야 한다면 Docusaurus에서 두 요구를 한 프로젝트로 검증한다. 검색, 버전 관리 확장, 테마의 호환성은 도입할 릴리스 조합에서 확인한다.

## Sources

- [Docusaurus Versioning](https://docusaurus.io/docs/versioning)
- [Docusaurus MDX and React](https://docusaurus.io/docs/markdown-features/react)
- [MkDocs](https://www.mkdocs.org/)
- [VitePress](https://vitepress.dev/guide/what-is-vitepress)
- [Sphinx](https://www.sphinx-doc.org/en/master/)
- [MyST Parser](https://myst-parser.readthedocs.io/en/latest/)
