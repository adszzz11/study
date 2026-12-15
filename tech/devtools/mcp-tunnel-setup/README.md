---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Claude MCP Tunnels의 연결 구조와 Preview 문구 제거

> **한 줄 정의**: Anthropic MCP tunnel은 origin의 inbound port 개방, 공개 노출, IP allowlisting 없이 private network 안의 MCP server를 Claude에 연결하는 outbound-only 방식이다.

## Overview

- private network 쪽에서 outbound 연결을 시작한다. Claude는 tunnel URL로 MCP 요청을 보내고, 설정된 route를 통해 private MCP server에 도달한다.
- 로컬에서 첫 호출을 검증할 때는 Docker Compose와 수동으로 제공한 credentials를 사용한다. Tunnel 생성과 CA 업로드는 사용자가 Console에서 수행한다.
- 커밋 `13c93bd`는 README와 setup command에서 `research preview` 고지와 운영상 주의 문구를 제거했다. 로컬 테스트 범위와 Docker Compose·Helm 배포 링크는 유지됐다. 커밋에서 확인되는 변경은 두 Markdown 파일에 한정된다.

## Learning Path

- [ ] [[tech/devtools/mcp-tunnel-setup/01-overview|Overview]]에서 연결 방향과 호출 방향을 구분한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/02-ecosystem|Ecosystem]]에서 로컬 검증과 배포 경로를 비교한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/03-references|References]]에서 커밋 diff와 공식 문서의 읽을 지점을 확인한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/04-learning/01-getting-started|시작하기]]에 따라 테스트 도구를 한 번 호출한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/04-learning/02-deep-dive|Deep Dive]]에서 route, CA, token을 점검한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/05-projects|Projects]]에서 PoC 산출물과 운영 전환 기준을 정한다.
- [ ] [[tech/devtools/mcp-tunnel-setup/cheatsheet|Cheatsheet]]의 항목으로 설정을 검토한다.

## When To Use

- origin을 private network에 둔 상태에서 Claude가 내부 MCP 도구를 호출할 경로가 필요할 때.
- 민감 데이터가 없는 테스트 서버로 Compose 기반 연동을 검증하고, Console과 로컬 작업의 역할을 정리할 때.

## When Not To Use

- 수동 credentials로 구성한 로컬 테스트 설정을 그대로 운영 트래픽에 적용하려는 경우. 운영 배포 전에 가용성·지원 조건, transport 의존성, CA·token 관리, 민감 데이터 처리 근거를 확인한다.
- 네트워크 정책상 필요한 outbound 연결을 허용할 수 없는 경우.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/ai/model-context-protocol-mcp/README|Model Context Protocol (MCP)]]

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [MCP tunnels overview](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
