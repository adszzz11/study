---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Nubank para IAs의 MCP 연동과 Pix 결제 승인 구조

> **한 줄 정의**: Nubank para IAs는 브라질 Nubank 개인 고객이 MCP 호환 AI에서 계좌·카드 정보를 조회하고 온라인 상점의 Pix 결제를 준비한 뒤, Nubank 앱에서 건별로 승인할 수 있게 하는 서비스다.

## Overview

AI 대화에서 월간 지출을 분석하거나 Pix 입금을 확인할 수 있다. 온라인 쇼핑에서는 AI가 상품을 찾고 결제 요청을 준비하면 사용자가 Nubank 앱에서 수취인과 금액을 검토한다.

| 구분 | 사용자가 제어하는 항목 |
|---|---|
| 연결 인가 | AI가 접근할 금융 정보의 범위 |
| 결제 요청 한도 | AI가 요청할 수 있는 건별 금액과 일별 합계 |
| 개별 결제 승인 | 요청별 수취인과 금액 확인 및 앱 비밀번호 승인 |

제품 안내는 브라질 출시 예정과 Nubank 앱 내 대기자 등록을 설명한다. 대상은 브라질 Nubank 개인 고객이며 실제 연결은 계정과 클라이언트의 가용성에 달려 있다. 연결 자체는 무료라고 안내한다.

## Learning Path

- [ ] [[tech/ai/nubank-mcp-banking/01-overview|Overview]]에서 조회 권한, 결제 요청 한도, 승인 흐름을 읽는다.
- [ ] [[tech/ai/nubank-mcp-banking/02-ecosystem|Ecosystem]]에서 클라이언트별 등록 경로와 연결 완료 사례를 비교한다.
- [ ] [[tech/ai/nubank-mcp-banking/03-references|References]]에서 제품 안내와 연결 가이드의 근거 범위를 확인한다.
- [ ] [[tech/ai/nubank-mcp-banking/04-learning/01-getting-started|시작하기]]에서 등록부터 활성 확인까지 재현한다.
- [ ] [[tech/ai/nubank-mcp-banking/04-learning/02-deep-dive|심화 실습]]에서 합성 데이터로 한도, 승인, 거래 조회를 검증한다.
- [ ] [[tech/ai/nubank-mcp-banking/05-projects|Projects]]에서 실습을 구현 과제로 확장한다.
- [ ] [[tech/ai/nubank-mcp-banking/cheatsheet|Cheatsheet]]로 운영 화면과 상태 확인 항목을 복습한다.

## When To Use

- 인가한 계좌·카드 데이터를 바탕으로 기간별 지출을 요약하거나 특정 Pix 입금 후보를 찾을 때.
- AI가 온라인 상점의 장바구니와 결제 요청을 준비하고 사용자가 앱에서 개별 승인할 때.
- 한도와 사용자 승인 두 조건을 적용하는 결제 흐름을 학습할 때.

## When Not To Use

- 브라질 Nubank 개인 고객 범위 밖이거나 계정에 연결 기능이 열리지 않은 경우.
- 개인 대상 Pix 송금, 카드 결제, 대출 신청 또는 사용자 개입 없는 자동 결제가 필요한 경우.
- 제품 도입에 필요한 tool schema, token 수명 또는 중복 방지 규칙을 확정해야 하는 경우.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/model-context-protocol-mcp/README|Model Context Protocol (MCP)]]

## Sources

- Nubank 제품 랜딩 페이지와 FAQ <https://nu-mcp.nubank.com.br/?lang=en>
- 클라이언트 연결 가이드 <https://nu-mcp.nubank.com.br/agents.md>
