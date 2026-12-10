---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 경로 판정

```text
현재 python3에서 claude_agent_sdk import 성공 → 관리 설치 생략

관리 설치가 필요한 경우
  SECURITY_WARNINGS_STATE_DIR 미설정 또는 빈 값
  + CLAUDE_PLUGIN_DATA가 절대 경로     → CLAUDE_PLUGIN_DATA
  그 외                               → state_dir()

관리 설치 디렉터리                     → agent-sdk-venv (또는 agent-sdk-libs)
공식 marketplace 데이터 폴더 예시       → ~/.claude/plugins/data/security-guidance-claude-plugins-official/
기존 기본 상태 디렉터리                 → ~/.claude/security/
```

공식 README는 플러그인 `2.0.24` 이전과 Claude Code `2.1.78` 이전의 기본 SDK 설치 경로를 `~/.claude/security/`로 안내한다.

## 실패와 재시도

| 증상 | 대기 또는 리뷰 동작 |
|---|---|
| 일반 설치 실패 | 10분 후 재시도. 연속 실패 시 대기를 두 배씩 늘려 최대 4시간까지 적용 |
| `pip` timeout | 1시간 대기 |
| 설치 프로세스 강제 종료 | 하루 대기 |
| 일반 커밋 리뷰에서 신규 SDK 미준비 | `single-request review` |
| SDK 필수 리뷰에서 신규 SDK 미준비 | 기존 관리 설치 사용 |

원인을 고친 뒤 실제 설치 기준 폴더에 남아 있는 `agent-sdk-venv.failed`, `agent-sdk-venv.timeout`, `agent-sdk-venv.cooldown`을 지우면 다음 세션에서 설치를 다시 시도한다.

## 기존 설치가 남아 있을 때

- 신규 관리 설치가 `NOOP_VENV` 또는 `NOOP_TARGET`으로 확인됐는지 본다.
- 신규 설치의 `mtime`이 14일을 초과하고 삭제 후보가 신규 설치보다 오래되었는지 본다.
- 인접 `security-guidance-*` 설치의 완료 여부, 신규 설치의 SDK import 가능 여부, 기존 위치의 build lock을 확인한다.
- `old-sdk-venv`와 `old-sdk-libs`는 삭제를 위해 rename된 경로다. 삭제가 중단되면 이후 정리 실행에서 다시 처리할 수 있다.

## Sources

- 경로, 버전, 재시도 안내 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/README.md>
- 기존 설치 정리 변경 — <https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a>
