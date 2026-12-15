---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 내부 도구 연동 PoC

- **목표** — 샘플 데이터만 제공하는 private MCP server에서 Claude로 도구 하나를 끝까지 호출한다.
- **실행** — [[tech/devtools/mcp-tunnel-setup/04-learning/01-getting-started|시작하기]]를 따라 Console 작업과 로컬 Compose 설정을 진행한다.
- **완료 기준** — 예상 응답과 실제 응답이 일치한다. 내부 검증 기록에는 deployment directory, route, tunnel domain, 전체 호출 URL, Console 담당자와 secret 값이 제외된 재현 절차를 남긴다.

## 운영 전환 검토

- **목표** — PoC를 기준으로 Docker Compose와 Helm 중 대상 환경에 맞는 배포 경로를 검토한다.
- **산출물** — 가용성·지원 조건, transport 의존성, CA·token 관리, 민감 데이터 처리 요구사항별로 확인 상태와 근거를 기록한다. Preview 문구 삭제는 문서 변경 이력에 기록한다.
- **완료 기준** — 선택한 배포 경로와 이유, 남은 확인 항목, 각 항목의 담당자가 기록돼 있다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [Security model](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/security)
- [Deploy with Docker Compose](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-compose)
- [Deploy with Helm](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-helm)
