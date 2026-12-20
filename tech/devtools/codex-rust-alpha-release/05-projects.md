---
date: 2026-12-21
tags: [tech]
type: tech-tool-study
status: draft
---

# 적용 프로젝트

[[tech/devtools/codex-rust-alpha-release/README|릴리스 분석]]

## Pre-release 채택 점검표

| 항목 | 초안 |
| --- | --- |
| 후보 | `rust-v0.180.0-alpha.12` |
| 표시 버전과 짧은 커밋 | `0.180.0-alpha.12`, `a1dc8be` |
| 게시 상태 | `github-actions`, `Pre-release`, `20 Dec 22:30` |
| 대상 OS·CPU와 설치 자산 | 환경별 대상 파일, 형식, 검증 자료 기록 대기 |
| 설치 및 대표 작업 | 설치 결과, 실행 파일 버전, 대표 작업 결과 기록 대기 |
| 복귀 기준 | 기존 검증 버전, 복귀 조건과 확인 방법 기록 대기 |

## 기존 버전 대비 회귀 평가안

1. 같은 테스트 저장소 커밋에서 기존 검증 버전과 Pre-release를 각각 시작한다.
2. 두 실행에 같은 환경과 입력을 사용해 초기 실행과 대표 코드 수정 작업을 비교한다.
3. 시작 성공 여부, 생성된 diff, 테스트 결과, 종료 상태를 버전별로 기록한다.
4. 이전에 성공한 필수 작업이 후보에서 재현 가능하게 실패하면 회귀 후보로 기록한다. 원인 커밋은 변경 내역을 확보한 뒤 별도로 조사한다.

## Sources

- [openai/codex GitHub Release — rust-v0.180.0-alpha.12](https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.12)
