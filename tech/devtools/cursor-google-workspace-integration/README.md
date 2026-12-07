---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Cursor 플러그인의 Google Workspace 연동

> **한 줄 정의**: Cursor 플러그인을 통해 Gmail, Drive, Calendar, Slides를 개발 작업 흐름에 연결하는 Google Workspace 연동이다.

## Overview

변경 요청은 Gmail 스레드에, 세부 요구사항은 Drive 문서에, 검토 시간은 Calendar에, 발표 자료는 Slides에 있을 수 있다. 개발 중에 관련 원본을 찾아 맥락으로 활용할 수 있다면 앱을 오가며 내용을 복사하고 다시 설명하는 작업을 줄일 수 있다.

영상 00:10에는 네 서비스가 Cursor 연동 대상으로 등장한다. 서비스별 검색·원문 읽기·생성·수정 지원과 인증 방식은 확인되지 않았다. 실습에서는 정확한 원본 선택, 링크나 식별자를 통한 출처 추적, 접근이 제한될 때의 결과 처리를 확인한다.

## Learning Path

- [ ] [[tech/devtools/cursor-google-workspace-integration/01-overview|Overview]]에서 연동의 목적과 개념적 흐름을 살펴본다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/02-ecosystem|Ecosystem]]에서 Workspace 정보를 가져오는 세 가지 경로를 비교한다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/03-references|References]]에서 시연 근거와 공식 참고 문서의 범위를 확인한다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/04-learning/01-getting-started|시작하기]]에서 원본을 아는 항목 하나를 조회한다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/04-learning/02-deep-dive|심화 실습]]에서 후보 충돌, 접근 제한, 쓰기 결과를 검증한다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/05-projects|Projects]]에서 구현 브리프, 회의 메모 또는 슬라이드 초안을 만든다.
- [ ] [[tech/devtools/cursor-google-workspace-integration/cheatsheet|Cheatsheet]]로 프롬프트와 검증 항목을 빠르게 확인한다.

## When To Use

- 구현 전에 여러 Workspace 앱에 흩어진 요구사항과 검토 맥락을 함께 확인할 때
- 같은 프로젝트의 메일·문서·회의를 원본과 대조할 수 있고, 필요한 조회 동작을 설치 환경에서 확인했을 때

## When Not To Use

- 결과에서 원본을 식별할 수 없고, 잘못된 원본을 선택하면 구현 범위나 검토 일정이 바뀔 때
- 조직에서 계정 연결을 허용하지 않거나, 필요한 생성·수정 동작과 권한을 확인할 수 없을 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/zapier/README|Zapier]]는 Workspace 같은 SaaS를 이벤트 기반 워크플로로 연결하는 접근을 다룬다.

## Sources

- 제공 자료의 영상 「Orca가 1위에 오른 주간 GitHub TOP 10」 00:10. 원본 URL은 자료에 포함되어 있지 않다.
- Google Workspace 공식 개발 문서. https://developers.google.com/workspace
- Cursor Marketplace. https://cursor.com/marketplace
