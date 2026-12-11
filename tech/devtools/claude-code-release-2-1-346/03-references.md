---
date: 2026-12-12
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/claude-code-release-2-1-346/README|학습 노트 처음으로]]

## 릴리스 원문 읽기

GitHub 공개 시각은 2026-12-11 19:54 UTC, 한국 표준시로 2026-12-12 04:54다. 아래 검색어로 릴리스 본문에서 조건을 확인할 수 있다.

| 본문 검색어 | 확인할 근거 |
|---|---|
| `Summarize from here`, `Monitor`, `kept disk` | 대화 이력, subagent 결과, 보존 디스크 재개의 적용 조건 |
| `Changed (breaking)`, `bwrapPath`, `read-only` | Linux 바이너리 선택과 macOS·Linux 패키지 설치 경계 |
| `can't build its prompt`, `over 10 minutes` | 종료 코드 변경이 적용되는 출력 형식과 timeout 수정이 적용되는 호출 환경 |
| `[REDACTED]`, `50,000`, `tools.listChanged` | MCP 조회, 결과 저장, 도구 목록 갱신 |
| `error.type`, `OTEL_LOG_SYSTEM_PROMPTS`, `cc_entrypoint` | 실패 span, 프롬프트 기록 설정, gateway 요청 메타데이터 |
| `session_queue_wait_seconds`, `30 days` | Runner 배정 대기 시간과 환경 secret 만료 신호 |
| `[VSCode]`, `Rewind code` | IDE 편집, 입력 복원, 분기 세션 Rewind |

실습의 기대 결과는 v2.1.346 릴리스 설명을 기준으로 한다. 설치 버전과 실행 환경, fixture, 관찰 결과를 기록하면 팀의 회귀 검증 근거로 사용할 수 있다.

## Sources

- [Claude Code v2.1.346 GitHub Release](https://github.com/anthropics/claude-code/releases/tag/v2.1.346)
