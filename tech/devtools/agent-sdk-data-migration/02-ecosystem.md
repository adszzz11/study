---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## 설치와 리뷰 방식 비교

| 방식 | 적용 조건 | 수명주기와 운영상 차이 |
|---|---|---|
| 플러그인 데이터 폴더 | 유효한 `CLAUDE_PLUGIN_DATA`, 상태 경로 override 없음, 현재 Python의 SDK import 불가 | 업데이트 간 재사용하고 uninstall 시 함께 제거한다. 구버전에서 전환할 때 한 번 재설치한다. |
| 기존 상태 디렉터리 | 데이터 폴더가 없는 런타임 또는 사용자 지정 상태 경로 | 기존 방식의 관리 설치를 유지한다. 데이터 폴더로 전환하는 환경에서는 SDK 필수 리뷰의 임시 설치 위치가 될 수 있다. |
| 현재 Python의 SDK | 현재 `python3`에서 `claude_agent_sdk` import 가능 | 별도 관리 설치를 생략한다. 업데이트와 제거는 해당 Python 환경에서 관리한다. |
| `single-request review` | 일반 커밋 리뷰에서 관리 설치를 사용할 수 없는 경우 | SDK가 준비되지 않아도 일반 커밋 리뷰를 유지한다. SDK 필수 환경의 전환에는 기존 관리 설치를 사용한다. |

## Claude Code CLI 선택

| 세션 | README가 설명하는 리뷰 실행 파일 |
|---|---|
| 일반 agentic 커밋 리뷰와 Claude 앱 게이트웨이 `/login` 세션 | 설치된 Claude Code CLI |
| Bedrock, Vertex, Foundry | SDK에 번들된 Claude Code CLI 또는 `SG_AGENTIC_CLI_PATH`로 지정한 실행 파일 |
| Windows의 agentic 커밋 리뷰 | `SG_AGENTIC_CLI_PATH` 지정값 또는 번들 CLI. 번들이 없으면 `~\.local\bin\claude.exe`와 `PATH`를 확인한다. |

장애를 조사할 때는 Python이 SDK를 import한 위치와 리뷰가 실행한 CLI 경로를 각각 기록한다. 두 값은 서로 다른 설정과 분기로 결정된다.

## Sources

- 설치 경로와 리뷰 실행 파일 설명 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/README.md>
- SDK 로딩과 리뷰 분기 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/llm.py>
