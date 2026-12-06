---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 학습

## 같은 정책이 적용되는 범위 확인

비공개 문서의 개별 조회와 목록 조회에서 진입점, 사용자 판단, 인가 조건, 반환 동작을 연결한다. 개별 조회에서 문서별 정책을 확인했다면 목록에도 동일한 읽기 범위가 적용되는지 확인한다. 조회 결과를 제한하는 조건이 설정에 의존하면 실제 적용되는 정책의 위치를 기록한다.

| 테스트 사용자 | 개별 조회 기대 결과 | 목록 조회 기대 결과 |
|---|---|---|
| 소유자 | 자신의 문서를 읽을 수 있다. | 자신의 문서가 목록에 포함된다. |
| 로그인한 비소유자 | 앱의 정책에 따라 거부된다. | 해당 문서가 목록에 포함되지 않는다. |
| 비로그인 사용자 | 인증이 필요한 조회를 거부한다. | 인증이 필요한 조회를 거부한다. |

## 리뷰 결과를 회귀 테스트로 연결

- 테스트 fixture에 소유자, 비소유자, 비공개 문서를 둔다. 목록 테스트에는 비소유자가 읽을 수 있는 자기 문서도 넣어 목록이 정상적으로 작동하는지 확인한다.
- 승인된 내장 테스트 환경에서 수정한 코드의 기대 동작을 검증한다. 거부 응답뿐 아니라 보호 대상 내용이 반환되지 않는지 확인한다.
- 테스트 결과를 정책 근거와 연결한다. 자료가 빠진 경우에는 미확인 상태와 필요한 증거를 남긴다.

## Sources

- 접근 제어 로직의 unit test와 integration test. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- 변경 중심 보안 리뷰와 근거 확인. [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)

[[tech/devtools/software-security-review-skills/README|소프트웨어 보안 점검 스킬]]
