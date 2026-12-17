---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem 비교

[[tech/ai/personal-agent-protocol/README|학습 경로]]

| 접근 | 주로 다루는 경계 | 개인 agent 설계에서 정의할 부분 |
|---|---|---|
| Model Context Protocol (MCP) | AI 애플리케이션과 tool·resource·prompt 제공자의 연결 | 작업 목적과 위임 범위, 외부 변경 승인, 여러 tool에 걸친 진행 상태 |
| Agent2Agent (A2A) | Agent 간 작업 요청, 상태, 결과 교환 | 상대 agent가 사용자 위임과 재위임의 범위를 검증하는 정책 |
| OAuth 2.0 / OpenID Connect (OIDC) | OAuth 2.0은 리소스 접근 권한 위임, OIDC는 사용자 인증 | 토큰으로 접근할 수 있는 리소스 중 이번 작업의 목적과 승인 조건에 맞는 호출 |
| 서비스별 API와 workflow engine | 고정된 작업 순서, 분기, 상태 저장, 재시도 | 새 서비스나 agent에도 적용할 작업·권한 계약 |
| 단일 앱의 tool calling | 모델이 앱 내부 기능을 구조화된 인자로 호출 | 서비스 경계를 넘는 주체 식별, 위임 전달, 실행 결과 확인 |

고정된 Calendar와 Mail만 사용한다면 API adapter와 workflow engine으로 상태와 승인을 구현할 수 있다. Tool 제공자가 늘면 MCP 연결을, 별도 agent가 작업을 맡아 상태를 보고해야 하면 A2A를 검토한다. OAuth 2.0과 OIDC는 해당 연결의 접근 제어와 인증에 활용할 수 있다.

통합 시에는 참여 구현의 버전과 기능 지원 범위를 기록하고, 같은 요청으로 승인 만료·결과 미확인·실행 전 취소를 양쪽에서 시험한다. 최신 버전, 실제 구현 간 호환성 및 채택 현황은 별도로 확인해야 한다.

## Sources

- [MCP Specification](https://modelcontextprotocol.io/specification/)
- [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)
- [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749)
- [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
