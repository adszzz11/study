---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.352 릴리스 분석

> **한 줄 정의**: Claude Code v2.1.352는 stacked branch 리뷰와 MCP 권한 제어를 확장하고, 세션 복구·백그라운드 실행·모델 선택의 신뢰성을 개선한 릴리스다.

## Overview

- `/code-review --stack`은 여러 branch의 finding을 branch별로 묶는다. `--comment`를 함께 쓰면 해당 branch의 PR에 finding을 남긴다.
- MCP 권한은 같은 tool 안에서도 호출 인자에 따라 `deny` 또는 `ask`로 설정할 수 있다.
- 업그레이드 전에 self-hosted runner의 로그 필터와 `EnterWorktree` 호출을 확인한다. 유료 구독을 프록시나 custom CA 뒤에서 쓰는 경우 `/v1/messages` 하위 경로도 점검한다.

## Learning Path

- [ ] [[tech/devtools/claude-code-release-2-1-352/01-overview|Overview]]에서 리뷰, 권한, 세션의 변경을 파악한다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/02-ecosystem|Ecosystem]]에서 실행 환경별 적용 범위를 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/03-references|References]]에서 기능과 운영 변경의 근거를 찾는다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/04-learning/01-getting-started|시작하기]]에서 branch별 finding과 MCP 정책을 확인한다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/04-learning/02-deep-dive|심화 실습]]에서 응답, 세션 재개, hook 이벤트를 검증한다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/05-projects|Projects]]의 완료 기준으로 팀 환경에 적용한다.
- [ ] [[tech/devtools/claude-code-release-2-1-352/cheatsheet|Cheatsheet]]에서 명령과 설정을 빠르게 찾는다.

## When To Use

- Stacked PR에서 각 문제가 처음 생긴 branch를 찾고 해당 PR에 할당할 때
- 하나의 MCP tool에 repository별 차단 또는 승인 규칙을 적용할 때
- CLI·SDK·runner·gateway 중 실제로 사용하는 환경의 업그레이드 영향을 확인할 때

## When Not To Use

- 리뷰 코멘트를 게시할 권한이 없는 PR에서는 `--comment`를 빼고 결과만 확인한다.
- Hook 하나로 장시간 명령의 종료를 판정하는 자동화에서는 백그라운드 작업의 실제 종료 신호와 출력을 확인한다.
- 모델 버전을 고정해야 하는 평가에서는 모델 계열 별칭 대신 실제 모델 ID를 확인한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code 설정]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
