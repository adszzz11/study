---
date: 2026-12-26
tags: [tech]
type: tech-tool-study
status: draft
---

# Codex Alpha 빌드 식별하기

## What

| 수집 항목 | GitHub 화면에 표시된 값 |
|---|---|
| Repository | `openai/codex` |
| Tag | `rust-v0.181.0-alpha.22` |
| Release | `0.181.0-alpha.22` · Pre-release |
| 게시 계정 | `github-actions` |
| 공개 시각 | 12월 25일 04:29 (연도와 시간대 미표기) |
| Commit | `cacd49c` · Verified |
| GPG Key ID | `B5690EEEBB952194` |
| Assets | 196개 (목록 로딩 오류) |
| 공개 이후 main 커밋 | 수집 시점 0개 |

## Why

같은 목표 버전을 향해 여러 빌드가 나올 때 “0.181을 썼다”는 기록만으로는 재현할 빌드를 고르기 어렵다. 전체 Tag를 기록하면 배포 페이지를 다시 찾을 수 있고, Commit SHA까지 기록하면 나중에 Tag가 가리키는 소스가 달라졌는지도 비교할 수 있다.

## 버전 읽기

```text
rust-v  0.181.0  -alpha.22
접두어   버전 코어   사전 릴리스 식별자
```

- `rust-v`는 저장소의 Tag 접두어다. SemVer 형식으로 읽을 부분은 그 뒤부터다.
- `0`, `181`, `0`은 각각 Major, Minor, Patch다. SemVer에서 Major 0은 초기 개발 단계로, 호환성을 별도로 확인해야 한다.
- `alpha`와 `22`는 점으로 구분된 식별자다. SemVer 우선순위 예시는 `0.181.0-alpha.9 < 0.181.0-alpha.22 < 0.181.0`이다. 숫자 식별자는 정수로 비교한다.

이 예시는 정렬 규칙을 설명한다. 앞선 번호가 모두 게시됐는지, Codex가 SemVer를 공식 정책으로 채택했는지는 확인되지 않았다.

## 배포 구조

```text
openai/codex
└─ Release (Pre-release, github-actions)
   ├─ Tag rust-v0.181.0-alpha.22 → Commit cacd49c (Verified)
   └─ Assets 196개
```

이 그림은 공개 객체의 연결 관계를 보여준다. 게시 계정만으로 빌드 환경, 테스트 통과 여부, Workflow 실행 순서를 알아낼 수 없다. CLI, Agent Runtime, Sandbox, MCP 및 Rust Crate 변경은 소스 비교가 필요하다.

`0 commits to main since this release`는 화면을 수집한 순간의 비교 결과다. 다른 브랜치의 작업이나 현재 최신 버전, 정식 출시 계획은 이 수치로 판단할 수 없다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [GitHub Release · rust-v0.181.0-alpha.22](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.22)
- [Semantic Versioning 2.0.0](https://semver.org/lang/ko/)
