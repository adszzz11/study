---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 항목 | 영상 요약에서 확인되는 내용 | 보안 리뷰에서 참고할 부분 |
|---|---|---|
| Claude-BugHunter | 주간 2위로 소개되며 스킬 85개와 보안 전문가의 점검 방식을 강조한다. | 반복되는 리뷰 절차를 스킬 단위로 구성하는 사례다. |
| DESIGN.md 모음 | 프로젝트의 디자인 규칙을 파일로 관리한다. | 팀의 보안 리뷰 기준을 파일에 명시하는 방식에 응용할 수 있다. |
| diagram-design | 화면·서버·DB 구조를 단일 HTML 구조도로 표현한다. | 데이터 흐름과 검토할 경계를 찾는 데 쓰고, 보호 조건은 코드와 설정에서 확인한다. |
| Orca | 로그인 버그 수정 요청에 봇이 테스트까지 완료했다고 답한다. | 리뷰 결과를 수정과 테스트로 이어가는 흐름을 보여준다. 예시의 테스트 범위와 결과는 요약에서 확인하기 어렵다. |
| Superpowers | 주간 3위로 소개된다. | 기능 설명이 제공되지 않아 보안 점검 관점의 비교를 보류한다. |

예를 들어 문서 공유 PR에서는 구조도로 요청과 데이터의 이동을 파악하고, 보안 리뷰 스킬로 공유 권한 판단의 코드 근거를 남긴다. 팀 문서에는 반복 점검 기준을 기록하고, 수정 작업에는 해당 조건을 검증하는 테스트를 포함한다.

## Sources

- 각 항목의 영상 소개는 제공 dossier의 ‘12월 6일 GitHub 주간 스타 TOP 5’ 수집 요약에 근거한다. 원본 URL은 확인되지 않았다.
- 코드 검토의 범위와 근거 수집에 관한 보충 자료. [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)

[[tech/devtools/software-security-review-skills/README|소프트웨어 보안 점검 스킬]]
