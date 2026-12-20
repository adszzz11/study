---
date: 2026-12-21
tags: [tech]
type: tech-tool-study
status: draft
---

# 릴리스 개요

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석]]

## What

`rust-v0.180.0-alpha.12`는 `openai/codex`의 GitHub Release 태그다. 표시 제목은 `0.180.0-alpha.12`이며, 버전의 `alpha.12` 접미사와 GitHub의 `Pre-release` 표시로 배포 단계를 식별할 수 있다.

## Why

도입 검토에는 릴리스 식별, 변경 내용 파악, 대상 환경의 설치 가능성 확인이 필요하다. 수집본의 태그와 짧은 커밋 식별자로 후보를 등록할 수 있다. 빌드 목적과 수정 사항을 파악하려면 릴리스 본문이나 비교 내역이 필요하고, 설치 후보를 고르려면 자산별 정보가 필요하다.

## 핵심 특징과 아키텍처

| 관점 | 수집본에서 확인된 값 | 추가 확인 항목 |
| --- | --- | --- |
| 릴리스 식별 | `rust-v0.180.0-alpha.12`, `0.180.0-alpha.12`, `a1dc8be` | 전체 커밋 SHA |
| 게시 | `github-actions`, `20 Dec 22:30`, `Pre-release` | 게시 시각의 연도와 시간대, 빌드 workflow, 테스트 결과, 승격 조건 |
| 배포 자산 | `Assets 196`, 자산 목록 로딩 오류 | 파일명, OS·CPU, 패키지 형식, 체크섬 |
| `main`과의 관계 | 수집 시점에 `1 commit to main since this release` 표시 | 해당 `main` 커밋의 SHA와 변경 내역 |
| 런타임 | 태그의 `rust-` 접두사 | crate 구성, CLI 실행 경로, 모델 연결, sandbox 구현 |

## Sources

- [openai/codex GitHub Release — rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12)
