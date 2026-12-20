---
date: 2026-12-21
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석]]

## 두 변경 구간 그리기

```text
직전 릴리스 태그 ── A ──► rust-v0.180.0-alpha.12 ── B ──► 수집 시점의 main
A  이번 릴리스까지 들어온 변경을 조사할 구간
B  릴리스 뒤 main에 들어온 변경을 조사할 구간
```

1. 직전 릴리스 태그와 이 태그가 가리키는 전체 SHA를 확보하면 A의 커밋 목록과 파일 diff를 검토한다.
2. 수집 시점의 `main` SHA를 확보할 수 있으면 이 태그와 비교해 B를 재구성한다. 수집본의 `1 commit` 표시는 B에 해당한다.
3. 파일 diff에서 런타임 관련 변경이 보이면 해당 코드와 테스트를 함께 검토한다. crate, CLI 실행 경로, 모델 연결, sandbox 관련 변경 여부는 태그의 `rust-` 접두사만으로 판단할 수 없다.

## 동작 차이 기록

동일한 테스트 저장소 상태, 입력, 설정에서 두 버전을 실행한다. 버전별 수정 파일과 diff, 실행 시간, 종료 상태를 기록한다. 재현 가능한 동작 차이가 나오면 A의 변경 목록과 대조할 가설을 세운다. 원인 커밋을 특정하려면 별도의 재현과 검증이 필요하다.

## Sources

- [openai/codex GitHub Release — rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12)
