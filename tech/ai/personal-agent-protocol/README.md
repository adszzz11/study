---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Personal Agent Protocol의 위임 모델과 상호운용성

> **한 줄 정의**: Personal agent protocol은 사용자가 agent에 위임한 권한과 작업 의도를 여러 서비스에서 해석하고, 실행 결과와 책임을 추적하기 위한 통신 규약이다.

## Overview

이 노트에서 personal agent protocol은 개인 agent의 위임·실행·감사를 다루는 설계 개념이다. 아래의 작업 계약과 상태 전이는 학습용 참조 모델이다.

“다음 주에 팀 회의를 잡아줘”에는 일정 조회, 참석자 식별, 후보 시간 선택, 초대 발송이 포함된다. 각 단계에서 읽을 수 있는 데이터, 다른 서비스로 공개할 정보, 실제 변경에 필요한 승인을 따로 평가한다. 서비스 간 상호운용성을 확보하려면 메시지 구조와 함께 승인 범위, 상태 전이, 타임아웃 이후 복구 방식에도 합의해야 한다.

## Learning Path

- [ ] [[tech/ai/personal-agent-protocol/01-overview|Overview]]에서 위임, 작업 상태, 실행 영수증의 역할을 익힌다.
- [ ] [[tech/ai/personal-agent-protocol/02-ecosystem|Ecosystem]]에서 MCP, A2A, OAuth 2.0, OIDC의 적용 경계를 비교한다.
- [ ] [[tech/ai/personal-agent-protocol/03-references|References]]에서 관련 규격이 정의하는 범위를 확인한다.
- [ ] [[tech/ai/personal-agent-protocol/04-learning/01-getting-started|시작하기]]에서 가짜 Calendar와 Mail adapter로 승인 흐름을 실습한다.
- [ ] [[tech/ai/personal-agent-protocol/04-learning/02-deep-dive|심화 실습]]에서 결과 대조, 재위임, 데이터 공개 조건을 검증한다.
- [ ] [[tech/ai/personal-agent-protocol/05-projects|Projects]]에서 구현 과제를 골라 완료 기준을 시험한다.
- [ ] [[tech/ai/personal-agent-protocol/cheatsheet|Cheatsheet]]에서 실행 직전과 복구 시 확인할 항목을 복습한다.

## When To Use

- 독립적으로 운영되는 여러 tool 또는 agent가 하나의 사용자 요청을 처리한다.
- 조회 권한, 데이터 공개 범위, 외부 변경 승인을 서비스 경계마다 따로 평가해야 한다.
- 타임아웃이나 부분 성공 후 사용자가 요청을 재개하거나 이미 발생한 변경을 정정해야 한다.

## When Not To Use

- 단일 애플리케이션 안에서 구조화된 인자로 내부 기능을 호출하는 경우에는 tool calling으로 처리할 수 있다.
- 고정된 소수의 서비스에서 반복하는 절차는 서비스별 API와 workflow engine으로 승인 및 작업 상태를 관리할 수 있다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/model-context-protocol-mcp/README|Model Context Protocol (MCP)]]

## Sources

- Tool·resource 연결 모델 — [MCP Specification](https://modelcontextprotocol.io/specification/)
- Agent 간 작업 교환 — [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)
- 리소스 접근 위임과 인증 — [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749), [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
