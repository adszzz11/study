---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquibase 적용 프로젝트

## 기존 서비스에 도입

1. 운영 스키마를 기준으로 baseline 전용 changelog를 작성한다. 빈 DB에 `update`를 실행해 기준 스키마를 만든다.
2. 기존 DB와 기준 DB에서 테이블, 컬럼, 제약 조건, 인덱스 등을 비교한다. 누락된 오브젝트나 DB별 차이를 해결한 뒤 기존 DB에 baseline 이력을 반영한다.
3. baseline 전용 changelog를 지정해 `changelog-sync-sql`의 이력 등록 대상을 확인하고, 범위가 맞으면 `changelog-sync`를 실행한다. 후속 migration은 이 단계가 끝난 뒤 배포용 changelog에 포함한다. baseline으로 등록한 changeset의 경로와 식별자가 배포용 changelog에서도 동일하게 해석되는지 확인한다.
4. 두 DB에 같은 첫 후속 변경을 적용한다. 최종 스키마가 일치하고 후속 변경이 각 DB에서 한 번씩 기록되면 완료다.

## 기존 컬럼을 단계적으로 교체

| 순서 | 작업 | 완료 조건 |
|---|---|---|
| 1 | 새 컬럼을 nullable로 추가한다. | 이전 애플리케이션 버전이 같은 스키마에서 동작한다. |
| 2 | 두 컬럼에 함께 쓰는 애플리케이션을 배포한다. | 구 버전의 인스턴스와 작업이 종료됐고 신규 쓰기가 양쪽 컬럼에 기록된다. |
| 3 | 기존 데이터를 기본키 범위별로 backfill한다. | 마지막 처리 범위를 저장해 재개할 수 있고, 동시 쓰기와 경합해 최신 값을 덮어쓰지 않는지 검증했다. 누락·불일치 건수를 조회한다. |
| 4 | 읽기를 새 컬럼으로 전환하고 두 컬럼 쓰기를 유지한다. | 핵심 쿼리와 결과가 정상이고 이전 릴리스로 되돌렸을 때도 구 컬럼의 데이터가 유효하다. |
| 5 | 구 컬럼을 참조하는 경로를 제거한 뒤 별도 배포로 삭제한다. | 애플리케이션·배치·리포트 의존성을 확인했고 삭제 후 데이터 복구 절차를 검증했다. |

## CI/CD에 migration 검증 추가

- **CI** — 신규 설치용 빈 DB와 이전 릴리스에서 업그레이드하는 DB를 각각 만든다. `validate`와 `update-sql`을 실행하고, 실제 `update` 후 결과 스키마와 핵심 쿼리를 검증한다. 두 번째 `update`에서 일반 changeset이 중복 적용되지 않는지도 확인한다.
- **배포** — 리뷰한 changelog와 동일한 버전을 지정된 실행 주체에서 적용한다. 각 환경의 DB 엔진·버전, contexts, labels를 기록해 SQL 검토 조건과 맞춘다.
- **배포 직후** — 기대한 changeset이 이력에 포함됐는지 확인하고, 앱의 핵심 읽기·쓰기 쿼리를 실행한다. 실패하면 배포 로그와 이력, 실제 DB 오브젝트를 함께 대조한다.

## Sources

- Liquibase 공식 문서 — changelog-sync, update-sql, changelog tracking. <https://docs.liquibase.com/>
- PostgreSQL ALTER TABLE — <https://www.postgresql.org/docs/current/sql-altertable.html>
