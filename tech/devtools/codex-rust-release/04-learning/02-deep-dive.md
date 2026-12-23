---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 — 장기 작업과 세션 복구

## MCP task의 생명주기

사용 가능한 task 반환형 MCP 도구에서 입력이 작은 작업을 정한다. 같은 입력으로 TUI와 `codex exec`를 실행하고 시작, 진행, 완료 시각을 각각 기록한다. 자체 app-server 클라이언트가 있으면 수신한 업데이트와 최종 결과를 해당 시각에 맞춰 비교한다.

| 단계 | 기록할 증거 |
| --- | --- |
| 시작 | 호출 시각과 표시된 도구 이름 |
| 진행 | 첫 업데이트 시각과 화면에 표시한 상태 |
| 완료 | 최종 결과를 받은 시각과 성공·실패 상태 |

취소, 재시도, 업데이트 전달 보장이 필요하면 사용 중인 서버와 클라이언트의 계약을 별도로 확인한다.

## 대화 복구

- **Pre-turn compaction** — 테스트 대화에 긴 기록을 쌓고 식별 문구를 넣은 큰 새 입력을 제출한다. 새 턴이 시작되기 전 compaction이 관찰되는지, 입력이 처리되는지 기록한다.
- **부분 로딩과 export** — 번호를 붙인 메시지로 긴 대화를 만들고, 일부 기록만 UI에 로드된 상태에서 `/export`를 실행한다. 예상 목록과 내보낸 파일의 메시지 순서와 개수를 맞춰 본다.
- **Cloud 재연결** — 테스트 스레드에 확인된 메시지와 중단된 입력을 각각 준비한다. 스레드를 다시 연 뒤 확인된 메시지가 한 번만 남는지, 중단 입력을 검토할 수 있는지 확인한다.

## 승인 선택과 Linux sandbox

- 관리된 테스트 환경에서 기본 설정과 명시적 reviewer 설정을 각각 사용하고, 정책이 적용된 뒤의 reviewer를 기록한다.
- Linux sandbox는 기존의 승인된 회귀 테스트로 검증한다. 허용·거부 결과가 기대값과 일치하는지, 동시 실행 구간에서 사용 중인 mount가 유지되는지 테스트 결과를 읽는다.
- 기록에는 OS, CLI 버전, managed policy 적용 여부, 기대 결과, 관찰 결과를 남긴다.

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/05-projects|업그레이드 검증에 적용]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
