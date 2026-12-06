---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Docusaurus 문서 사이트 아키텍처와 적용 기준

> **한 줄 정의**: Docusaurus는 Markdown과 MDX로 작성한 콘텐츠를 React 기반 정적 사이트로 빌드하는 문서 사이트 생성기다.

## Overview

제품 문서가 커지면 독자가 사용 중인 릴리스에 맞는 문서를 찾고, 다음 작업이나 문제 해결 페이지로 이동할 수 있어야 한다. Docusaurus는 URL, sidebar, 공통 레이아웃, 문서 버전을 사이트 전체에서 관리한다. Git으로 문서를 관리하면 코드와 사용법을 같은 pull request에서 검토하고 검토한 소스로 정적 사이트를 배포할 수 있다.

| 영역 | 기술과 역할 |
|---|---|
| 작성 | Markdown, MDX, front matter로 본문과 메타데이터 관리 |
| 사이트 구성 | React, 콘텐츠 플러그인, theme, preset으로 경로와 탐색 UI 구성 |
| 빌드·배포 | Node.js 환경에서 정적 자산을 빌드하고 정적 호스팅에 배포 |
| 운영 | 릴리스별 문서, 공개 URL, 내부 링크, 번역 관리 |

## Learning Path

- [ ] [[tech/devtools/docusaurus-docs-architecture/01-overview|Overview]]에서 콘텐츠가 URL과 페이지로 바뀌는 흐름을 정리한다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/02-ecosystem|Ecosystem]]에서 팀의 작성 환경과 릴리스 정책에 맞는 도구를 비교한다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/03-references|References]]에서 사용할 릴리스의 공식 가이드를 찾는다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/04-learning/01-getting-started|시작하기]]에서 문서 세 페이지와 sidebar를 만든다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/04-learning/02-deep-dive|Deep Dive]]에서 MDX, 문서 스냅샷, 배포 경로를 실습한다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/05-projects|Projects]]에서 실제 운영 요구를 반영한 프로젝트를 고른다.
- [ ] [[tech/devtools/docusaurus-docs-architecture/cheatsheet|Cheatsheet]]로 빌드와 배포를 점검한다.

## When To Use

- SDK나 제품의 여러 릴리스를 함께 지원하고 사용자가 자신의 버전 문서로 바로 이동해야 할 때
- 코드와 사용법의 변경을 Git에서 함께 검토하고 정적 호스팅으로 배포할 때
- 여러 문서에 일관된 탐색 구조를 두고 일부 페이지에 React 기반 예제를 넣을 때

## When Not To Use

- 문서가 소수의 Markdown 페이지로 충분하고 버전, 공통 탐색 UI, 상호작용 요구가 낮을 때
- 주된 요구가 사용자별 권한, 비공개 데이터 조회, 실시간 편집처럼 서버에서 처리하는 기능일 때
- Python API reference 자동 생성과 심볼 단위 교차 참조가 작성 과정의 중심일 때 Sphinx를 우선 비교한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- 개발자 포털에서 문서를 제공하는 방식과 비교한다. [[tech/devtools/backstage-io/README|Backstage]]

## Sources

- [Docusaurus Introduction](https://docusaurus.io/docs)
- [Docusaurus Versioning](https://docusaurus.io/docs/versioning)
- [Docusaurus Deployment](https://docusaurus.io/docs/deployment)
