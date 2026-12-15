---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Nubank para IAs의 기능과 권한 구조

## What

MCP(Model Context Protocol) 호환 AI가 인가된 Nubank 계좌·카드 데이터를 조회하고 온라인 상점 구매의 Pix 결제 요청을 준비할 수 있다. 사용자는 “10월에 어디에 가장 많이 썼어?” 또는 “Ana가 보낸 Pix가 들어왔어?”처럼 대화로 정보를 찾는다. 구매에서는 “R$250 이하의 무선 이어폰을 찾아줘”처럼 상품 선택과 요청 준비를 맡길 수 있다.

## Why

반복적인 조회를 AI 대화에서 처리하고, 자금 이동에 대한 결정은 Nubank 앱에서 내린다. 연결 권한은 AI가 볼 수 있는 정보를 결정한다. 건별·일별 한도는 요청 가능한 금액을 제한한다. 사용자는 한도를 통과한 요청도 수취인과 금액을 확인한 뒤 앱 비밀번호로 개별 승인한다.

## 핵심 특징

| 계층 | 확인된 동작 |
|---|---|
| MCP 연결 | 공식 plugin·connector 또는 원격 MCP 서버를 등록한다. 기타 클라이언트의 수동 등록 가이드는 HTTPS·OAuth 지원을 조건으로 둔다. |
| 연결 인가 | Nubank 앱에서 권한을 확인·설정하고 agent에 이름을 붙인 뒤 인가한다. QR 또는 앱 열기 경로를 거쳐 시작한 클라이언트에서 활성 상태를 확인한다. |
| 금융 데이터 | 인가 범위에 따라 잔액, 거래 내역, 카드 데이터가 AI 도구에 공유될 수 있다. FAQ는 연결용 access key가 해당 AI 도구에 저장된다고 설명한다. |
| Pix 결제 | AI가 온라인 상점 결제 요청을 준비한다. 사용자가 앱에서 수취인과 금액을 보고 비밀번호로 승인한다. 개인 대상 Pix, 카드 결제, 대출 신청은 공개 안내의 범위 밖이다. |
| 거래 관리 | 앱에서 한도를 변경하고 연결을 해제할 수 있다. 결제 상세의 `Via IA` 표시와 Pix `E2E` 거래 코드로 거래를 식별하고 미인식 결제에 이의를 제기할 수 있다. |

공개 자료에서 이미 공유된 데이터의 보존·삭제 방식, MCP tool 이름·schema, OAuth scope·token 수명, 결제 요청 만료·중복 방지 규칙은 확인되지 않는다.

클라이언트별 완료 사례는 [[tech/ai/nubank-mcp-banking/02-ecosystem|Ecosystem]]을 참고한다.

## Sources

- 제품 기능과 FAQ <https://nu-mcp.nubank.com.br/?lang=en>
- 등록 및 앱 인가 절차 <https://nu-mcp.nubank.com.br/agents.md>
