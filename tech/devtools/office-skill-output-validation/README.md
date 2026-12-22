---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Office 문서 생성 스킬의 출력 검증과 PowerPoint 호환성

> **한 줄 정의**: Anthropic의 문서 스킬 업데이트 #2217은 OOXML 패키징과 렌더링 지침을 보강하고, PowerPoint에서 열기 실패나 복구 프롬프트를 유발할 수 있는 차트·슬라이드 결함을 탐지하는 검사를 확장했다.

## Overview

DOCX·PPTX·XLSX는 ZIP에 담긴 XML 파트와 관계로 구성된다. ZIP을 읽을 수 있고 XML이 XSD를 통과해도, 대상 앱의 열기 경로와 화면 배치는 별도 확인이 필요하다.

- **패키징** — DOCX의 명시적 ZIP 디렉터리 엔트리를 검사한다. Word 열기 실패가 기록된 경로는 클라우드 공동 편집 서비스다.
- **PowerPoint 호환성** — 차트 숫자 설정, 시리즈 순서, dash style, 슬라이드 애니메이션의 shape ID 참조를 점검한다.
- **렌더링** — DOCX 제목과 목차 구조를 지정하고 LibreOffice PDF 변환과 페이지 이미지로 실제 배치를 살핀다.

## Learning Path

- [ ] [[tech/devtools/office-skill-output-validation/01-overview|Overview]] — 검사 층과 탐지 범위를 이해한다.
- [ ] [[tech/devtools/office-skill-output-validation/02-ecosystem|Ecosystem]] — 생성·검증·렌더링 도구의 역할을 비교한다.
- [ ] [[tech/devtools/office-skill-output-validation/03-references|References]] — 커밋과 근거 파일을 찾는다.
- [ ] [[tech/devtools/office-skill-output-validation/04-learning/01-getting-started|시작하기]] — 제목과 목차가 있는 DOCX를 검사하고 렌더링한다.
- [ ] [[tech/devtools/office-skill-output-validation/04-learning/02-deep-dive|심화 실습]] — 콤보 차트 순서와 애니메이션 참조를 추적한다.
- [ ] [[tech/devtools/office-skill-output-validation/05-projects|Projects]] — 세 가지 작업에 검사를 적용한다.
- [ ] [[tech/devtools/office-skill-output-validation/cheatsheet|Cheatsheet]] — 산출물 전달 전 점검에 활용한다.

## When To Use

- 자동 생성한 DOCX·PPTX를 전달하기 전에 패키징, 검증, 렌더링 결과를 각각 기록할 때
- PPTX 콤보 차트나 슬라이드 편집 후 PowerPoint 복구 프롬프트의 원인을 좁힐 때
- 공동 편집 서비스를 거치는 DOCX의 실제 열기 경로를 점검할 때

## When Not To Use

- XLSX 수식의 계산 정확도나 PDF 양식 동작을 검증할 때는 포맷별 실습과 기준이 필요하다.
- Office 버전과 열기 경로 전반의 호환성을 보증할 때는 해당 환경에서 직접 열어 확인해야 한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/ai/claude/05-skills|Claude Code - Skills]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
