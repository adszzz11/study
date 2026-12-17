---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/ai/personal-agent-protocol/README|학습 경로]]

제공 dossier에는 URL이 없었다. 아래는 참조 모델의 각 구성 요소를 살펴볼 수 있는 관련 규격의 공식 문서다. 특정 personal agent protocol의 구현 호환성은 통합 대상별로 검증한다.

## Sources

| 문서 | 읽을 부분 |
|---|---|
| [MCP Specification](https://modelcontextprotocol.io/specification/) | Tool, resource, prompt가 client와 server 사이에서 어떻게 노출되는지 확인한다. |
| [A2A Protocol Specification](https://a2a-protocol.org/latest/specification/) | Task, 상태 및 artifact의 의미를 보고, 로컬 작업 상태와의 매핑을 설계한다. |
| [OAuth 2.0 (RFC 6749)](https://www.rfc-editor.org/rfc/rfc6749) | Resource owner, client, resource server의 역할과 access token의 용도를 확인한다. |
| [OpenID Connect Core 1.0](https://openid.net/specs/openid-connect-core-1_0.html) | ID Token의 subject와 audience가 어떤 주체를 식별하는지 확인한다. |
| [JSON Schema Draft 2020-12](https://json-schema.org/draft/2020-12) | 작업·위임·receipt의 필수 필드와 조건부 구조를 정의할 때 참고한다. |
