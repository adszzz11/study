---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

## 명령과 설정

| 항목 | 확인할 내용 |
|---|---|
| `claude --version` / `claude doctor` | 설치 버전과 설정 진단. Doctor는 대부분의 잘못된 managed sandbox 값을 표시한다. |
| `/workflows` → `p` | 실패·중단 workflow 재개. 완료 agent는 다시 실행하지 않는다. |
| `/changelog` | 최근 업데이트 이후 변경을 조회하고 검색한다. `/release-notes`도 동작한다. |
| `/login` | 관리형 Enterprise 조직에서 Vertex AI Workforce Identity 또는 Foundry Entra ID 로그인. |
| `claude auth login` / `claude auth logout` | 기존 `claude login`·`claude logout`이 안내하는 CLI 명령. |
| `permissions.webFetchAllowRulesSkipAsk` | 관리자가 허용한 WebFetch 사이트는 일괄 `ask`가 있어도 확인 생략. |
| `sandbox.allowManagedExcludedCommandsOnly` | Sandbox 제외 명령을 관리자만 지정. |
| `sandbox.autoAllowBashIfSandboxed` | Auto mode에서 sandboxed Bash를 자동 승인하지 않는다. Bash 전체 `ask` 적용. |
| `/model` / `modelPicker` | 실제 가용 모델 선택 확인. Bedrock·Vertex에서 이전 버전을 포함한 목록을 관리. |
| `/fast` | 구독자의 usage credits 사용 안내 확인. Remote Control 모델 메뉴 전환은 지원 세션에서 v2.1.340 이상. |
| `/autocompact` | 같은 모델의 이후 cloud 세션 대부분에 값 저장. Terminal·VS Code는 v2.1.340 이상. |
| `canonical_model` / `context_window.context_window_size` | 각각 OTel의 provider 공통 모델 이름과 hook이 받는 context window 크기. |

## Runner 수치와 조건

| 항목 | 릴리스 노트 기준 |
|---|---|
| 등록 중 `/healthz` | 응답 없음. Liveness probe에 2분 이상 부여. |
| Runner 종료 | 최소 110초 유예. |
| 느린 push | `--push-outcome-on-release`로 세션이 최대 15분 유지될 수 있음. 해당 옵션 사용 시 세션별 새 디스크 사용. |
| `--hooks-dir` | 60초 동안 멈추거나 오류가 나면 runner 또는 세션 시작 실패 가능. |
| TLS 검사 proxy | Anthropic-managed Git에 `GIT_SSL_CAINFO`로 CA 파일 지정. |
| Prompt 교체 | Wrapper prompt flag의 `-file` 형식 사용. 텍스트 flag는 서버 프롬프트에 추가. |

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
