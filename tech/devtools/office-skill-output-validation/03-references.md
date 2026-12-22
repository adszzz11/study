---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 커밋 범위

#2217은 36개 파일에 3,273줄을 추가하고 622줄을 삭제했다. 아래 읽기 순서는 DOCX 가이드와 공용 Office 헬퍼의 DOCX 사본을 기준으로 한다. 커밋의 변경 목록에는 PPTX의 `apply_theme.js`·`add_slide.py`·`slide_text.py`, XLSX의 `recalc.py`, PDF의 `FORMS.md`·`REFERENCE.md`도 포함된다. 이 학습 노트에는 해당 파일들의 동작 평가나 네 포맷의 실행 테스트 결과를 담지 않았다.

| 읽을 파일 | 찾을 내용 |
|---|---|
| `skills/docx/SKILL.md` | 제목·목차, ZIP 디렉터리 엔트리, PDF와 페이지 이미지 검토 |
| `skills/docx/scripts/office/helpers/__init__.py` | `opc_target()`, `safe_extract()`, `folder_entries()` |
| `skills/docx/scripts/office/helpers/pptx_chart.py` | 차트의 숫자 표기, 시리즈 순서, dash style과 검사 분기 |
| `skills/docx/scripts/office/helpers/pptx_slide.py` | XSD 오류 메시지 선별과 누락된 shape 참조 |
| `skills/docx/scripts/office/validate.py` | packed 파일의 디렉터리 엔트리 안내와 `--auto-repair` 재패키징 |

[[tech/devtools/office-skill-output-validation/README|학습 경로]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
