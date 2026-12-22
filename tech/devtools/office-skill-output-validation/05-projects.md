---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 보고서 생성 파이프라인

- **입력** — 제목 두 레벨, 갱신 가능한 목차, 페이지 경계 사례를 포함한 DOCX 템플릿.
- **산출물** — 생성 DOCX, ZIP 엔트리 검사와 XSD 결과, 검토용 PDF 및 페이지 이미지.
- **완료 기준** — 목차에 필요한 제목이 포함되고 제목과 다음 문단의 배치를 눈으로 확인한다. 공동 편집이 전달 경로라면 같은 경로로 Word에서 열어 결과를 기록한다.

## 콤보 차트 템플릿 회귀 검사

- **입력** — 막대·선 시리즈의 정상 조합과 실습용 결함 복사본.
- **산출물** — 축 참조, 숫자 설정, dash style, 차트 전체 순서 검사 기록. 실패 메시지에 XML 파트와 생성 옵션을 포함한다.
- **완료 기준** — 정상과 결함 사례를 구분하고, 수정 후 PowerPoint에서 열기와 시리즈 표시 순서를 확인한다.

## 슬라이드 편집기의 애니메이션 참조 점검

- **입력** — 애니메이션 대상 도형을 유지·삭제·교체한 슬라이드.
- **산출물** — 존재하지 않는 shape ID를 가리키는 참조의 슬라이드 파트와 진단.
- **완료 기준** — 유효한 도형으로 복원하거나 참조를 수정한 뒤 검사와 재생이 통과한다. 애니메이션을 의도적으로 제거하는 경우에는 삭제 결과를 재생으로 확인한다.

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/04-learning/01-getting-started|DOCX 실습]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
