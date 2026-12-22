---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

#2217은 DOCX·PPTX·XLSX·PDF 스킬의 가이드와 검증 도구를 갱신했다. 이 노트는 DOCX 가이드와 `skills/docx/scripts/office`의 차트·슬라이드·패키징 변경을 중심으로 본다.

## Why

OOXML 문서는 XML 요소의 형식, 파트 간 관계, 애플리케이션의 해석이 함께 맞아야 한다. 예를 들어 콤보 차트의 막대와 선에 각각 0부터 번호를 매기면 차트 전체에서 `c:order`가 중복될 수 있다. 슬라이드에서 도형만 제거하면 타이밍 트리가 삭제된 도형을 계속 가리킬 수 있다. 문서가 정상적으로 열려도 제목이 다음 문단과 다른 페이지에 놓이거나 목차에 빠질 수 있다.

## 핵심 특징

| 검사 층 | 변경점 | 결과를 읽는 법 |
|---|---|---|
| ZIP 및 OPC | `folder_entries()`가 명시적 디렉터리 엔트리를 열거한다. `safe_extract()`는 기존 symlink·추출 경계 검사에 Windows 경로 anchor 검사를 추가했다. | 추출 경로는 디스크에 풀 위치를, OPC 관계는 패키지 내부에서 참조할 위치를 다룬다. |
| 내부 관계 | `opc_target()`은 percent-decoding 뒤 URI scheme을 판별한다. 외부 관계나 scheme이 있는 대상을 내부 파트 해석에서 제외하고, 역슬래시와 별도 루트의 파트명을 검사한다. `rels_source_part()`는 `removeprefix("./")`로 정확히 한 접두사만 제거한다. | ZIP이 열려도 내부 참조 유효성은 따로 확인해야 한다. |
| PowerPoint 차트 | 기존 stacked label 위치·축 참조 검사에 숫자 표기, `c:order` 중복, `a:prstDash` 허용값 검사가 추가됐다. | 차트의 유한값, 업무 범위, 의도한 시리즈 순서는 별도로 확인한다. |
| PowerPoint 슬라이드 | `lxml` 오류 문자열에서 비정상 좌표·크기와 dash style 패턴을 선별하고 timing의 shape 참조를 XML에서 직접 검사한다. | 스키마 오류 선별 범위는 알려진 메시지 패턴에 의존한다. |
| DOCX 표현 | 제목 레벨별 글꼴·간격·`keepNext`와 목차용 제목 구조를 지정한다. `soffice.py`의 C shim 소스 기록에는 UTF-8이 명시됐다. | PDF와 페이지 이미지에서 배치를 확인하고 대상 경로에서 Word 열기를 따로 확인한다. |

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/04-learning/02-deep-dive|검사 범위 실습]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
