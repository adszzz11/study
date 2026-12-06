---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/single-html-architecture-diagram/README|단일 HTML 파일로 표현하는 앱 아키텍처 다이어그램]]

| 점검 항목 | 문서에 적을 내용 |
| --- | --- |
| 구성 요소 | 이름, 계층, 책임 |
| 연결 | 출발점 → 도착점, 동작, 필요한 경우 단계 번호 |
| 결과 | 성공·실패 감지 위치와 UI가 받는 응답 |
| 근거 | 확인한 화면·라우트·DB 접근 코드, 기준 날짜나 커밋 |
| 배포 | 단일 HTML, 오프라인 지원 여부, 확인한 열람 환경 |

```text
1. 화면 → 서버 · 사용자 동작을 요청으로 전달
2. 서버 → DB · 데이터를 읽거나 씀
3. DB → 서버 · 처리 결과 반환
4. 서버 → 화면 · 성공 또는 실패 응답
```

- [ ] 조회와 저장에서 누가 어떤 데이터를 읽고 쓰는지 확인했다.
- [ ] 연결선의 방향과 라벨만으로 동작을 해석할 수 있다.
- [ ] 저장 실패가 감지되는 위치와 화면에 표시되는 결과를 적었다.
- [ ] 좁은 화면과 인쇄 미리보기에서 본문과 라벨을 읽을 수 있다.
- [ ] 오프라인 열람이 필요할 때 HTML 파일 하나만 복사해 네트워크를 끈 상태에서 다시 열었다.

## Sources

- 오프라인과 외부 요청 점검. [Chrome DevTools · Network features reference](https://developer.chrome.com/docs/devtools/network/reference/)
- 인쇄 결과 점검. [MDN · Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing)
