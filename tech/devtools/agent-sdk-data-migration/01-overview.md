---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/agent-sdk-data-migration/README|학습 홈]]

## What

`security-guidance`는 Claude Code의 Python hook에서 SDK를 사용해 리뷰를 실행한다. `_base.agent_sdk_dir()`가 관리 설치의 위치를 결정하고, `ensure_agent_sdk.py`가 현재 `python3`에서 SDK를 import할 수 있는지 확인한 후 필요한 경우 `pip`로 설치한다. `llm.py`는 현재 Python의 import를 먼저 시도하고 필요하면 관리 설치의 `site-packages`를 사용한다.

## Why

기존 기본 경로인 `~/.claude/security/`는 세션 상태와 SDK를 함께 보관했다. 업데이트 간 SDK를 재사용할 수 있었지만 같은 사용자 아래의 여러 플러그인·Claude Code 버전이 하나의 관리 설치를 공유했다. 플러그인별 데이터 폴더로 옮기면 업데이트 간 재사용을 유지하면서 uninstall 때 설치물까지 회수할 수 있다. 코드 주석은 SDK 재설치에 30–60초가 걸릴 수 있다고 설명하며, 플러그인 README는 기존 설치 크기를 약 450 MB로 안내한다.

## 특징

| 구성 요소 | 역할 |
|---|---|
| `_base.agent_sdk_dir()` | 사용자 지정 상태 경로가 없고 `CLAUDE_PLUGIN_DATA`가 절대 경로면 데이터 폴더를 선택한다. 그 외에는 `state_dir()`를 사용한다. |
| `ensure_agent_sdk.py` | SDK를 import할 수 있으면 별도 설치를 생략한다. 관리 설치가 필요하면 기본적으로 `agent-sdk-venv`를 준비한다. 정리 코드에는 `agent-sdk-libs`도 있다. |
| `llm.py` | 일반 커밋 리뷰는 신규 관리 설치를 찾고, SDK 필수 리뷰는 신규 설치 완료 전 상태 디렉터리의 기존 설치를 사용할 수 있다. |
| `security_reminder_hook.py` | 비동기 bootstrap의 설치 상태 확인과 spawn 제한 마커에 새 SDK 경로를 사용한다. |

- 일반 커밋 리뷰는 신규 SDK가 준비되기 전이나 `pip` 장애가 지속될 때 `single-request review`로 이어진다.
- 리뷰가 꺼져 있거나 현재 Python이 SDK를 직접 제공하면 새 관리 설치를 만들 필요가 없다. 이 경우 기존 SDK는 남는다.
- 기본 상태·데이터 디렉터리는 생성 시 `0o700`을 요청한다. 비Windows에서 기본 경로가 사용자 소유의 실제 디렉터리면 그룹·기타 사용자 권한을 좁힌다. 기본 디버그 로그는 심볼릭 링크를 건너뛰며 지원되는 플랫폼에서 `O_NOFOLLOW`를 사용한다. `SECURITY_GUIDANCE_DEBUG_LOG`로 명시한 경로에는 별도 정책을 적용한다.

## Sources

- 플러그인 README — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/README.md>
- 경로 선택과 기본 권한 — <https://github.com/anthropics/claude-plugins-official/blob/2ae02e543aee2bc526663eba5568e50f0fd2a70a/plugins/security-guidance/hooks/_base.py>
- 부트스트랩과 리뷰 분기 — <https://github.com/anthropics/claude-plugins-official/commit/2ae02e543aee2bc526663eba5568e50f0fd2a70a>
