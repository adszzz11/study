---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 문서 조회 코드에서 근거 찾기

소유자만 읽을 수 있는 비공개 문서를 다루는 작은 예제 앱을 고른다. 변경 diff와 관련 코드, 정책 설정, 문서 조회 테스트를 준비한다.

1. 문서 조회의 진입점을 찾고, session이나 token에서 검증된 사용자를 얻는 코드 위치를 적는다.
2. 문서의 소유자와 읽기 권한을 판단하는 위치를 찾는다. 그 판단이 문서 반환 전에 적용되는지 확인한다.
3. 목록 조회와 개별 조회에서 각각 어떤 정책을 사용하는지 기록한다. 공통 함수를 호출한다면 두 경로가 넘기는 사용자와 리소스 범위도 확인한다.
4. 정책이 별도 설정에 있고 검토 입력에서 빠졌다면 `미확인`으로 기록한다. 결론에 필요한 설정 파일이나 테스트 이름을 적는다.

| 질문 | 기록할 근거 |
|---|---|
| 누가 요청하는가? | 사용자 확인을 수행하는 middleware 또는 handler 위치 |
| 그 사용자가 무엇을 할 수 있는가? | 대상 문서와 읽기 작업에 적용되는 정책 위치 |
| 거부가 어디서 보장되는가? | 정책 판단에서 응답 반환까지의 코드 경로 |

리뷰 기록만 받은 동료가 같은 판단 지점을 찾을 수 있으면 첫 실습을 마친다. 이어서 [[tech/devtools/software-security-review-skills/04-learning/02-deep-dive|심화 학습]]에서 테스트로 검증한다.

## Sources

- 인증과 인가의 구분, 요청별 권한 확인. [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)

[[tech/devtools/software-security-review-skills/README|소프트웨어 보안 점검 스킬]]
