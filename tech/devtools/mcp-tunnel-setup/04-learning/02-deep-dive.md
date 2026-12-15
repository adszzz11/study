---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## 연결·route·URL 점검

| 점검 지점 | 확인할 내용 |
|---|---|
| Outbound 연결 | Tunnel 구성 요소가 실행 중이며 private network에서 outbound 연결을 맺었는가? |
| Route | 설정한 route가 의도한 MCP server를 가리키고 해당 서버가 요청을 처리하는가? |
| Claude 호출 URL | Claude에 입력한 domain과 path가 설정 완료 시 기록한 전체 URL과 일치하는가? |
| 도구 응답 | 샘플 도구 호출이 예상된 데이터를 반환하는가? |

실패 지점을 찾을 때는 각 행의 관찰 결과를 따로 적는다. Tunnel 연결 상태만으로 route나 MCP 호출 성공을 판단할 수 없다.

## CA와 Token

- Tunnel 생성과 CA 업로드는 Console에서 사용자가 수행한다. 업로드한 CA가 검증하는 구간과 검증 정책은 커밋 diff에 명시돼 있지 않으므로 Security model과 배포 문서에서 확인한다.
- Tunnel token은 `$DIR/.env`에 저장되는 유효한 secret이다. 재현 기록에는 파일 위치, 권한, Git 제외 여부, 담당자만 기록한다.

## 배포 검토

현재 transport 제공자, 가용성·지원 조건, CA·token 수명주기, 민감 데이터 처리 조건별로 확인일과 근거를 붙인다. 커밋은 고지 문구의 변경 이력을 추적하는 데 사용한다. 배포 방식은 [[tech/devtools/mcp-tunnel-setup/02-ecosystem|경로 비교]]에서 검토한다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [Security model](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/security)
