---
date: 2026-12-24
tags: [tech]
type: tech-tool-study
status: draft
---

# 팀에 적용하는 프로젝트

| 프로젝트 | 구현안 | 완료 기준 |
| --- | --- | --- |
| 배치·리뷰 실행 표준화 | `exec`와 `review`가 각각 지원하는 옵션을 스크립트에 명시한다. 로컬 `exec`의 웹 검색, memory 읽기, reviewer는 호출 단위로 관리하고 service tier는 새 로컬 대화에서 설정한다. | 명령에서 실행 의도를 확인할 수 있고, 관리 환경에서 기대한 reviewer가 선택된다. 새 대화와 재개 대화의 시험 결과가 남아 있다. |
| 장기 MCP 진행 표시 | app-server 클라이언트가 진행 업데이트를 화면에 반영하고 최종 결과를 받으면 성공 또는 실패를 표시한다. 동일 작업을 TUI와 `codex exec`에서도 관찰한다. | 작업이 실행 중일 때 진행 상태가 보이고, 완료 여부가 최종 결과와 일치한다. |
| 업그레이드 회귀 검증 | 부분 로딩 상태의 `/export`, Cloud 재연결, 긴 새 입력을 포함한 compaction, 승인된 Linux sandbox 동시 실행 테스트를 점검한다. | 내보내기에 예상 메시지가 모두 포함된다. 확인된 메시지가 한 번만 남고 중단된 입력을 확인할 수 있다. 접근 제약과 사용 중인 mount가 유지된다. |

## 결과 기록 예시

```text
버전 / OS / 실행 경로:
입력 또는 테스트 식별자:
기대 결과:
관찰 결과:
증거 위치:
판정:
```

[[tech/devtools/codex-rust-release/README|학습 경로]] · [[tech/devtools/codex-rust-release/04-learning/02-deep-dive|심화 실습 절차]]

## Sources

- [Codex Rust v0.180.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.180.0)
