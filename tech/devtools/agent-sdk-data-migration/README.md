---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code Security Guidance의 Agent SDK 설치 경로 마이그레이션

> **한 줄 정의**: `security-guidance`의 Agent SDK를 플러그인별 데이터 폴더에 설치하고, 전환 중 리뷰 호환성과 설치 subprocess의 실행 경계를 관리하는 변경이다.

## Overview

- **설치 수명주기** — Python hook이 `pip`로 관리하는 SDK의 기본 위치를 `~/.claude/security/`에서 `CLAUDE_PLUGIN_DATA`로 옮겼다. 플러그인 업데이트 간에 SDK가 유지되고, uninstall 시 데이터 폴더와 함께 제거된다.
- **리뷰 호환성** — 새 설치가 준비되기 전 일반 커밋은 `single-request review`를 받는다. Bedrock, Vertex, Foundry 같은 클라우드 제공자나 Claude 앱 게이트웨이에 `/login`한 세션은 모든 리뷰에 SDK가 필요해 기존 설치를 임시로 사용한다.
- **기존 SDK 정리** — 신규 관리 설치가 동작하고 14일을 초과한 뒤에도 삭제 후보의 수정 시각, 인접 설치 상태, import 가능성, build lock을 확인한다. 기존 설치를 재사용하던 구버전이 다시 설치하려면 정상 동작하는 `pip`가 필요하다.
- **설치 subprocess** — Python import와 빌드 도구의 설정 탐색에 영향을 주는 `cwd`를 플랫폼과 루트 세션 여부에 따라 정한다.

## Learning Path

- [ ] [[tech/devtools/agent-sdk-data-migration/01-overview|Overview]]에서 경로 변경의 배경과 부트스트랩 흐름 이해하기
- [ ] [[tech/devtools/agent-sdk-data-migration/02-ecosystem|Ecosystem]]에서 설치 방식과 리뷰 실행 경로 비교하기
- [ ] [[tech/devtools/agent-sdk-data-migration/03-references|References]]에서 커밋, 구현, 테스트 찾아보기
- [ ] [[tech/devtools/agent-sdk-data-migration/04-learning/01-getting-started|시작하기]]에서 환경 변수별 설치 위치 판정하기
- [ ] [[tech/devtools/agent-sdk-data-migration/04-learning/02-deep-dive|심화 학습]]에서 기존 설치 정리와 subprocess 분기 검증하기
- [ ] [[tech/devtools/agent-sdk-data-migration/05-projects|Projects]]에서 업그레이드, 제거, 장애 복구 시나리오 점검하기
- [ ] [[tech/devtools/agent-sdk-data-migration/cheatsheet|Cheatsheet]]에서 경로와 재시도 조건 찾아보기

## When To Use

- 신규 `security-guidance` 플러그인과 구버전 Claude Code가 한 머신에 있을 때 리뷰 동작과 기존 SDK 의존성을 점검한다.
- 패키지의 설치·업데이트·제거 수명주기를 플러그인에 맞추는 사례나 Python hook의 subprocess 격리 사례를 학습한다.
- 업데이트 뒤 SDK 재설치가 지연되거나 `single-request review`로 전환된 이유를 확인한다.

## When Not To Use

- 독립적인 Agent SDK 애플리케이션의 패키지 설치 가이드가 필요할 때
- 코드의 보안 취약점 자체를 평가하거나 조직의 리뷰 정책을 정할 때
- 현재 릴리스의 정확한 동작이 필요할 때는 사용 중인 버전의 소스와 문서를 확인한다. 이 노트의 분석 기준은 커밋 `2ae02e5`다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-code-setup/README|Claude Code Setup]]

## Sources

- Agent SDK 설치 경로 변경 커밋 — <https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a>
