---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude Code v2.1.345 릴리스 분석

> **한 줄 정의**: Claude Code v2.1.345는 중단된 workflow의 재개를 지원하고, Enterprise 인증과 권한 판단, 멀티 모델 운영, self-hosted runner의 실행·복구 동작을 바꾼 릴리스다.

## Overview

| 사용 환경 | 업데이트에서 확인할 동작 |
|---|---|
| CLI와 로컬 MCP | `/workflows`에서 실패하거나 중단한 실행을 재개할 때 완료된 agent가 다시 실행되지 않는다. MCP 설정을 바로잡은 뒤 재연결과 절전 복귀 후 장시간 호출도 개선됐다. |
| VS Code | 세션 목록을 열 때 MCP 서버와 session hook이 시작되던 문제가 수정됐다. 최근 terminal 명령·출력과 열린 탭을 읽는 도구에는 권한 규칙을 적용할 수 있다. |
| Enterprise | Vertex AI Workforce Identity와 Foundry Entra ID 로그인, Auto mode의 Bash·hook 승인, 관리형 WebFetch 규칙을 확인한다. |
| Self-hosted runner | 등록 중 health probe, 느린 push 중 종료, 세션 디스크 수명, 시작 hook과 Git wrapper를 함께 검증한다. 일부 breaking change는 공식 노트에서 2.1.283 적용으로 표시한다. |

## Learning Path

- [ ] [[tech/devtools/claude-code-release-analysis/01-overview|Overview]]에서 workflow 상태와 권한 변경을 파악한다.
- [ ] [[tech/devtools/claude-code-release-analysis/02-ecosystem|Ecosystem]]에서 클라이언트·provider·배포 방식별 적용 범위를 비교한다.
- [ ] [[tech/devtools/claude-code-release-analysis/03-references|References]]에서 공식 변경 내역과 적용 버전을 확인한다.
- [ ] [[tech/devtools/claude-code-release-analysis/04-learning/01-getting-started|시작하기]]에서 작은 workflow를 중단하고 재개한다.
- [ ] [[tech/devtools/claude-code-release-analysis/04-learning/02-deep-dive|심화 실습]]에서 승인·모델·runner 동작을 검증한다.
- [ ] [[tech/devtools/claude-code-release-analysis/05-projects|Projects]]에서 반복 가능한 검증 과제를 수행한다.
- [ ] [[tech/devtools/claude-code-release-analysis/cheatsheet|Cheatsheet]]로 명령, 설정, 운영 수치를 빠르게 찾는다.

## When To Use

- 여러 agent가 나눠 맡는 장시간 작업에서 완료 단계의 재실행 비용을 줄이고 싶을 때.
- Enterprise 인증이나 managed settings를 배포하기 전에 사용자 로그인과 명령 승인 흐름을 점검할 때.
- Provider별 모델 가용성이나 self-hosted runner의 종료·재등록 동작을 비교할 때.

## When Not To Use

- Workflow 중단 시 파일 변경이나 외부 작업까지 원자적으로 되돌려야 할 때. 재개 설명에는 실패 단계의 부작용 처리 계약이 명시돼 있지 않다.
- 경쟁 coding agent의 가격·성능·기능 동등성을 판단할 때. 비교에 필요한 실측 자료는 이 릴리스에 포함돼 있지 않다.
- 다른 버전의 Enterprise 배포 절차를 정할 때. 해당 버전의 변경 기록과 배포 설정을 확인한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/devtools/claude-dynamic-workflows/README|Claude Dynamic Workflows]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
