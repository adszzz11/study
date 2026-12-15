---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# 데이터베이스 migration 도구 비교

| 도구·접근 | 변경 정의 방식 | 적합한 상황 | 운영 검토 지점 |
|---|---|---|---|
| **Liquibase** | SQL 또는 구조화된 changelog의 changeset | 변경별 실행 조건과 이력을 관리하거나 여러 DB 엔진을 운영하는 팀 | 변경 파일 경로, checksum, 엔진별 생성 SQL과 rollback |
| **Flyway** | 버전이 부여된 migration 파일을 순서대로 적용. SQL 중심으로 운영 가능 | SQL 리뷰가 정착돼 있고 파일 단위 배포 규칙이 필요한 팀 | 파일 버전 충돌, 기존 DB의 baseline, 버전·에디션별 복구 기능 |
| **Alembic** | SQLAlchemy와 연계한 Python revision 스크립트 | SQLAlchemy 모델을 중심으로 스키마를 관리하는 Python 애플리케이션 | autogenerate 결과 검토, 컬럼 이름 변경 및 데이터 migration의 명시적 작성 |
| **수동 SQL + 배포 스크립트** | SQL과 실행 순서, 이력 추적 방식을 팀이 정의 | 변경이 드물거나 DBA가 승인한 SQL을 정해진 절차로 반영하는 환경 | 중복 실행 방지, 이력, 동시 실행 제어, 실패 시 재개 기준 |

- 변경 작성자와 리뷰어가 평소 어떤 형식으로 협업하는지 확인한다. DBA가 실제 실행 SQL을 승인해야 하면 Liquibase의 `update-sql` 결과까지 검토에 포함한다.
- 여러 DB 엔진을 운영한다면 같은 변경으로 각 DB에서 생성되는 SQL과 잠금·트랜잭션 동작을 비교한다.
- 채택 전 설치할 버전의 라이선스, 상용 기능 범위, 지원 DB 및 JDBC driver 조합을 확인한다.

## Sources

- Liquibase 공식 문서 — <https://docs.liquibase.com/>
- Redgate Flyway 공식 문서 — <https://documentation.red-gate.com/flyway>
- Alembic autogenerate 문서 — <https://alembic.sqlalchemy.org/en/latest/autogenerate.html>
