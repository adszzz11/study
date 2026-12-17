---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/codex-179-release/README|릴리스 분석]]

| 하고 싶은 일 | 조작 또는 확인 |
|---|---|
| 초안을 남기고 양쪽 사이드바 숨기기 | TUI에서 `Ctrl+X` 후 `o` |
| 이전 응답 일부 복사 | Transcript 선택 모드에서 Vim 방식으로 yank |
| Transcript 링크 열기 | 선택 모드에서 링크 위에 커서를 두고 `Enter` |
| 묶인 실행 기록 확인 | 그룹 속 개별 명령 펼치기 |
| Cloud 작업 다시 찾기 | Agents overview에서 pin. 공유 섹션을 쓸 수 없으면 device-local pin 사용 |
| MCP 로그인 대상 선택 | TUI에서 `/mcp login` 서버 이름 자동 완성 사용 |
| MCP 초기화 장애 이후 확인 | 후속 턴에서 도구 목록 조회와 읽기 전용 호출을 각각 확인 |
| Cloud 재연결 이후 확인 | 완성된 응답이 한 번 표시되는지, 대체된 부분 응답이 남는지 확인 |
| 샌드박스 밖 재시도 확인 | 해당 재시도의 별도 승인 이벤트 확인 |
| 설치된 버전 확인 | 셸에서 `codex --version` |

```text
TUI 조작       Ctrl+X → o  /  선택 모드에서 Enter
MCP 슬래시 명령 /mcp login
셸 명령        codex --version
```

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
