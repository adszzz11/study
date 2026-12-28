---
date: 2026-12-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects · Alpha 도입 판단 실습

## 프로젝트 1 · 릴리스 증거표 만들기

목표는 동료가 같은 버전과 파일을 다시 찾을 수 있게 하는 것이다. [[tech/devtools/codex-rust-alpha-release/04-learning/01-getting-started|Tag 조회]]와 [[tech/devtools/codex-rust-alpha-release/04-learning/02-deep-dive|Assets 조회]] 결과를 아래 형식으로 정리한다.

| 기록 항목 | 최초 수집본 | 재조회 시 채울 값 |
|---|---|---|
| 소스 | `ca3330c` | 전체 SHA와 Tag 대조 결과 |
| 게시물 | Pre-release | Release ID, 조회 시각과 시간대 |
| 파일 | 화면에 196개 표시 | API 합계, 선택한 파일명과 크기 |
| 검증 | 커밋 Verified | digest 출처, 계산 결과, provenance 상태 |

**완료 기준** — 다른 사람이 기록만으로 같은 파일을 식별할 수 있거나, 어떤 증거가 부족해 식별을 보류했는지 설명할 수 있다.

## 프로젝트 2 · 기존 버전과 격리 비교

검증된 실행 파일을 확보한 뒤 진행하는 실험 설계다. 수집 자료에는 실행 결과가 없다.

1. 현재 승인된 버전과 설정을 백업하고 각 버전에 별도 작업 디렉터리와 설정 사본을 준다. 비밀값과 운영 권한은 제외한다.
2. 같은 OS·CPU, 고정된 예제 저장소와 동일한 입력을 사용한다. 모델을 사용하는 경우 모델명과 실행 시각도 기록한다.
3. 아래 시나리오를 양쪽에서 반복하고 종료 코드, 오류, 파일 차이와 권한 요청을 수집한다.

| 시나리오 | 관찰값 | 확대 중단 조건 |
|---|---|---|
| 도움말 조회 | 기존 자동화가 쓰는 옵션 | 필수 옵션 누락 |
| 기존 설정 읽기 | 경고, 파싱 오류, 파일 변경 | 설정 손상 또는 시작 실패 |
| 읽기 전용 코드 설명 | 쓰기 시도와 권한 요청 | 허용 범위 밖의 접근 시도 |

## 판정과 Rollback

- **보류** — 출처 미확인, 필수 테스트 실패 또는 권한 범위 확대가 있으면 공용 버전을 유지한다.
- **제한 평가** — 모든 기준을 통과하면 소수의 테스트 환경에서만 시작한다. 응답 문구 차이는 반복 실행으로 확인한다.
- **복구** — Alpha 실행을 중지하고 기존 버전 경로와 설정 사본을 복원한다. 같은 입력으로 기준 동작을 다시 확인하고 실패 로그를 남긴다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.34
- https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification
