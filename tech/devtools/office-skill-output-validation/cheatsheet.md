---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 증상 또는 확인 항목 | 먼저 볼 곳 | 조치 및 검증 |
|---|---|---|
| 공동 편집 경로에서 Word 열기 실패 | `zipinfo -1`의 디렉터리 엔트리 | 복사본에서 엔트리 제거 후 같은 경로로 다시 열기 |
| DOCX 목차에서 제목 누락 | `HeadingLevel.*`, 커스텀 `outlineLevel` | 제목 구조를 바로잡고 목차 갱신 |
| 제목만 페이지 끝에 배치 | 제목 레벨별 `paragraph.keepNext` | 스타일 수정 후 PDF 페이지 검토 |
| 콤보 차트에서 복구 프롬프트 | `c:order`, `c:idx`, 축 참조 | 차트 전체의 순서와 생성 옵션 확인 |
| 잘못된 축 교차 설정 | `c:crossesAt`, `c:crosses` | 숫자 위치 또는 `c:crosses val="autoZero"` 선택 |
| 차트의 dash 오류 | `a:prstDash/@val`, PptxGenJS `lineDash` | 지원하는 단일 값을 적용하고 재생성 |
| 도형 삭제 후 복구 프롬프트 | `p:timing`의 `spid`와 `cNvPr/@id` | 도형 복원 또는 참조 수정 후 열기와 재생 확인 |

- [ ] ZIP 및 OPC 검사 결과를 남겼다.
- [ ] XSD 및 PowerPoint 진단에서 어떤 파트를 검사했는지 기록했다.
- [ ] 자동 수정을 썼다면 복사본에 실제 저장됐는지 확인하고 저장된 파일을 다시 검사했다.
- [ ] 렌더링과 대상 Office 앱 열기 결과를 각각 남겼다.

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/04-learning/02-deep-dive|진단 실습]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
