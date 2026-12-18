---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# DeepSeek Harness Plugins — 병렬 코딩 에이전트의 작업 관리와 실행 흐름

> **한 줄 정의**: DeepSeek Harness에서 여러 코딩 에이전트를 병렬로 운영할 때 작업 계획, 세션 관리와 인계, Git 리뷰, 반복 절차 실행을 지원하는 MIT 라이선스 플러그인 모음이다.

## Overview

- **작업 UI** — Kanban board에서 일을 계획하고 sidebar에서 실행 중이거나 사용자 응답을 기다리는 세션을 찾는다. 탭 아이콘과 알림으로 세션 상태를 알아차릴 수 있다.
- **세션 운영** — Sidecar card에서 목표와 현재 요청, 문제를 확인한다. 긴 작업은 handoff brief와 함께 새 세션으로 이어간다.
- **Git 리뷰** — 세션에서 에이전트가 제시한 커밋을 열고, 수정할 코드 줄을 인용해 기대 동작을 전달한다.
- **자동화와 기록** — YAML workflows로 다단계 절차를 재실행하고 scheduled scripts로 상태를 polling한다. Scratch folders와 logger는 메모와 로그를 지원한다.

## Learning Path

- [ ] [[tech/devtools/deepseek-harness-plugins/01-overview|Overview]] — 각 기능이 해결하는 운영 문제를 파악한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/02-ecosystem|Ecosystem]] — 기존 보드, Git 리뷰, CI와 적용 기준을 비교한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/03-references|References]] — User Guide와 추가 검증 항목을 확인한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/04-learning/01-getting-started|시작하기]] — 두 세션 운영과 줄 단위 리뷰를 실습한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/04-learning/02-deep-dive|심화 실습]] — 인계 품질과 반복 실행을 검증한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/05-projects|Projects]] — 프로젝트별 평가 지표를 정하고 적용한다.
- [ ] [[tech/devtools/deepseek-harness-plugins/cheatsheet|Cheatsheet]] — 운영 중 필요한 화면과 기록 항목을 찾는다.

## When To Use

- DeepSeek Harness에서 세션을 여러 개 띄워 놓고 질문이나 중단에 제때 대응해야 할 때
- 긴 조사에서 이미 검증한 가설과 다음 행동을 새 세션에 전달해야 할 때
- 에이전트의 커밋을 대화 맥락 안에서 검토하고 수정 의견을 짧게 주고받을 때
- 검사와 테스트의 실행 순서를 반복하거나 가벼운 상태 확인을 백그라운드에 맡길 때

## When Not To Use

- 단일 세션의 짧은 작업이라 상태 확인과 인계 비용이 거의 없을 때
- 팀 승인, 보호 브랜치, 리뷰 기록이 필수인 공식 리뷰를 운영할 때는 기존 PR 절차가 필요하다.
- 실행 환경 격리, 실패 복구, 공유 로그 보존이 필수인 검증은 해당 요건을 충족하는 CI에서 수행한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-dynamic-workflows/README|Claude Dynamic Workflows]] — 여러 단계로 구성된 에이전트 절차를 비교할 때 참고한다.

## Sources

- `@lukstei/dsh-plugins` User Guide · <https://lukstei.com/dsh-plugins/>
