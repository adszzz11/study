---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# What, Why & Features

## What

`openai/codex`의 GitHub Releases 페이지에는 태그 `rust-v0.180.0-alpha.1`, 제목 `Release 0.180.0-alpha.1`, 커밋 축약 ID `ce30899`가 표시된다. 수집본은 `imac-oai`의 태그 기록과 표시 시각 `14 Dec 19:24`를 담고 있다. 이 시각의 연도와 시간대는 미확인이다.

## Why

`alpha.1`은 이름에서 프리릴리스 성격을 드러낸다. 출시 목적, 목표 사용자층, 추가 기능과 버그 수정은 수집본에서 확인할 수 없다. 실무에서는 릴리스 식별에 태그를, 변경 범위 검토에 기준 태그와 diff를, 배포 검증에 개별 파일의 메타데이터를 사용한다. 수집본은 릴리스 식별에 필요한 근거를 제공한다.

## Features

| 관점 | 관측값 | 추가로 필요한 근거 |
|---|---|---|
| 릴리스 식별 | `openai/codex`, `rust-v0.180.0-alpha.1`, `Release 0.180.0-alpha.1` | 정확한 대상 식별에는 이 필드들을 기록한다. |
| 소스 연결 | 축약 ID `ce30899` | 소스 재현에는 전체 커밋 ID, 이력 확인에는 커밋 내용과 상위 커밋이 필요하다. |
| 변경 추적 | `Compare` 로딩 오류 | 기준 태그와 두 스냅샷을 확보해 기능 변경, 회귀, 호환성 영향을 검토한다. |
| 배포 표면 | `Assets 2`, 목록 로딩 오류 | 파일명, 파일 형식, 플랫폼, checksum, 서명 여부를 개별 항목에서 확인한다. |

관측 가능한 구조는 **저장소 → 릴리스 태그 → 커밋 축약 ID**와 **릴리스 → Assets 수치**다. 모듈 경계, 런타임, 모델 연동, 의존성을 조사하려면 해당 소스 스냅샷이 필요하다. `Assets 2`는 화면에 표시된 항목 수이며 플랫폼 수와 실행 파일 수는 미확인이다.

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석 홈]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.1
