---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

## Workspace 정보를 개발에 가져오는 경로

수집 자료에는 경쟁 제품의 기능 비교가 없다. 아래 표는 같은 구현 브리프를 준비할 때 정보를 가져오는 세 가지 경로를 비교한다.

| 접근 | 작업 흐름 | 강점 | 확인할 점 |
|---|---|---|---|
| Cursor 플러그인 | Cursor에서 Gmail·Drive·Calendar·Slides 연동을 사용한다. | 개발 중에 여러 서비스의 맥락을 참조할 가능성이 있다. | 서비스별 지원 동작, 원본 링크 반환, 계정 접근 권한 |
| Workspace 앱 직접 사용 | 각 앱에서 원본을 열어 개발 작업에 반영한다. | 검색 조건과 원본 맥락을 해당 앱에서 직접 확인할 수 있다. | 앱 전환과 정보 취합에 드는 수작업 |
| 필요한 발췌만 Cursor에 전달 | 원문에서 필요한 부분을 골라 작업 맥락에 추가한다. | 사용자가 전달 범위를 직접 정할 수 있다. | 발췌 과정의 누락, 원본 변경 시 갱신 비용 |

세 경로를 비교하려면 같은 테스트 메일과 문서를 사용하고, 원본을 찾는 데 걸린 시간과 브리프에서 원본까지 추적할 수 있는 항목 수를 기록한다.

## Sources

- 제공 자료의 영상 「Orca가 1위에 오른 주간 GitHub TOP 10」 00:10. 원본 URL은 자료에 포함되어 있지 않다.
- Google Workspace 개발자 포털. https://developers.google.com/workspace
