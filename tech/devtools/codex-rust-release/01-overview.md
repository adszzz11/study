---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 실행 제어와 세션 안정성의 변경점

## What

v0.180.0은 Codex의 호출별 설정을 넓히고, 오래 걸리는 MCP 호출과 중단 이후의 대화 상태를 다루는 방식을 개선한 릴리스다.

## Why

- 리뷰와 배치 작업은 추론 수준, 출력 상세도, 웹 검색 및 memory 읽기 요구가 다르다. 호출에 옵션을 적으면 스크립트에서 의도한 실행 조건을 확인할 수 있다.
- MCP 도구가 task를 반환하면 호출 이후에도 작업이 이어진다. 진행 표시를 통해 사용자가 대기 중인 작업을 파악하고, 최종 결과로 완료 여부를 확인할 수 있다.
- Cloud 연결이 끊겼을 때는 확인된 메시지의 중복과 중단된 입력의 손실을 각각 막아야 한다. 긴 로컬 대화에서는 새 입력을 포함한 context 예산과 내보내기의 완전성도 확인해야 한다.

## 핵심 특징

| 영역 | 릴리스 변경 | 운영에서 확인할 항목 |
| --- | --- | --- |
| CLI | `exec`와 `review`에 `--effort` 추가. 로컬 실행은 `--verbosity`, `--reasoning-summary`도 지원 | 모델 추론 수준, 응답 상세도, 추론 요약 설정을 따로 기록 |
| 로컬 `exec` | 새 로컬 대화에 `--service-tier` 지원. 로컬 호출에서 `--approvals-reviewer`, `--web-search`, memory 읽기 제어 지원 | 새 대화와 재개 대화에서 적용 범위를 옵션별로 확인 |
| 승인 및 sandbox | 조건을 충족하는 `workspace-write` 세션에서 자동 승인 검토가 기본값. 명시적 reviewer 선택과 managed policy를 존중 | reviewer 선택과 실제 파일 접근 결과를 각각 기록 |
| Linux sandbox | symlink와 bind mount 경로에도 접근 제약을 유지하고 동시 실행 중 사용 중인 mount point를 보존 | 승인된 테스트 환경에서 접근 정책과 mount 수명을 각각 검증 |
| MCP | task를 완료까지 추적. TUI와 `codex exec`에 실시간 진행 표시. app-server 업데이트 수신 방식 문서화 | 호출 시작, 진행 업데이트, 최종 결과를 시간순으로 비교 |
| 대화 상태 | pre-turn auto-compaction에 새 입력 반영. Cloud 재연결 시 확인된 메시지 재전송 방지 및 중단 입력 보존. 부분 로딩 시 `/export` 누락 수정 | context 사용량, 전송 확인 상태, 내보낸 메시지 순서와 개수를 각각 점검 |
| TUI | 활성 턴 중 새 세션 시작, 이름이나 ID로 스레드 재개, 설정 열기. split view 양쪽 채팅에서 파일 링크 열기 | 로컬 문서와 미디어는 데스크톱 앱에서, 소스 위치는 사이드바에서 열리는지 확인 |
| 관측성 및 시작 비용 | OpenTelemetry 공통 resource attributes 예제, 기본 회전형 TUI 진단 로그, 진단 보고서에 최근 세션 로그 포함. Git checkout 조회 재사용과 설정 디렉터리 병렬 확인 | logs, traces, metrics의 리소스 속성을 대조하고 시작 시간은 별도 측정 |

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/04-learning/02-deep-dive|심화 실습]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
