---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 구현과 산출물 | 완료 기준 |
|---|---|---|
| PR 보안 리뷰 스킬 | 권한 관련 변경을 골라 검토 질문, 적용 범위, 근거 위치, 판정, 미확인 항목을 담은 양식을 작성한다. | 다른 리뷰어가 기록된 근거를 따라 같은 판단을 재검토할 수 있다. |
| 구조도 기반 점검 지도 | 화면·서버·DB 구조도에 사용자 요청과 데이터 흐름을 표시하고 권한 판단이 필요한 연결에 점검 항목을 붙인다. | 각 점검 항목에 대응하는 코드, 설정 또는 테스트 위치가 있다. |
| 점검 결과를 회귀 테스트로 전환 | 유지보수 중인 예제 앱에서 권한 수정과 연결된 테스트를 작성한다. 수정된 보호 조건과 기존 정상 접근을 확인한다. | 권한 없는 요청의 거부와 허용된 요청의 성공이 모두 테스트에서 확인된다. |

PR 보안 리뷰 양식은 [[tech/devtools/software-security-review-skills/cheatsheet|Cheatsheet]]의 기록 항목으로 시작한다. 테스트에 옮길 기대 동작은 [[tech/devtools/software-security-review-skills/04-learning/02-deep-dive|심화 학습]]의 사용자별 표에서 구체화한다.

## Sources

- 코드와 설정을 검토하는 접근법. [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)
- 권한 검증 테스트와 정책 적용 원칙. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

[[tech/devtools/software-security-review-skills/README|소프트웨어 보안 점검 스킬]]
