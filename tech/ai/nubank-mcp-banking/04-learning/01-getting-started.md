---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 등록에서 활성 확인까지

대기자 등록이나 계정별 가용성 때문에 실제 연동 화면이 없으면 아래 순서를 모의 화면으로 재현한다. 연결 경로는 [[tech/ai/nubank-mcp-banking/02-ecosystem|Ecosystem]]에서 확인한다.

1. AI 클라이언트의 공식 plugin 또는 integration을 찾는다. 수동 등록을 지원하는 경우 remote MCP 설정의 HTTPS·OAuth 지원 여부를 확인하고 가이드의 서버 주소와 대조한다.
2. 연결을 시작한 클라이언트와 브라우저를 기록한다. QR 또는 앱 열기를 통해 Nubank 앱의 인가 화면으로 이동한다.
3. 앱에서 요청 권한을 확인하고 agent에 이름을 붙인 뒤 인가한다. 비밀번호·PIN·인증 코드는 공식 입력 화면에만 입력한다.
4. 연결을 시작한 클라이언트나 브라우저로 돌아가 integration 상태가 활성으로 표시되는지 확인한다. Claude Code에서는 `/mcp`를 사용한다.

```text
https://mcp.nubank.com.br/mcp
```

| 연습 상태 | 확인할 증거와 다음 동작 |
|---|---|
| 등록됨 | 서버가 설정 목록에 표시된다. 인가 시작 옵션을 찾는다. |
| 인가 대기 | 연결 시작 화면이나 Nubank 앱 인가 화면이 표시된다. 앱에서 인가하고 시작한 화면으로 돌아간다. |
| 활성 | 복귀한 클라이언트의 integration 화면이 활성 상태를 표시한다. |
| 재인가 필요 | 클라이언트가 재인가를 요청한다. 클라이언트에서 인가를 다시 시작한다. |

위 상태명은 실습용이다. 연결 확인은 integration 상태를 사용한다. 가이드는 검증 목적의 금융 조회나 Pix 요청을 금지한다.

## Sources

- Agent용 연결 가이드 <https://nu-mcp.nubank.com.br/agents.md>
- 가이드가 안내하는 MCP endpoint <https://mcp.nubank.com.br/mcp>
- 출시와 대기자 등록 안내 <https://nu-mcp.nubank.com.br/?lang=en>
