---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

같은 Office 산출물을 만드는 과정에서 각 도구가 제공하는 증거를 비교한다.

| 도구·접근 | 맡는 역할 | 적합한 작업 | 이어서 확인할 부분 |
|---|---|---|---|
| DOCX `styles.default`와 `HeadingLevel.*` | 제목의 모양과 문서 구조를 생성 시 지정 | 보고서 제목과 목차 일관성 | 제목의 페이지 배치와 목차 항목 |
| PptxGenJS | 생성 코드에서 차트와 선의 옵션 지정 | 템플릿에서 축 교차와 dash style 수정 | 생성된 차트 XML과 PowerPoint의 열기·표시 |
| OOXML 직접 편집과 `zip -XrD` | 기존 XML 수정 및 디렉터리 엔트리 없이 재패키징 | 기존 DOCX의 특정 파트 편집 | ZIP 목록, 관계, XSD, 렌더링 |
| `validate.py` 및 PowerPoint 전용 진단 | XSD와 알려진 호환성 결함 검사 | 전달 전 반복 검사와 문제 파트 식별 | 검사에서 선택한 XML 분기와 알려진 오류 패턴 |
| LibreOffice와 `pdftoppm` | PDF 변환과 페이지 이미지 생성 | 제목·차트·페이지 배치 검토 | 대상 Office 앱에서의 열기 결과 |
| Word·PowerPoint | 실제 사용 경로의 동작 확인 | 공동 편집, 복구 프롬프트, 애니메이션 재생 | 앱 버전과 열기 경로를 기록해 재현 조건 확보 |

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/05-projects|적용 프로젝트]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
