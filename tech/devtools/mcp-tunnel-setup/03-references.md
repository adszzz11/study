---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 읽는 순서

1. 커밋 diff에서 삭제된 고지와 유지된 배포 링크를 확인한다.
2. Overview로 tunnel URL과 private origin의 역할을 정리한다.
3. Security model로 운영 판단에 필요한 신뢰 경계와 민감 데이터 처리 조건을 확인한다.
4. Compose·Helm 배포 문서에서 로컬 PoC를 운영으로 옮길 때 필요한 구성을 조사한다.

## Sources

- README와 setup command의 변경 이력. [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- 수정 후 README가 연결 설명에서 가리키는 공식 문서. [MCP tunnels overview](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
- 삭제된 고지에 포함됐던 보안 문서. [Security model](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/security)
- Setup command 말미에 유지된 Compose 배포 경로. [Deploy with Docker Compose](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-compose)
- Setup command 말미에 유지된 Helm 배포 경로. [Deploy with Helm](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/deploy-helm)
