---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

## 기술스택 요약

- 작업 환경은 Cursor와 영상에 등장한 플러그인이다.
- 연동 대상은 Google Workspace의 Gmail, Drive, Calendar, Slides다.
- 영상에서 확인된 범위는 서비스 연동 시연이다. API, 인증 방식, 지원 동작은 미확인이다.
- 적용 검증은 원본 선택, 출처 추적, 접근 권한에 따른 결과 처리에 초점을 둔다.

## 작업별 확인 항목

| 서비스 | 원본을 좁히는 단서 | 결과 대조 |
|---|---|---|
| Gmail | 제목, 발신자, 날짜 | 올바른 스레드와 메시지인지 확인 |
| Drive | 파일명, 수정일, 소유자 | 파일 링크를 열어 근거 문장 확인 |
| Calendar | 제목, 날짜 범위, 참석자 | 대상 Calendar, 시간대, 이벤트 확인 |
| Slides | 프레젠테이션 제목, 링크, 페이지 | 핵심 문장·출처와 릴리스 범위 대조 |

```text
[서비스]에서 [제목]을 [날짜·발신자·참석자 등] 조건으로 찾아줘.
후보, 원본 링크 또는 식별자, 근거로 삼은 문장을 보여줘.
결과가 비어 있거나 접근이 제한되면 확인된 상태만 알려줘.
```

- [ ] 요약을 읽기 전에 제목·날짜와 원본 링크를 확인했다.
- [ ] 조회 결과와 권한 오류를 구별할 수 있는지 확인했다.
- [ ] 쓰기 기능을 사용한 경우 대상, 변경 내용, 저장 결과를 대조했다.

## Sources

- 제공 자료의 영상 「Orca가 1위에 오른 주간 GitHub TOP 10」 00:10. 원본 URL은 자료에 포함되어 있지 않다.
- Google Workspace 공식 개발 문서. https://developers.google.com/workspace
- 공식 서비스별 문서 목록은 [[tech/devtools/cursor-google-workspace-integration/03-references|References]]에서 확인할 수 있다.
