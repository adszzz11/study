---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

[[tech/devtools/codex-179-release/README|릴리스 분석]]

| 프로젝트 | 적용 방법 | 결과물 |
|---|---|---|
| 팀 Cloud 작업 운영 파일럿 | 자주 확인하는 Cloud 스레드를 Agents overview에 고정한다. 공유 섹션이 있는 환경과 device-local pin을 쓰는 환경에서 재진입 시간을 각각 재고, 재연결 후 표시 상태도 기록한다. | 작업 재진입 시간, pin 적용 범위, 중복·부분 응답 표시 여부 |
| MCP 연동 상태 점검 | 테스트 서버의 로그인, 도구 목록, 무해한 읽기 전용 호출을 기록한다. 일시적 시작 장애가 복구된 뒤 다음 턴에서 같은 점검을 반복한다. | 클라이언트 재시작 없이 호출이 회복되는지, 어느 단계에서 실패했는지 |
| 업그레이드 전후 비교 | 현재 팀 버전과 0.179.0을 같은 저장소·모델·네트워크 조건에서 실행한다. TUI 시작과 여러 요청이 발생하는 턴을 반복 측정하고 실제 사용하는 플랫폼의 통합 기능을 확인한다. | 시작 시간의 중앙값, 연결 설정 시간, 플랫폼별 기능의 확인 결과 |

## 플랫폼별 확인 항목

- **Alpine Linux ARM64**에서 번들 `ripgrep`을 사용하는 검색이 테스트 저장소에서 동작하는지 본다.
- **WSL**에서는 PNG 형식으로만 제공되는 클립보드 이미지를 TUI 입력창에 붙여 넣는다.
- **macOS·Linux**에서는 사이드바에 표시된 파일을 열고 파일 관리자에서도 같은 경로가 표시되는지 본다.

승인 이벤트와 성능 측정 시점은 [[tech/devtools/codex-179-release/04-learning/02-deep-dive|Deep dive]] 기준을 쓴다.

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
