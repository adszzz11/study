---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

| 확인 항목 | 기억할 내용 |
|---|---|
| 연결 시작 | Private network 쪽에서 outbound 연결을 시작한다. |
| 요청 흐름 | Claude → tunnel URL → route → private MCP server |
| Console | 사용자 권한으로 tunnel 생성 및 CA 업로드 |
| 로컬 검증 | Docker Compose + 수동 credentials + 샘플 도구 호출 |
| 완료 기록 | Deployment directory, route, tunnel domain, 정확한 Claude 호출 URL |
| Token | `$DIR/.env`, 권한 `600`, Git 제외. 기록에는 token 값을 넣지 않는다. |
| 운영 검토 | Compose·Helm 배포 문서와 Security model에서 필요한 조건을 확인한다. |
| 문서 이력 | `13c93bd`에서 Preview 고지를 삭제했다. 현재 제품 상태와 약정은 별도 근거로 확인한다. |

- [ ] Claude가 기록한 URL로 예상 샘플 응답을 받았다.
- [ ] 실패 시 outbound 연결, route, 전체 호출 URL을 각각 확인했다.
- [ ] `.env`의 권한과 Git 제외 여부를 확인했다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [Security model](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/security)
