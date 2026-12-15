---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — PostgreSQL에서 첫 migration 적용

Liquibase CLI, PostgreSQL JDBC driver, Docker를 준비한다. CLI 버전은 `liquibase --version`으로 확인한다. 설치본에 PostgreSQL driver가 포함되어 있지 않으면 CLI classpath에 추가한다. 파일과 명령은 같은 실습 디렉터리에서 사용한다.

## 실습 DB 시작

```bash
docker run --name liquibase-lab -d \
  -p 127.0.0.1:55432:5432 \
  -e POSTGRES_DB=liquibase_lab \
  -e POSTGRES_PASSWORD=lab_only \
  postgres:17
docker exec liquibase-lab pg_isready -U postgres -d liquibase_lab
```

`pg_isready`가 연결을 받을 수 있다고 표시하면 다음 단계로 진행한다. 아래 접속 정보는 로컬 실습용이다.

```bash
export LIQUIBASE_COMMAND_URL='jdbc:postgresql://127.0.0.1:55432/liquibase_lab'
export LIQUIBASE_COMMAND_USERNAME=postgres
export LIQUIBASE_COMMAND_PASSWORD=lab_only
export LIQUIBASE_COMMAND_CHANGELOG_FILE=changelog.sql
```

## 두 changeset 정의

다음 내용을 `changelog.sql`에 저장한다. 각 changeset에 명시적인 rollback SQL을 넣는다.

```sql
--liquibase formatted sql

--changeset study:001
CREATE TABLE customer (
    id BIGINT PRIMARY KEY,
    name TEXT NOT NULL
);
--rollback DROP TABLE customer;

--changeset study:002
ALTER TABLE customer ADD COLUMN email TEXT;
--rollback ALTER TABLE customer DROP COLUMN email;
```

## SQL 미리보기, 적용, 재실행

```bash
liquibase validate
liquibase status --verbose
liquibase update-sql
liquibase update
liquibase update
docker exec liquibase-lab psql -U postgres -d liquibase_lab \
  -c 'SELECT id, author, filename, md5sum, exectype FROM databasechangelog ORDER BY orderexecuted;' \
  -c '\d public.customer'
```

- 적용 전 `update-sql`에서 `CREATE TABLE` 뒤에 `ALTER TABLE`이 나오는지 확인한다. Liquibase 이력 관리용 SQL도 출력될 수 있다.
- 첫 `update` 후 `customer.email`이 존재하고 이력에 `001`, `002` 두 행이 생겼는지 확인한다. 두 번째 `update`에서도 행 수와 실행 식별 정보가 동일해야 한다.
- 같은 초기 상태가 필요한 실험에는 별도의 빈 DB를 사용한다. 심화 실습에서 이 changelog를 복사해 사용한다. [[tech/devtools/liquibase-database-migrations/04-learning/02-deep-dive|심화 실습]]

## Sources

- Liquibase 공식 문서 — Formatted SQL changelogs, CLI 구성과 명령. <https://docs.liquibase.com/>
- PostgreSQL 공식 컨테이너 이미지 — <https://hub.docker.com/_/postgres>
