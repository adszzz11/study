---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

## 콤보 차트의 시리즈 순서

1. 막대와 선을 포함한 정상 PPTX에서 차트 XML 파트와 생성 옵션을 기록한다.
2. 실습 복사본 하나에는 막대와 선의 `c:order/@val`을 동일한 ASCII 숫자 문자열로 지정한다. 다른 복사본에는 `a:prstDash/@val`을 허용 목록에 없는 값으로 바꾼다. 각 복사본에서 수정은 하나씩만 한다.
3. 각 복사본을 `python scripts/office/validate.py 파일.pptx`로 검사한다. 스크립트는 해당 커밋의 `skills/pptx` 기준이다. 파트, 변경값, 진단, PowerPoint에서 나타난 결과를 기록한다.
4. 생성 코드에서 차트 전체의 `c:order`와 `c:idx`를 0부터 연속 부여하고 의도한 순서를 확인한다. PptxGenJS `lineDash`에는 지원되는 단일 값을 쓴다. 축이 0에서 교차해야 한다면 `c:crosses val="autoZero"`를 사용하고, `c:crossesAt`에는 숫자 교차 위치를 지정한다.

숫자 검사는 지원 태그의 표기 패턴을 대상으로 하며 `NaN`과 `Infinity` 계열도 패턴에 포함한다. 중복 검사는 ASCII 숫자로 된 `c:order`의 문자열을 비교한다. 검사 전에 XML 주석, XML 선언 외의 처리 명령, `mc:Fallback`을 제거한다. 숫자·dash 검사는 `c:extLst`를 건너뛰며 시리즈 탐색은 `extLst`를 제외하고 `AlternateContent`의 첫 분기를 따른다.

## 도형 삭제 후 애니메이션 참조

1. 애니메이션이 있는 슬라이드의 복사본에서 대상 도형을 제거하고 timing을 유지한다.
2. 슬라이드의 `cNvPr/@id` 목록과 `p:timing` 아래 `spTgt`·`bldP`·`bldGraphic`의 `@spid`를 비교한다. 헬퍼는 직접 배치된 timing을 찾고, 없으면 `AlternateContent/Choice`의 timing을 찾는다.
3. 도형을 복원하거나 의도에 맞는 도형으로 참조를 갱신한 뒤 재검사한다. timing 전체를 삭제하는 선택은 해당 슬라이드의 애니메이션을 모두 없앤다. PowerPoint에서 열기와 재생 결과를 함께 확인한다.

| 기록 항목 | 남길 증거 |
|---|---|
| 패키지 및 XSD | 파일명, XML 파트, 검사 결과 |
| 호환성 진단 | 차트 옵션 또는 shape ID, 진단 원문 |
| 렌더링 및 열기 | 앱·버전·경로, 복구 프롬프트, 화면과 재생 결과 |

[[tech/devtools/office-skill-output-validation/README|학습 경로]] · [[tech/devtools/office-skill-output-validation/cheatsheet|Cheatsheet]]

## Sources

- [Update docx, pptx, xlsx, and pdf skills (#2217)](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064)
