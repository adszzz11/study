---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 클라이언트별 Nubank MCP 연결 경로

| 클라이언트 | 등록 경로 | 가이드에 기록된 조건과 사례 |
|---|---|---|
| ChatGPT | 브라질의 공식 plugin 또는 웹 custom MCP 등록 | iOS·웹 테스트와 Plus 사례가 있다. Go에서는 한 차례 실패가 기록됐다. 웹 수동 등록은 계정에 옵션이 표시될 때 가능하다. |
| Claude | Web·Desktop의 custom connector. Claude Code는 HTTP transport로 등록하고 `/mcp`로 확인 | 공식 plugin은 가이드 기준 제공 전이다. Code CLI에서는 연결을 완료했다. Android는 앱에 인가 화면이 표시됐으나 연결이 완료되지 않았고 Desktop 테스트 결과는 미확정이다. |
| Instinct | integrations에서 Nubank 선택 후 앱 인가. 성공 화면의 `Voltar`로 복귀 | WhatsApp에서 시작한 테스트는 처음 열렸던 Chrome으로 돌아간 뒤 연결이 완료됐다. |
| Cursor | Marketplace의 Nubank plugin | 가이드에서 설치 경로를 안내한다. |
| Codex | 공식 catalog 확인 후, 지원되는 경우 CLI 수동 등록 | CLI 연결과 재인가 사례가 기록돼 있다. |
| Grok Bot·Gemini·Hermes 등 | Grok Bot은 integrations 또는 remote MCP 설정을 확인한다. 다른 클라이언트는 HTTPS·OAuth를 지원하는 remote MCP 등록 화면에서 수동 설정한다. | 등록 경로와 기능 가용성은 클라이언트에서 확인한다. |

같은 Nubank 서비스를 기준으로 등록 UI, 앱 인가 이후 복귀 경로, 최종 상태 확인을 비교했다. 테스트 사례는 해당 환경의 시도에 해당한다. 경쟁 은행이나 다른 결제 방식은 비교할 자료가 수집되지 않았다.

## Sources

- 클라이언트별 연결 가이드와 테스트 기록 <https://nu-mcp.nubank.com.br/agents.md>
- 제품과 대상 고객 안내 <https://nu-mcp.nubank.com.br/?lang=en>
