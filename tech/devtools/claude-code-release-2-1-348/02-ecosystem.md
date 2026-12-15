---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 실행 환경 비교

| 선택지 | v2.1.348에서 확인할 기능 | 검증할 작업 |
|---|---|---|
| Claude Code 터미널 | Fullscreen 텍스트 선택과 링크 열기, screen reader 권한 프롬프트의 note 필드 및 링크 주소 표시 | 키보드와 screen reader로 승인하고 링크 열기 |
| `claude -p` | 설정 백업 복구 옵션, managed hook 경고, Claude 플랜에서 Console API key로 넘어가기 전 중단 | 응답·표준 오류·종료 코드를 수집하는 배치 실행 |
| Claude Code for VS Code | Git 저장소에서 auto·bypass permissions 모드의 Bash 변경을 Review Session Changes에 표시한다. 채팅이나 Find 입력으로 우발적으로 권한에 응답하거나 rewind가 미저장 텍스트를 지우던 문제를 수정했다. | IDE에서 권한을 승인하고 세션의 변경 파일 검토 |
| Cloud·Remote Control | Desktop과 web에서 base 브랜치 대비 뒤처진 정도와 PR에 새로 가져올 커밋을 표시한다. 일부 web 세션에 Copy conversation 또는 `/memory`가 제공된다. | 원격 재접속 후 파일의 rewind 결과와 브랜치 상태 확인 |
| Self-hosted runner | 관리자 화면에서 runner 무응답, 연결된 runner 없이 대기 중인 세션, 시작 실패 뒤 재시도 대기를 구분한다. | 저장소 준비와 runner 연결 상태를 관리자 화면 및 메트릭으로 확인 |
| GitHub Copilot | GitHub가 작업·프로젝트·자동화를 위한 AI coding agent로 소개하는 외부 제품이다. | 제품 소개 수준에서 용도를 비교한다. 세션 복구와 runner 정책 비교에는 별도 제품 문서가 필요하다. |

`claude -p`에서 계정 전환을 의도한 경우 `--fork-session` 또는 `--allow-account-switch`를 사용한다. VS Code는 `/fork`를 제공한다. 배치 환경에서의 확인 절차는 [[tech/devtools/claude-code-release-2-1-348/05-projects|Projects]]에 있다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
