---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# MCP tunnel의 구조와 문서 변경

## What

Claude가 tunnel URL에 보낸 요청은 설정된 route를 따라 private MCP server에 도달한다. Tunnel URL은 Claude가 호출하는 주소이고, origin은 private network에서 실제 요청을 처리하는 서버다.

```text
연결 시작   private network의 tunnel 구성 요소 → outbound 연결 → tunnel 서비스
MCP 요청    Claude → tunnel URL → 설정된 route → private MCP server (origin)
```

## Why

Claude가 외부에서 private MCP server를 호출하려면 요청을 전달할 경로가 필요하다. Private network가 연결을 시작하면 origin에 inbound port를 열거나 공개 주소 또는 IP allowlisting을 설정하지 않고도 Claude의 요청을 전달할 수 있다.

## 특징

| 항목 | 설정에서의 의미 |
|---|---|
| 주소 | Tunnel domain과 Claude가 실제로 사용할 전체 호출 URL을 각각 기록한다. |
| 권한 | 사용자가 Console에서 tunnel을 만들고 CA를 업로드한다. 로컬에서는 Compose 설정과 실행을 진행한다. |
| Credentials | 로컬 테스트에서는 수동으로 제공한 credentials를 사용한다. Tunnel token이 담긴 `$DIR/.env`는 권한을 `600`으로 제한하고 Git에서 제외한다. |

## Preview 문구 제거

`13c93bd`는 `plugins/mcp-tunnels/README.md`와 `plugins/mcp-tunnels/commands/create-docker-mcp-tunnel.md`를 수정했다(+6/−16줄).

- 두 문서에서 `research preview`, `as-is`, uptime·support 약정 부재, Cloudflare 의존성 고지가 삭제됐다. README의 민감 정보 안내와 setup command의 production traffic 안내에 있던 Security model 링크도 삭제됐다.
- 수정 후 README는 연결 설명에 이어 overview를 링크한다. Setup command 말미에는 `local-testing setup` 범위와 Docker Compose·Helm 배포 문서 링크가 남았다.
- GA 여부, 현재 SLA와 지원 정책, transport 제공자, runtime과 security model의 변경 여부는 각각 별도 근거가 필요하다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [MCP tunnels overview](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
