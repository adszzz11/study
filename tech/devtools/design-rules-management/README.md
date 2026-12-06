---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# DESIGN.md 기반 프로젝트 디자인 규칙 관리

> **한 줄 정의**: `DESIGN.md`는 프로젝트의 디자인 규칙을 기록하는 파일이다.

## Overview

버튼 배치, 오류 메시지 위치, 빈 상태 처리처럼 여러 화면에서 반복되는 결정을 Markdown에 기록한다. 규칙에 적용 대상, 발동 조건, 기대 결과를 담으면 구현 전에 기준을 찾고 리뷰에서 결과를 확인할 수 있다.

제공 영상은 `DESIGN.md` 모음을 5위로 소개하고 파일의 역할을 설명한다. 이 노트의 문서 구조와 실습은 그 역할을 바탕으로 만든 프로젝트 운영 예시다.

| 구성 | 맡는 역할 |
|---|---|
| `DESIGN.md` / Markdown | 디자인 규칙과 적용 범위를 기록한다. |
| Design token / 공용 component | 합의된 값과 동작을 여러 화면에서 재사용한다. |
| 코드 리뷰 / 테스트 | 재현한 화면과 상호작용을 확인하고 코드로 판별할 수 있는 규칙을 자동 검증한다. |

## Learning Path

- [ ] [[tech/devtools/design-rules-management/01-overview|Overview]] — 반복되는 구현 결정을 규칙으로 기록하는 이유를 이해한다.
- [ ] [[tech/devtools/design-rules-management/02-ecosystem|Ecosystem]] — 기존 화면, 공용 component, 구조 문서의 역할을 비교한다.
- [ ] [[tech/devtools/design-rules-management/03-references|References]] — 영상에서 확인한 내용과 보충 자료를 확인한다.
- [ ] [[tech/devtools/design-rules-management/04-learning/01-getting-started|시작하기]] — 폼 두 개를 비교하고 규칙 하나를 적용한다.
- [ ] [[tech/devtools/design-rules-management/04-learning/02-deep-dive|Deep Dive]] — 상태별 동작과 예외, 적용 시점을 검증한다.
- [ ] [[tech/devtools/design-rules-management/05-projects|Projects]] — 기존 폼과 새 목록 화면에 적용한다.
- [ ] [[tech/devtools/design-rules-management/cheatsheet|Cheatsheet]] — 작성 틀과 리뷰 체크리스트를 활용한다.

## When To Use

- 여러 화면에서 버튼, 간격, 오류 처리의 기준을 반복해서 판단할 때
- 사람이나 coding agent에게 전달하는 작업 요청에 공통 UI 기준을 포함할 때
- 새 규칙을 적용할 화면과 전환 시점을 구현자와 리뷰어가 함께 확인해야 할 때

## When Not To Use

- 아직 화면 목적과 사용자 흐름을 탐색하고 있어 공통 규칙을 합의하기 어려울 때
- 한 화면에서만 발생하는 세부 동작을 해당 기능의 요구사항으로 관리할 수 있을 때
- 동작을 강제하거나 회귀를 탐지해야 하는 경우에는 공용 component, lint, 테스트에서 검증할 항목을 정한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/awsome-design/README|awesome-design-md]] — 공개 DESIGN.md 예시 모음

## Sources

- 제공 dossier의 영상 「12월 6일 GitHub 주간 스타 TOP 5」 00:15 (원본 URL 미확인)
- 공개 DESIGN.md 사례 모음 · [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md)
