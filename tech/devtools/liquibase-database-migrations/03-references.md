---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquibase 참고 자료

## Sources

- **Liquibase 공식 문서** — 설치와 JDBC 연결을 먼저 확인한다. 적용 이력을 이해하려면 Changeset과 `DATABASECHANGELOG` 항목을 읽고, 실습 전 `validate`, `status`, `update-sql`, `update`, `rollback-count`, `changelog-sync`의 옵션을 확인한다. <https://docs.liquibase.com/>
- **Liquibase 공식 릴리스** — 선택한 버전의 릴리스 메모에서 Java 요구사항, 호환성 변경 및 수정 사항을 확인한다. <https://github.com/liquibase/liquibase/releases>
- **PostgreSQL ALTER TABLE** — 컬럼 추가·삭제와 제약 조건 변경을 검토할 때 각 하위 명령의 잠금 수준을 확인한다. 운영 DB와 같은 major version의 문서를 선택한다. <https://www.postgresql.org/docs/current/sql-altertable.html>
- **Redgate Flyway 공식 문서** — 버전 migration, baseline, 복구 기능을 비교한다. <https://documentation.red-gate.com/flyway>
- **Alembic autogenerate 문서** — 자동으로 탐지하는 스키마 변경과 revision 스크립트에서 직접 작성할 변경을 확인한다. <https://alembic.sqlalchemy.org/en/latest/autogenerate.html>
