---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

| 도구·접근 | 영상 요약에서 확인되는 내용 | 프로젝트에서 비교할 지점 |
|---|---|---|
| Orca | 로그인 수정 요청을 받은 봇이 테스트까지 완료했다고 답한다. | 한 작업에서 수정 요청, diff, 테스트 결과를 검토할 수 있는지 확인한다. |
| Claude-BugHunter | 저장소 화면에서 스킬 85개와 보안 전문가의 점검 방식이 강조된다. | 점검 방식을 어떻게 구성하는지 살핀다. 이 사례의 자동 수정과 테스트 실행 여부는 미확인이다. |
| Superpowers | 주간 스타 3위로 소개된다. | 영상 요약에 기능 시연이 없어 수정·테스트 기능은 비교 보류다. |
| 수동 수정 + 기존 test runner | 프로젝트 실습에서 사용할 비교 기준이다. | 같은 버그에서 재현 시간, 리뷰 시간, 회귀 테스트 확보 여부를 기록한다. |

Orca와 Claude-BugHunter는 각각 수정 요청을 처리한 사례와 점검 방식 소개를 제공한다. 같은 버그를 대상으로 한 결과가 없어 원인 파악 정확도와 테스트 범위는 비교할 수 없다. 파일럿에서는 같은 시작 커밋과 통과 기준을 사용한다.

## Sources

- 영상 사례와 순위는 제공된 영상 요약에 근거한다. 원본 URL은 확인되지 않았다.
- [Orca 공식 저장소](https://github.com/stablyai/orca)
- [Claude-BugHunter 공식 저장소](https://github.com/elementalsouls/Claude-BugHunter)
- [Superpowers 공식 저장소](https://github.com/obra/superpowers)
