---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet · Codex Rust Alpha 릴리스 확인

| 바로 찾을 값 | 내용 |
|---|---|
| 저장소 | `openai/codex` |
| 태그 | `rust-v0.181.0-alpha.20` |
| 버전 | `0.181.0-alpha.20` |
| 기대하는 SHA 접두사 | `11dcfa8` |
| Release Notes | `Release 0.181.0-alpha.20` |

## 로컬 조회

태그가 있는 Codex 저장소에서 실행한다.

```bash
ref='refs/tags/rust-v0.181.0-alpha.20^{commit}'
git rev-parse --verify "$ref"
git show --no-patch --format=fuller "$ref"
git log -1 --oneline "$ref"
```

## 빠른 판단

- **정렬** — 같은 기본 버전에서 `alpha.9 < alpha.20`이다. 숫자 식별자는 정수로 비교한다.
- **재현** — 접두사가 일치하면 전체 SHA와 실행 환경을 기록한다. 불일치하면 저장소와 태그를 다시 확인한다.
- **배포** — `Assets 2`만으로 바이너리 개수나 지원 OS를 확정할 수 없다.
- **변경점** — 본문에 설명이 없으면 기능·성능·보안 변화는 미확인으로 둔다.

## 복사용 기록 양식

```text
조회 일시와 시간대 =
태그 / 전체 SHA =
비교 기준 버전 =
파일명 / OS / CPU =
Checksum / 서명 검증 결과 =
재현 입력 / 관찰 결과 =
보류 사유 또는 다음 조치 =
```

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20
- https://git-scm.com/docs/git-rev-parse
