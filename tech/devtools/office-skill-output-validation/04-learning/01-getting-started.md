---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 준비

실습에는 docx로 만든 `report.docx`, 커밋의 DOCX 스킬 스크립트, LibreOffice, Poppler의 `pdftoppm`, Python과 검증 스크립트 의존성이 필요하다. 스크립트 경로는 `skills/docx`에서 실행하는 기준이다.

## 제목 두 레벨과 목차

- `styles.default.heading1`과 `styles.default.heading2` 각각에 `run.font`, `paragraph.spacing.before`·`after`, `paragraph.keepNext`를 지정한다.
- 제목 문단에는 `HeadingLevel.HEADING_1`과 `HeadingLevel.HEADING_2`를 적용한다. 커스텀 제목 스타일을 쓰면 `outlineLevel`을 설정한다.
- 목차를 삽입하고 사용하는 앱에서 목차 필드를 갱신한 뒤 두 레벨이 나타나는지 확인한다. 페이지 끝에 제목이 있는 사례를 만들어 다음 문단과 함께 이동하는지도 살핀다.

## 패키지 검사와 렌더링

```bash
cp report.docx report-review.docx
zipinfo -1 report-review.docx | awk '/\/$/'
# 위에서 디렉터리 엔트리가 출력된 경우에만 실행
zip -d report-review.docx '*/'
zipinfo -1 report-review.docx | awk '/\/$/'
python scripts/office/validate.py report-review.docx
python scripts/office/soffice.py --headless --convert-to pdf report-review.docx
pdftoppm -jpeg -r 100 report-review.pdf page
```

- ZIP 목록에서는 슬래시로 끝나는 명시적 엔트리가 제거됐는지 확인한다. 기존 DOCX의 XML을 편집해 다시 묶는 경우에는 풀어 둔 디렉터리에서 `zip -XrD ../report-repacked.docx .`로 새 산출물을 만든다.
- `page-*.jpg`에서 제목 간격, 페이지 나눔, 이미지 위치와 목차 표시를 검토한다. LibreOffice에서 본 결과와 Word에서 본 결과를 각각 기록한다.
- 실제 전달 경로가 공동 편집 서비스라면 그 경로에서 동일한 DOCX를 열고, 앱 버전과 열기 결과를 기록한다.

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/04-learning/02-deep-dive|심화 실습]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
