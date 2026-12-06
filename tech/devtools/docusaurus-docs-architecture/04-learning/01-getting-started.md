---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 문서 세 페이지와 sidebar

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

## 1. Classic 사이트 생성

실습용 사이트는 vault 밖의 개발 디렉터리에 만든다. Docusaurus 3.10.2 설치 가이드는 Node.js 20.0 이상을 요구한다. 기존 프로젝트에서 실행할 때는 해당 릴리스의 가이드와 `package.json`을 기준으로 런타임과 스크립트를 확인한다.

```bash
node --version
npx create-docusaurus@3.10.2 docs-lab classic
cd docs-lab
npm run start
```

## 2. 작성과 탐색

`docs/` 바로 아래에 세 파일을 만들고 본문에 표의 작업을 적는다. Classic 템플릿의 기본 docs 경로를 사용하면 다음 URL로 접근할 수 있다.

| 파일 | 문서의 역할 | 기본 URL |
|---|---|---|
| `quickstart.md` | 설치, 첫 요청, 기대 결과 | `/docs/quickstart` |
| `configuration.md` | 옵션과 기본값, 변경 후 적용 방법 | `/docs/configuration` |
| `troubleshooting.md` | 오류 증상, 확인 순서, 복구 방법 | `/docs/troubleshooting` |

Quickstart에서 Configuration으로, Configuration에서 Troubleshooting으로 상대 Markdown 링크를 건다. `docs/`에 실습용 이미지 `first-request.png`를 넣고 Quickstart에서 `![첫 요청 결과](./first-request.png)`로 참조한다. 아래 항목을 기존 sidebar 객체의 `tutorialSidebar` 값으로 지정하면 Classic의 기존 navbar 연결을 활용할 수 있다.

```js
tutorialSidebar: ['quickstart', 'configuration', 'troubleshooting'],
```

`docs/quickstart.md`의 맨 위에 front matter를 추가하고 항목을 하나씩 변경해 본다.

```yaml
---
id: quickstart
title: Quickstart
sidebar_label: 첫 요청
slug: /first-request
---
```

- `title` 변경 후 페이지 제목을, `sidebar_label` 변경 후 탐색 메뉴를 확인한다. 본문에 별도 H1을 둔 경우 화면 제목도 함께 확인한다.
- `slug` 적용 후 `/docs/first-request`로 접속한다. sidebar의 ID는 `quickstart`로 유지된다. 문서 ID를 바꾸는 실험에서는 수동 sidebar의 참조도 함께 수정한다.
- Configuration에서 `[Quickstart](./quickstart.md)`를 추가하고, 빌드 후 변경된 route로 연결되는지 확인한다.

## 3. 정적 빌드 확인

```bash
npm run build
npm run serve
```

- [ ] 정적 미리보기에서 세 페이지를 sidebar 순서대로 연다.
- [ ] `/docs/first-request`에 직접 접속하고 새로고침한다.
- [ ] Markdown 내부 링크와 문서에 삽입한 이미지가 표시되는지 확인한다.

다음 실습에서 버전과 배포 경로가 추가된 상태를 검증한다. [[tech/devtools/docusaurus-docs-architecture/04-learning/02-deep-dive|Deep Dive]]

## Sources

- [Installation](https://docusaurus.io/docs/installation)
- [Create a doc](https://docusaurus.io/docs/create-doc)
- [Sidebar](https://docusaurus.io/docs/sidebar)
- [Deployment](https://docusaurus.io/docs/deployment)
