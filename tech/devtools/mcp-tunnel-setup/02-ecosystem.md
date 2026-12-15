---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 로컬 검증과 배포 경로 비교

| 경로 | 용도 | 선택 시 확인할 점 |
|---|---|---|
| `create-docker-mcp-tunnel` | Docker Compose와 수동 credentials로 Claude의 첫 private MCP 호출 검증 | Console 작업을 수행할 수 있는가? Route와 전체 호출 URL을 확인할 수 있는가? |
| Docker Compose 배포 | 보강된 배포 또는 programmatic access를 위한 문서 경로 | 로컬 설정에서 교체해야 할 credentials 관리 방식과 운영 구성은 무엇인가? |
| Helm 배포 | 보강된 배포 또는 programmatic access를 위한 문서 경로 | 대상 환경에서 Helm을 사용할 수 있는가? 배포에 필요한 credentials와 설정은 무엇인가? |

Docker Compose는 로컬 setup command와 배포 문서 모두에 등장한다. 기존 Compose 파일을 재사용할지 판단하기 전에 배포 목적, 권한, credentials의 주입·회전 방식을 확인한다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [Deploy with Docker Compose](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-compose)
- [Deploy with Helm](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-helm)
