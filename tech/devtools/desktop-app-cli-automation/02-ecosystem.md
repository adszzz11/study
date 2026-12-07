---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 방식·도구 | 제공된 영상 요약에서 확인되는 장면 | 적용 범위 |
|---|---|---|
| CLI-Anything | Blender와 OBS Studio 화면, Blender 큐브 추가 명령 | 앱 조작을 명령으로 표현하는 사례. 앱별 지원과 명령 전달 방식은 공식 문서에서 확인할 항목이다. |
| 직접 GUI 조작 | Blender와 OBS Studio의 앱 화면 | 작업자가 화면에서 대상과 결과를 확인하는 비교 기준. 반복하려면 같은 대상을 고르고 정해 둔 조작을 수행한다. |
| Orca | Slack 요청, 봇 응답, 테스트 통과 표시 | 요청 접수와 실행 결과 보고를 설계할 때 참고할 사례. 개별 데스크톱 앱 조작은 요약에 나와 있지 않다. |
| Cursor 플러그인 | Gmail, Drive, Calendar, Slides 연동 | 연결된 서비스의 데이터와 작업을 다루는 사례. 비교할 때 서비스 연동과 로컬 앱 상태 변경의 작업 범위를 확인한다. |

## 선택 기준

- 화면을 보면서 장면이나 객체를 고르는 작업에는 직접 GUI 조작이 적합하다.
- 대상 식별자와 성공 조건을 고정할 수 있고 반복 실행이 필요한 작업에는 CLI를 검토한다.
- 원격 요청이나 팀 보고가 필요하면 앱 조작과 함께 요청에 담을 대상 정보, 검증 결과, 실패 사유를 설계한다. 영상 요약의 Orca와 CLI-Anything 장면은 각 흐름을 따로 보여준다.

## Sources

- 제공된 영상 요약 · 비교 표의 장면 근거, 원본 URL 미제공.
- CLI-Anything 공식 저장소 · 도구의 프로젝트 문서. https://github.com/HKUDS/CLI-Anything
