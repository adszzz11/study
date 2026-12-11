---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

| 프로젝트 | 적용 범위 | 완료 기준 |
|---|---|---|
| 팀 업그레이드 회귀 검증 | 공유 worktree 삭제, VS Code 동시 편집과 터미널 승인, 분기 세션 Rewind를 테스트 저장소에서 검증한다. | 남은 세션의 worktree와 미커밋 변경, 승인 후 사용자 편집, 원본 세션만 변경한 파일이 보존된다. |
| 원격 세션 재개 검증 | Cloud·self-hosted 세션에서 Stop을 검증하고 보존 디스크를 쓰는 runner에서 재개한다. | Stop 후 이전 메시지와 자체 주기의 `/loop`가 재실행되지 않는다. 보존 디스크의 재개 브랜치와 작업 상태를 기록했다. |
| CI 실패 처리 | Prompt 구성 실패를 두 출력 형식으로 실행하고 10분 초과 timeout 경로를 점검한다. | 종료 코드 `1`이 실제 CI 실패 분기로 전달된다. 장시간 fixture는 설정된 timeout 안에 완료된다. |
| MCP 결과 소비 | 가짜 secret 조회와 50,000자 초과 백그라운드 결과를 시험한다. | 조회는 `[REDACTED]`를 반환하고 후속 단계가 파일 결과를 빠짐없이 읽는다. |
| 운영 대시보드 | 실패 turn, runner 큐 대기 시간, secret 만료와 Git 자격 증명 문제를 점검한다. | 테스트 실패가 trace와 경보 쿼리에 반영된다. 배정 대기 시간과 작업 시간을 각각 조회하고 만료 및 자격 증명 신호를 찾을 수 있다. |

항목별로 버전, 실행 환경, 기대 결과, 실제 결과를 기록한다. 실습 절차는 [[tech/devtools/claude-code-release-2-1-346/04-learning/01-getting-started|시작하기]]와 [[tech/devtools/claude-code-release-2-1-346/04-learning/02-deep-dive|Deep Dive]]에 있다.

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
