---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 단일 HTML 파일로 표현하는 앱 아키텍처 다이어그램

> **한 줄 정의**: 화면, 서버, 데이터베이스의 역할과 관계를 하나의 HTML 파일로 전달하는 앱 구조도다.

## Overview

영상 「12월 6일 GitHub 주간 스타 TOP 5」의 00:20 부근에서 4위로 소개된 `diagram-design`은 화면·서버·데이터베이스를 HTML 파일 하나로 보여주는 사례다. 제공된 영상 자료에서 확인할 수 있는 범위는 산출물 형식과 구성 요소까지다.

- HTML 본문에 구성 요소의 이름과 책임을 쓰고 CSS로 배치한다.
- 연결선은 인라인 SVG로 표현할 수 있다. 경로 선택이나 강조가 필요하면 JavaScript를 추가할 수 있다.
- 단일 파일은 배포 단위를 뜻한다. 오프라인 열람이 필요하면 외부 리소스 참조를 점검하고 네트워크를 끈 상태에서 다시 연다.

## Learning Path

- [ ] [[tech/devtools/single-html-architecture-diagram/01-overview|Overview]] — 화면·서버·데이터베이스의 책임과 연결을 정리한다.
- [ ] [[tech/devtools/single-html-architecture-diagram/02-ecosystem|Ecosystem]] — 리뷰와 배포 목적에 맞는 표현 형식을 고른다.
- [ ] [[tech/devtools/single-html-architecture-diagram/03-references|References]] — 영상에서 확인된 범위와 구현 참고 자료를 확인한다.
- [ ] [[tech/devtools/single-html-architecture-diagram/04-learning/01-getting-started|시작하기]] — 메모 조회와 저장 흐름을 HTML 하나로 표현한다.
- [ ] [[tech/devtools/single-html-architecture-diagram/04-learning/02-deep-dive|Deep Dive]] — 조회·저장 서버 분리를 반영하고 전달 조건을 검증한다.
- [ ] [[tech/devtools/single-html-architecture-diagram/05-projects|Projects]] — 온보딩, 변경 리뷰, 장애 대응에 적용한다.
- [ ] [[tech/devtools/single-html-architecture-diagram/cheatsheet|Cheatsheet]] — 공유 전 점검 항목을 확인한다.

## When To Use

- 신규 팀원이 핵심 화면에서 요청을 처리하는 서버와 데이터 접근 위치를 찾아야 할 때
- 저장 경로 변경을 리뷰하며 쓰기 주체, 데이터 목적지, 실패 응답을 함께 설명할 때
- 브라우저에서 구조도와 설명을 한 문서로 공유하고 필요에 따라 흐름을 강조할 때

## When Not To Use

- 구성 요소와 연결이 적어 표와 처리 순서만으로 같은 질문에 답할 수 있을 때
- Git diff에서 구성 요소와 연결의 변경을 추적하는 일이 우선일 때. 텍스트 기반 다이어그램을 검토한다.
- 독자가 고정된 구도의 첨부물을 요구할 때. SVG 이미지나 PDF가 맞는지 확인한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/github-cathrynlavery-diagram-design/README|diagram-design 도구 학습 노트]]

## Sources

- 제공된 dossier에 인용된 「12월 6일 GitHub 주간 스타 TOP 5」, 00:20 부근. 원본 영상 URL은 dossier에 없다.
- 도구의 공개 문서와 예제. [cathrynlavery/diagram-design · GitHub](https://github.com/cathrynlavery/diagram-design)
- HTML에 SVG를 넣는 방법. [MDN · SVG in HTML](https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_in_HTML)
- 오프라인 상태와 요청을 확인하는 방법. [Chrome DevTools · Network features reference](https://developer.chrome.com/docs/devtools/network/reference/)
