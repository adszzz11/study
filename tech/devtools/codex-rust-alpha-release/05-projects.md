---
date: 2026-12-28
tags: [tech]
type: tech-tool-study
status: draft
---

# 실습 프로젝트 · Alpha 도입 판단 기록

## 프로젝트 1. 릴리스 증거표 만들기

[[tech/devtools/codex-rust-alpha-release/04-learning/01-getting-started|시작하기]]의 조회 결과를 아래 표의 마지막 열에 기록한다. 최초 관찰과 재조회가 다르면 차이를 지우지 않고 원인을 조사한다.

| 항목 | 최초 관찰 | 재조회 시 채울 값 |
|---|---|---|
| Release | `rust-v0.181.0-alpha.32` | Release ID, 조회 시각과 시간대 |
| 소스 | `f0f36e6` · Verified | 전체 SHA, verification 결과 |
| 파일 | 화면에 196개 표시 | API 행 수, 대상 파일 ID, digest |
| 변경 범위 | 상세 내역 미확인 | 비교 기준 SHA, 관련 PR 또는 미확인 사유 |

**완료 기준**은 다른 사람이 같은 URL과 태그로 다시 조회하고, 각 값의 출처와 확인 시점을 설명할 수 있는 것이다.

## 프로젝트 2. 회귀 테스트 설계하기

가정은 팀이 사용하는 CLI 명령의 출력 형식이 Alpha에서 달라졌다는 보고가 들어온 상황이다. 실제 결함이 확인된 것은 아니다.

1. 기존에 검증한 Stable과 Alpha의 파일 출처를 각각 확인한다. 검증하지 못하면 실행 단계로 넘어가지 않는다.
2. 격리 환경에서 OS, CPU, locale, 설정, 입력 fixture를 동일하게 맞춘다. 실제 저장소나 자격 증명은 사용하지 않는다.
3. 각 버전의 `--help`를 실행해 종료 코드, stdout, stderr를 분리해 기록한다. 팀 스크립트가 의존하는 옵션이 여전히 명시되는지 비교한다.
4. 도움말만 달라졌다면 동작 변경은 미확인으로 남긴다. 해당 옵션의 최소 재현 사례를 별도로 설계한다.
5. 실험 후 격리 환경을 폐기하고 기존 Stable 경로와 버전이 유지되는지 확인한다.

**판정 예시** 수집 자료만으로는 Alpha의 대상 파일과 빌드 출처를 확인할 수 없어 운영 교체는 보류한다. 재검토에 필요한 자료는 파일별 검증 결과와 기존 작업의 회귀 테스트 기록이다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- [Release](https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.32)
- [GitHub REST API · Releases](https://docs.github.com/en/rest/releases/releases)
- [GitHub CLI · 검증 명령](https://cli.github.com/manual/gh_attestation_verify)
