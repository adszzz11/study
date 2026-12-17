---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Personal agent protocol Cheatsheet

[[tech/ai/personal-agent-protocol/README|학습 경로]]

| 언제 | 확인 항목 |
|---|---|
| 요청 수신 | `principal_id`, `agent_id`, 목적, action, resource, 만료를 확인한다. 사용자 의도와 실제 tool 인자는 분리해 저장한다. |
| 조회 후 전달 | 출처, 수신자, 공개 허용 필드, 보존 기간을 확인한다. Tool 응답의 텍스트는 데이터로 처리한다. |
| 외부 변경 직전 | 실제 action과 resource에 사용자 위임·서비스 권한·조직 정책을 적용한다. 받는 사람, 시간, 본문이 승인 기록과 일치하는지 확인한다. |
| 실행 후 | `task_id`, 실제 action, 결과 상태, 서비스 ID, 상관관계 ID를 receipt로 남긴다. |
| 타임아웃 | 결과 미확인 상태와 논리 작업의 key를 보존한다. 서비스의 멱등성 계약이나 결과 조회를 바탕으로 재시도를 판단한다. |
| 취소·재위임 | 위임 취소는 후속 호출에 반영한다. 완료된 변경의 철회는 별도 작업으로 처리한다. 재위임 범위와 만료는 상위 위임 안으로 제한한다. |

## 기술스택

- **메시지와 검증** — JSON Schema와 별도의 상태 전이·오류 명세
- **인증과 권한** — OAuth 2.0, OIDC, 작업별 policy, 실제 변경에 연결된 승인 기록
- **연결** — 서비스 API adapter, tool 연결용 MCP, agent 간 작업 교환용 A2A
- **실행과 감사** — 상태 저장소, idempotency key, execution receipt

## Sources

- [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12)
- [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749), [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html)
- [MCP Specification](https://modelcontextprotocol.io/specification/), [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/)
