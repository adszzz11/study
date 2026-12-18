---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Skills 업로드와 출처 추적형 리서치

> **한 줄 정의**: Claude Skills 업로드는 Claude 설정의 Skills 메뉴에서 스킬을 추가하는 절차로, 영상에서는 공개 데이터 기반 출시 검토 자료를 만드는 시연에 이어 소개된다.

## Overview

영상은 소상공인용 AI 회계 패키지의 출시를 검토한다. 공개 데이터로 발표 자료를 요청한 뒤, 차트의 5.9%를 기업 규모, 조사 기간, 미국 인구조사국 출처 링크가 있는 근거 표에 연결하고 출시 권고를 요약한다. 00:42에는 Skills 업로드 진입점을 별도로 안내한다.

재무·회계 분야 AI 사용률은 직원 1~4명 기업에서 **5.9%**, 직원 250명 이상 기업에서 **20.5%**로 **14.6%p** 차이가 난다. 출시 판단에는 구매 의향, 기존 회계 업무 비용, 도입 장벽을 별도로 검증해야 한다.

## Learning Path

- [ ] [[tech/ai/claude-skills-upload/01-overview|Overview]]에서 시연의 작업 흐름과 근거 연결 방식 파악하기
- [ ] [[tech/ai/claude-skills-upload/02-ecosystem|Ecosystem]]에서 Skills, 프롬프트, Spreadsheet 방식 비교하기
- [ ] [[tech/ai/claude-skills-upload/03-references|References]]에서 영상 관찰과 공식 참고 문서 확인하기
- [ ] [[tech/ai/claude-skills-upload/04-learning/01-getting-started|시작하기]]에서 업로드 경로와 5.9% 근거 행 재현하기
- [ ] [[tech/ai/claude-skills-upload/04-learning/02-deep-dive|심화]]에서 출처 누락 표시와 사용률 격차 해석 검증하기
- [ ] [[tech/ai/claude-skills-upload/05-projects|Projects]]에서 출시 검토 덱 작성과 품질 점검 적용하기
- [ ] [[tech/ai/claude-skills-upload/cheatsheet|Cheatsheet]]로 제출 전 점검하기

## When To Use

- 여러 출시 후보를 같은 근거 표와 차트 규칙으로 반복 검토할 때
- 의사결정자가 요약 슬라이드에서 핵심 수치의 조사 조건과 원출처까지 거슬러 올라가야 할 때

## When Not To Use

- 일회성 검토이거나 평가 기준이 자주 바뀌어 요청마다 프롬프트를 조정하는 편이 빠를 때
- 검토자가 원자료와 계산식을 수시로 직접 대조하고 수정해야 할 때. Spreadsheet와 슬라이드 템플릿을 사용한다.
- 시장 수요를 판단하려는데 확보한 근거가 기업 규모별 사용률뿐일 때. 지불 의사와 업무 비용을 추가 조사한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/writing-great-skills/README|Writing Great Skills]]

## Sources

- 제공 dossier의 시연 영상과 미국 인구조사국 원자료는 URL 미확인. [[tech/ai/claude-skills-upload/03-references|출처 상태]]
- Claude Skills 개념을 설명하는 공식 도움말. <https://support.claude.com/en/articles/12512176-what-are-skills>
