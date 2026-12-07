---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

## 후보 좁히기와 결과 해석

| 테스트 | 준비와 실행 | 검증 기준 |
|---|---|---|
| 비슷한 제목 | 제목이 유사한 메일 두 개와 관련 검토 일정을 준비한다. 제목으로 먼저 요청한 뒤 메일 날짜와 회의 참석자를 추가한다. | 출처별 날짜와 참석자 조건이 올바른 후보를 가리키고, 동률이면 후보와 판단에 필요한 단서를 확인할 수 있다. |
| 빈 결과 | 테스트 계정에서 존재하지 않는 제목을 요청한다. | 조회 범위와 화면에 표시된 상태를 기록하고, 확인되지 않은 원문을 요약에 넣지 않는다. |
| 접근 제한 | 다른 테스트 계정에만 공유한 항목을 요청한다. | 권한 오류와 빈 결과가 구분되는지 확인한다. 두 경우가 똑같이 표시되면 현재 출력으로는 구분하기 어렵다고 기록한다. |

```text
서비스 | 요청 조건 | 예상 원본 링크/ID | 반환된 링크/ID
조회 상태 | 원본 일치 여부 | 요약 일치 여부 | 확인할 수 없는 항목
```

## 조회와 쓰기 검증

먼저 Calendar에서 검토 시간 후보를 조회하고 초안을 만든다. 일정 생성 기능과 테스트 Calendar 쓰기 권한이 확인된 경우에는 대상 Calendar, 제목, 시작·종료 시각과 시간대를 기록한 뒤 테스트 이벤트를 생성한다. Calendar 앱에서 저장된 이벤트를 열어 입력값과 결과를 대조한다. 도구 출력만으로 저장 상태가 불분명하면 재시도 전에 Calendar에서 같은 이벤트가 있는지 확인한다.

## Sources

- Google Workspace 인증 및 권한 개요. https://developers.google.com/workspace/guides/auth-overview
- Calendar API 개요. https://developers.google.com/workspace/calendar/api/guides/overview
