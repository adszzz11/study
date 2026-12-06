---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 리뷰 순서

- [ ] 변경된 사용자, 리소스, 작업 범위를 적는다.
- [ ] 사용자 식별과 리소스별 인가 판단의 코드 위치를 각각 찾는다.
- [ ] 목록과 개별 조회 등 관련 진입점에 공통 보호 조건이 적용되는지 본다.
- [ ] 확인한 사실, 영향이 성립하는 조건, 미확인 근거를 남긴다.
- [ ] 허용 요청과 거부 요청을 회귀 테스트에서 함께 확인한다.

| 판정 | 사용할 조건 |
|---|---|
| 충족 | 범위 내 보호 조건이 코드·설정·테스트 근거로 확인된다. |
| 미충족 | 범위 내 보호 조건이 충족되지 않는다는 근거가 있다. |
| 미확인 | 필수 코드·설정·테스트 근거가 부족하다. |

## 기록 양식

```text
검토 범위 / 관련 변경:
검토 질문 / 보호 조건:
사용자 / 리소스 / 작업:
근거 위치 (파일:줄, 설정 항목, 테스트 이름):
판정 (충족 / 미충족 / 미확인):
관찰된 사실 / 영향이 성립하는 조건:
미확인 항목 / 추가로 필요한 자료:
수정 후 확인 (허용 / 거부):
```

## Sources

- 보안 리뷰의 범위 및 결과 기록. [OWASP Secure Code Review Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Secure_Code_Review_Cheat_Sheet.html)
- 권한 검증 및 테스트 기준. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

[[tech/devtools/software-security-review-skills/README|소프트웨어 보안 점검 스킬]]
