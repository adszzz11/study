---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 · 재현 기록과 배포 검토

## 프로젝트 1. 버그 제보를 재현 가능한 기록으로 바꾸기

가상의 제보는 “Alpha 업데이트 후 CLI 출력이 달라졌다”이다. 기존 검증 버전과 대상 버전을 동일한 조건에서 비교할 수 있게 아래 표를 채운다.

| 기록 항목 | 기준 환경 | 비교 환경 |
|---|---|---|
| 버전 | 기존 검증 버전 기록 | `0.181.0-alpha.20` |
| 전체 Commit SHA | 조사 필요 | `11dcfa8` 접두사만 확인 |
| OS / CPU / 설정 | 기록 필요 | 기준과 동일하게 구성 |
| 입력 | 비밀값 없는 최소 예제 | 같은 예제 사용 |
| 출력 / 종료 코드 | 관찰값 기록 | 미실행 |

- [ ] [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|태그 검증 실습]]으로 소스 기준점을 기록한다.
- [ ] 검증 가능한 실행 파일이 있을 때만 격리 환경에서 비교한다.
- [ ] 입력과 기대 결과, 실제 차이, 반복 횟수를 남긴다. 실행하지 못한 경우 막힌 단계를 적는다.

완료 기준은 다른 사람이 같은 조건으로 재시도할 수 있거나, 부족한 자료를 정확히 식별할 수 있는 기록이다.

## 프로젝트 2. Assets 검토표 작성

| 확인 대상 | 수집 당시 상태 | 추가로 필요한 근거 |
|---|---|---|
| 다운로드 항목 | 2개 표시 | 각 파일명과 URL |
| 용도 | 미확인 | 소스 아카이브 또는 실행 파일 구분 |
| 호환성 | 미확인 | macOS·Linux·Windows 및 ARM64·x86_64별 지원 명세 |
| 무결성과 출처 | 미확인 | 공식 Checksum, 서명과 검증 결과 |

**판정 예시** — 현재는 운영 업데이트를 보류하고 기존 검증 버전을 유지한다. 대상 플랫폼의 파일과 출처를 확인하면 격리 실험을 진행한다. 운영 전환은 변경 내역, 회귀 테스트 결과, 이전 버전으로 복구하는 절차까지 검토한 뒤 결정한다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.20
- https://docs.github.com/en/repositories/releasing-projects-on-github/about-releases
