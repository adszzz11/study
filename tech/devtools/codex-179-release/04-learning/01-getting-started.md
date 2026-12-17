---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/codex-179-release/README|릴리스 분석]]

## 버전 확인

Codex CLI가 설치된 테스트 저장소에서 버전을 확인한 뒤 TUI를 연다.

```sh
codex --version
codex
```

## 초안과 transcript 다루기

1. 입력창에 짧은 초안을 작성하고 보내기 전에 `Ctrl+X`를 누른 뒤 `o`를 누른다. 양쪽 사이드바가 숨겨지고 초안이 입력창에 남는지 본다.
2. 이전 답변에 공개 링크가 있는 transcript를 열고 선택 모드에서 Vim 스타일 yank로 한 줄을 복사한다. 링크 위에서 `Enter`를 눌러 열리는 주소를 확인한다.
3. 그룹으로 표시된 명령 기록이 있으면 개별 항목을 펼쳐 실행 기록을 확인한다.
4. Cloud 테스트 작업이 있으면 Agents overview에서 고정한 뒤 목록으로 돌아와 다시 연다. 공유 섹션을 쓸 수 없는 환경이라면 pin이 현재 기기 범위인지 확인한다.

| 기록 | 확인할 결과 |
|---|---|
| 초안 | 사이드바를 숨겨도 입력 텍스트 유지 |
| Transcript | 복사된 내용, 열린 링크, 펼친 개별 명령 확인 |
| Cloud pin | 작업을 다시 열 수 있는 위치와 pin의 적용 범위 확인 |

이어서 [[tech/devtools/codex-179-release/04-learning/02-deep-dive|Deep dive]]에서 연결과 권한의 동작을 살펴본다.

## Sources

- [Codex 0.179.0 릴리스 노트](https://github.com/openai/codex/releases/tag/rust-v0.179.0)
