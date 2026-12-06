---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 소프트웨어 보안 점검 스킬

> **한 줄 정의**: 소프트웨어 보안 점검 스킬은 코드와 관련 자료를 검토할 때 보안 관점의 질문, 근거 수집 방법, 결과 보고 기준을 재사용할 수 있게 정리한 절차다.

## Overview

제공된 영상 요약에 따르면, 00:35에 소개된 주간 순위 2위 Claude-BugHunter는 스킬 85개와 보안 전문가의 점검 방식을 강조했다. 이 사례에서 착안해 보안 리뷰를 질문, 필요 근거, 판정 조건, 보고 항목으로 나누는 방법을 다룬다. 영상에 나온 스킬 수는 소개 당시의 규모이며, 점검 범위와 품질을 평가하려면 실제 적용 사례가 필요하다.

PR의 Git diff와 관련 코드·설정·테스트에서 권한 판단의 근거를 찾는다. 리뷰에는 적용 범위와 판단 근거, 영향 조건, 미확인 항목을 기록한다. 수정 후에는 허용된 요청과 거부되어야 할 요청을 함께 확인한다.

## Learning Path

- [ ] [[tech/devtools/software-security-review-skills/01-overview|Overview]]에서 점검 단위와 판정 흐름을 익힌다.
- [ ] [[tech/devtools/software-security-review-skills/02-ecosystem|Ecosystem]]에서 문서화, 구조 파악, 작업 실행 도구의 역할을 비교한다.
- [ ] [[tech/devtools/software-security-review-skills/03-references|References]]에서 영상 요약과 실습에 쓰는 공식 자료를 확인한다.
- [ ] [[tech/devtools/software-security-review-skills/04-learning/01-getting-started|시작하기]]에서 인증과 인가의 근거를 찾는다.
- [ ] [[tech/devtools/software-security-review-skills/04-learning/02-deep-dive|심화 학습]]에서 여러 진입점을 대조하고 검토 조건을 테스트에 연결한다.
- [ ] [[tech/devtools/software-security-review-skills/05-projects|Projects]]에서 PR 리뷰 양식과 점검 지도를 만든다.
- [ ] [[tech/devtools/software-security-review-skills/cheatsheet|Cheatsheet]]를 사용해 리뷰 기록을 작성한다.

## When To Use

- PR이 접근 권한이나 데이터 경계를 바꿀 때 필요한 검토 질문을 고른다.
- 팀에서 반복하는 보안 리뷰 기준을 문서화하고 다른 리뷰어가 판정을 재검토할 수 있게 한다.
- 수정 후에도 권한 있는 사용자의 정상 동작이 유지되는지 확인한다.

## When Not To Use

- 시스템 전체의 보안 감사나 인증이 필요한 경우에는 그 범위에 맞는 별도 평가가 필요하다.
- 핵심 정책이나 설정이 빠진 경우에는 해당 항목을 미확인으로 기록하고 판정에 필요한 자료를 요청한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/usability-accessibility-security-testing/README|Usability·Accessibility·Security testing]]

## Sources

- 제공 dossier의 ‘12월 6일 GitHub 주간 스타 TOP 5’ 00:35 수집 요약. 원본 URL은 확인되지 않았다.
- 변경 중심의 보안 코드 리뷰 절차. [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)
- 요청별 인가 확인과 접근 제어 테스트. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
