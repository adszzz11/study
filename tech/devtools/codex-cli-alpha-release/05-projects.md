---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## 릴리스 인벤토리

- [[tech/devtools/codex-cli-alpha-release/04-learning/01-getting-started|시작하기]]의 필드로 `openai/codex`, `rust-v0.180.0-alpha.20`, `b6fca59`, `21 Dec 22:39`, 표시된 자산 수 `2`를 한 레코드에 담는다.
- 연도·시간대, 자산 목록, 변경 내역에는 미확인 상태를 남긴다.
- 완료 기준은 기록에서 릴리스 원문을 찾을 수 있고, 표시값과 미확인 필드가 구분되는 것이다.

## Alpha 도입 검증 설계

| 검증 단계 | 비교할 결과 |
| --- | --- |
| 설치 | 대상 OS·CPU용 파일 확인, 설치 후 보고되는 버전 |
| 시작 | 동일한 환경에서 초기 실행 여부와 오류 |
| 대표 작업 | 같은 입력의 결과와 종료 상태 |
| 기존 설정 | 복제한 설정의 적용 여부와 동작 차이 |

현재 사용 버전을 기준으로 테스트 환경과 대표 입력을 고정한다. 산출물은 두 버전의 결과표와 회귀 또는 미확인 항목 목록이다. 대상 배포 파일을 확인할 때까지 테스트 상태는 계획으로 기록한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.180.0-alpha.20
