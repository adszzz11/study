---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem과 실행 경로 비교

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

| 선택지 | 적합한 작업 | v2.1.347에서 확인할 조건 |
|---|---|---|
| `/code-review` + `/eval-builder` | 현재 변경 검토, 과거 PR을 이용한 팀 규칙 평가 | 평가 기능은 유료 플랜 베타다. Graphite·git-town에서 현재 브랜치와 전체 스택 범위를 구분한다. |
| 대화형 CLI·VS Code·Claude Desktop | 승인 입력, 세션 재개와 fork, VS Code의 저장 전 파일 참조 | VS Code와 background session의 계정·조직 변경 확인은 순차 배포된다. API key 또는 Console 계정 사용자도 `/desktop`과 `claude --desktop`을 쓸 수 있다. `/desktop`은 세션 복사 전에 확인을 받는다. |
| `claude -p`·Agent SDK·GitHub Actions | 비대화형 실행, 앱이나 CI에 통합 | `claude -p`는 승인 입력이 필요한 작업을 거부할 수 있으며 MCP 제공 skill 베타 범위 밖이다. SDK와 Actions에서는 shell 구문이 포함된 읽기 전용 Bash 명령에도 권한이 필요하다. |
| Claude Code on the web·self-hosted runner | 조직 공유 cloud 환경, runner 운영, 결과 파일 일괄 다운로드 | Team·Enterprise Owner는 개인 cloud 환경을 끌 수 있다. Runner 운영 시 연결 상태와 중첩 런타임 버전을 확인한다. |
| GitHub Copilot coding agent | 별도 검토 가능한 coding agent 후보 | 릴리스 페이지의 탐색 메뉴에는 작업·프로젝트·자동화용으로 소개된다. 기능 동등성과 성능은 동일한 테스트 조건에서 별도로 확인해야 한다. |

PR 규칙 튜닝은 고정된 diff와 기대 finding으로 시작한다. CI 전환 여부는 같은 읽기 전용 작업을 대화형 클라이언트와 CI에서 각각 실행해 승인 요구와 종료 상태를 비교해 판단한다.

## 기술 스택 요약

- 개발 환경은 Claude Code CLI, VS Code, Claude Desktop, Claude Code on the web을 포함한다.
- 자동화는 `claude -p`, Agent SDK, Claude Code GitHub Actions와 self-hosted runner를 사용한다.
- 기업 환경은 Bedrock·Vertex·Foundry, custom gateway, 관리형 IdP, MCP 서버와 연동한다.
- 운영 관측은 OpenTelemetry HTTP exporter와 runner의 `/healthz`, `/metrics`를 활용한다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
