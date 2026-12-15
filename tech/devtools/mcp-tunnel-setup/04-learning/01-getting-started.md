---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 첫 MCP 호출

1. 샘플 데이터만 반환하는 private MCP server와 예상 응답을 준비한다.
2. Console에서 권한이 있는 사용자가 tunnel을 만들고 CA를 업로드한다. 재현할 때 필요한 Console 작업 담당자를 기록한다.
3. `create-docker-mcp-tunnel` 가이드에 따라 수동 credentials로 Docker Compose를 구성하고 실행한다. Deployment directory, route, tunnel domain, Claude의 전체 호출 URL을 기록한다.
4. Claude에서 기록한 URL로 테스트 도구를 호출한다. 예상한 샘플 응답이 돌아오면 검증을 완료한다.

## Token 파일 확인

배포 디렉터리에서 아래 명령을 실행한다. 두 명령은 token 값을 출력하지 않는다.

```sh
ls -l .env
git check-ignore -- .env
```

- `.env` 권한이 `-rw-------`(숫자 모드 `600`)인지 확인한다. 필요하면 `chmod 600 .env`를 실행한다.
- Git 저장소 안에서는 두 번째 명령이 `.env`를 출력하는지 확인한다. Git에 이미 추적된 파일은 ignore 규칙으로 제외되지 않는다. 확인 시 `git ls-files -- .env` 출력이 비어 있어야 한다.

호출이 실패하면 [[tech/devtools/mcp-tunnel-setup/04-learning/02-deep-dive|연결·route·URL 점검]]으로 이동한다.

## Sources

- [GitHub 커밋 #7361](https://github.com/anthropics/claude-plugins-official/commit/13c93bde72a6e3b1d001eab1bec73f9177f4fe1c)
- [MCP tunnels overview](https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview)
