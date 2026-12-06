---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 에이전트 IDE의 봇 기반 버그 수정과 테스트

> **한 줄 정의**: 에이전트 IDE에서 개발자가 봇에 버그 수정과 테스트를 맡기고, 코드 변경과 실행 결과를 검토해 수정 수용 여부를 판단하는 워크플로다.

## Overview

‘12월 6일 GitHub 주간 스타 TOP 5’ 영상 요약에는 Orca에서 로그인 버그 수정 요청을 받은 봇이 수정과 테스트를 마쳤다고 답하는 사례가 나온다. 실제 프로젝트에서는 요청에 재현 조건과 관찰 가능한 기대 동작을 적고, 같은 조건에서 수정 전 실패와 수정 후 통과를 확인한다. 리뷰어는 변경 diff, 테스트 명령, 실행 결과를 대조해 원래 증상을 다뤘는지 판단한다.

## Learning Path

- [ ] [[tech/devtools/agent-ide-bugfix-testing/01-overview|Overview]]에서 단계별 검토 산출물을 익힌다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/02-ecosystem|Ecosystem]]에서 도구별 역할과 수동 작업 기준을 비교한다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/03-references|References]]에서 영상 요약과 공식 문서의 근거 범위를 확인한다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/04-learning/01-getting-started|시작하기]]에서 로그인 결함의 재현 조건과 작업 요청을 작성한다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/04-learning/02-deep-dive|심화 학습]]에서 회귀 테스트와 결과 판정을 연습한다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/05-projects|Projects]]에서 단일 이슈나 팀 PR 흐름에 적용한다.
- [ ] [[tech/devtools/agent-ide-bugfix-testing/cheatsheet|Cheatsheet]]로 요청과 리뷰 항목을 점검한다.

## When To Use

- 테스트 환경에서 같은 조건으로 반복 재현할 수 있고 기대 동작을 관찰할 수 있다.
- 프로젝트의 기존 test runner 또는 반복 가능한 수동 검증 절차가 있다.
- 리뷰어가 diff와 실행 결과를 확인하고 필요한 검증을 재실행할 수 있다.

## When Not To Use

- 재현 조건이 불명확하거나 실행할 때마다 증상이 달라진다. 먼저 입력, 사전 상태, 오류 로그를 수집한다.
- 기대 동작에 대한 합의가 없다. 테스트의 판정 기준부터 정한다.
- 운영 환경에서만 확인할 수 있다. 테스트 환경에서 검증 가능한 조건을 확보하기 전까지 수정 수용을 보류한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/qa/README|QA]]

## Sources

- 영상 사례는 제공된 ‘12월 6일 GitHub 주간 스타 TOP 5’ 요약에 근거한다. 원본 URL은 확인되지 않았다.
- Orca 프로젝트 소개. [Orca 공식 저장소](https://github.com/stablyai/orca)
- 변경 범위 검토에 사용하는 Git 명령. [git-diff 공식 문서](https://git-scm.com/docs/git-diff)
