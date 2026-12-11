---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

| 선택지 | 사용 방식 | 이 릴리스에서 확인할 경로 |
|---|---|---|
| Claude Code terminal | 대화형 명령 실행, 도구 승인, 세션 관리 | `/compact`, `/rewind`, `claude agents`, VS Code에서 편집한 diff의 터미널 승인 |
| Claude Code VS Code | IDE 안에서 편집과 검토, MCP 인증 | 동시 편집과 저장, 확장 재시작 후 미전송 입력, 분기 세션 Rewind, MCP 서버가 요청한 링크 열기 |
| `claude -p` / Agent SDK | CI와 앱에서 비대화형 호출 | 두 경로 모두 10분 초과 timeout 수정에 해당한다. 종료 코드 `1` 변경은 `claude -p`의 `text`·`json`에 명시돼 있다. |
| Cloud sessions | 원격 백그라운드 세션 | Stop 이후 실행 상태. 네트워크 정책이 사이트를 차단하면 허용된 공식 출처를 이용하거나 사이트 허용을 요청할 수 있다. |
| Self-hosted runner | 관리하는 runner에서 원격 세션 실행 | Stop, 보존 디스크 재개, 큐 대기 시간, 환경 secret 만료, Git 자격 증명 로그 |
| GitHub Copilot | AI coding agent 비교 후보 | 수집 자료가 GitHub 탐색 메뉴의 제품 소개에 한정돼 기능, 가격, 성능, 배포 방식의 동등성은 판단할 수 없다. |

터미널과 VS Code를 함께 쓰는 팀이라면 diff 생성 위치와 승인 위치를 검증 기록에 남긴다. 터미널에서 승인하는 경로에 해당 패치가 적용되므로 IDE 안에서만 승인해 본 결과와 구분할 수 있다.

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
