---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 확인할 것 | 어디서 무엇을 보는가 |
|---|---|
| 원격 MCP 등록 | 공식 plugin·connector 또는 HTTPS·OAuth를 지원하는 수동 등록 화면. 서버 주소는 `https://mcp.nubank.com.br/mcp` |
| 최초 연결 | 등록 → Nubank 앱 권한 확인 및 인가 → 시작한 클라이언트로 복귀 → integration 활성 확인 |
| 조회와 접근 관리 | 인가 시 잔액·거래·카드 데이터를 공유할 수 있다. 연결용 access key는 AI 도구에 저장되며 앱에서 연결을 해제할 수 있다. |
| 결제 한도 | 앱에서 건별·일별 요청 한도를 설정하거나 변경한다. |
| Pix 승인 | 온라인 상점 요청의 수취인과 금액을 앱에서 확인하고 앱 비밀번호로 건별 승인한다. |
| 거래 추적 | 앱 거래 상세의 `Via IA`와 Pix `E2E` 코드로 식별한다. 미인식 결제는 앱에서 이의를 제기할 수 있다. |

- 활성 여부는 클라이언트의 integration 상태로 확인한다. 가이드에서는 확인용 금융 조회나 Pix 요청을 금지한다.
- 가용성은 브라질 Nubank 개인 고객 계정과 클라이언트에 따라 달라진다. 공개 안내는 앱 내 대기자 등록을 설명한다.

## Sources

- 제품 FAQ <https://nu-mcp.nubank.com.br/?lang=en>
- Agent용 연결 가이드 <https://nu-mcp.nubank.com.br/agents.md>
