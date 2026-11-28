---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer — 여러 머신과 계정의 AI agent를 연결하는 운영 계층

> **한 줄 정의**: Fleetlayer는 사용자가 관리하는 여러 머신·계정의 AI agent 세션을 연결하고 messaging·remote tools·access policy·approval·audit를 제공하는 self-hosted 운영 계층이다.

## Overview

Claude Code나 Codex를 노트북, home server, VPS에 분산하면 실행 능력뿐 아니라 **세션 연결과 권한 관리**가 병목이 된다. Fleetlayer는 기존 agent 주변에 공통 운영 기능을 붙여 분산 세션을 관리 가능한 fleet으로 묶는다.

- `tab@node` 주소로 세션을 식별하고 메시지와 후속 event를 전달한다.
- 원격 browser·파일·tool에 caller policy와 approval을 적용한다.
- Unix user별 node와 역할별 secrets로 신뢰 경계를 나눈다.
- Dashboard, CLI, Pages와 계정 usage 표시로 운영 상황과 결과물을 모은다.

프로젝트는 **source-available·early·built in public** 상태이며 breaking changes를 예고한다. 아래 설명은 제공 자료를 분석한 것으로 성능·보안 효과를 독립 검증한 결과가 아니다. FSL-1.1-ALv2를 일반적인 permissive open-source license와 동일하게 취급하지 않는다.

## Learning Path

- [ ] [[tech/infra/fleetlayer-multi-machine-agents/01-overview|Overview]] — 문제와 구성요소의 경계를 파악한다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/02-ecosystem|Ecosystem]] — 대안적 운영 방식과 보완 도구를 비교한다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/04-learning/01-getting-started|시작하기]] — 최소 fleet에서 주소와 메시지 흐름을 확인한다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/04-learning/02-deep-dive|Deep Dive]] — policy·격리·실패 경로를 검토한다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/05-projects|Projects]] — 작은 실험으로 도입 가치를 평가한다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/cheatsheet|Cheatsheet]] — 명령과 운영 점검 항목을 빠르게 찾는다.
- [ ] [[tech/infra/fleetlayer-multi-machine-agents/03-references|References]] — 근거와 미확인 사항을 추적한다.

## When To Use

- 여러 머신과 vendor의 agent가 서로 질문하거나 작업 완료를 알려야 할 때.
- 서버 agent가 노트북의 로그인된 browser 등 로컬 자원을 사용해야 할 때.
- email triage와 infrastructure 작업의 권한·secrets를 나누고 싶을 때.
- 여러 계정의 usage와 agent 결과물을 공통 운영 경로로 모을 때.

## When Not To Use

- 한 노트북·한 Claude 계정의 기본 기능만으로 충분할 때.
- 모델의 추론 품질 향상이나 자동 account failover 자체가 목표일 때.
- 안정된 API·검증된 규모 한계가 필수인데 early 프로젝트의 변경을 감당하기 어려울 때.
- 인증, backup, health check, upgrade compatibility를 직접 관리할 여력이 없을 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Infra]]
- [[tech/infra/fleetlayer-multi-machine-agents/01-overview|Fleetlayer 아키텍처 개요]]

현재 작업 공간에는 기존 vault가 없어 MOC의 실재 여부와 다른 기존 tech 노트를 확인하지 못했다. 위 MOC 링크는 요청된 고정 경로이며, 관련 tech 링크는 이 폴더에 생성한 노트다.

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
