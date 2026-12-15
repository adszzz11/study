---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 — changeset 식별, 실행 조건, 복구

[[tech/devtools/liquibase-database-migrations/04-learning/01-getting-started|시작하기]]의 `changelog.sql`을 바탕으로 진행한다. 실험마다 별도의 로컬 DB와 파일 복사본을 사용한다. 각 DB에 원본 changelog를 적용한 뒤 아래 변경을 하나씩 시험한다.

## 식별자와 checksum

| 실험 | 실행 | 관찰 지점 |
|---|---|---|
| SQL 수정 | 적용 완료된 `002`에서 `email TEXT`를 `email VARCHAR(255)`로 바꾼 뒤 `liquibase validate`를 실행한다. | 식별자는 같고 checksum 검증에서 불일치가 발생한다. 원본을 되돌린 뒤 새 changeset으로 타입 변경을 작성한다. |
| 파일 이동 | 원본 내용을 유지한 채 파일을 `moved/changelog.sql`로 옮기고 `LIQUIBASE_COMMAND_CHANGELOG_FILE`을 새 상대 경로로 설정한다. `status --verbose`와 `update-sql`을 실행한다. | 저장된 `filename`과 새 경로가 달라 기존 변경이 다시 대기열에 나타날 수 있다. 경로 이동이 필요하면 설치 버전의 `logicalFilePath` 지원을 확인하고 기존 식별을 보존하는지 검증한다. |

## Preconditions와 SQL 검토

원본 `changelog.sql`에 다음 changeset을 추가한다. 스키마와 테이블을 고정해 같은 이름의 다른 테이블이 검사를 통과하는 경우를 피한다.

```sql
--changeset study:003
--preconditions onFail:HALT onError:HALT
--precondition-sql-check expectedResult:1 SELECT COUNT(*) FROM information_schema.columns WHERE table_schema = 'public' AND table_name = 'customer' AND column_name = 'email'
ALTER TABLE public.customer ADD COLUMN email_verified BOOLEAN DEFAULT FALSE NOT NULL;
--rollback ALTER TABLE public.customer DROP COLUMN email_verified;
```

- `update-sql`에서 예상 DDL을 읽은 뒤 정상 DB에 `update`를 실행하고 새 컬럼과 이력 행을 확인한다.
- 별도 DB에서 `002`까지 적용하고 `ALTER TABLE public.customer DROP COLUMN email;`로 drift를 만든다. `003`을 실행하면 precondition이 실패해 배포가 중단되고, `003`의 적용 행과 새 컬럼은 생기지 않아야 한다. `update-sql`의 조건 평가 방식은 changelog 설정에 따라 달라질 수 있으므로 이 중단 동작은 실제 `update`에서 확인한다.
- Contexts와 Labels를 사용하는 배포라면 환경별 필터를 기록하고, 각 필터로 `status`와 `update-sql`을 실행해 대상 집합을 비교한다.

## 중간 실패와 rollback

`002`까지 적용된 또 다른 실습 DB에서 다음 changeset을 추가한다. 두 번째 문장은 이미 존재하는 `email` 컬럼을 추가하므로 실패한다.

```sql
--changeset study:failure-demo
ALTER TABLE public.customer ADD COLUMN migration_probe TEXT;
ALTER TABLE public.customer ADD COLUMN email TEXT;
```

1. `update` 실패 후 `migration_probe` 컬럼과 `failure-demo`의 이력 행이 남아 있는지 확인한다. PostgreSQL에서 예제 DDL이 기본 설정대로 한 트랜잭션에서 실행되면 둘 다 남지 않아야 한다.
2. 같은 DB에서 실패를 일으키는 두 번째 문장을 제거하고 `update-sql`과 `update`를 실행한다. 자동 커밋 DDL을 사용하는 DB에서는 첫 문장이 남을 수 있다. 그 경우 대상 스키마를 확인하고 원래 상태로 복원하거나 승인된 복구 절차로 실제 상태와 이력을 맞춘 뒤 재시도한다.
3. `002`까지 적용된 별도의 DB에 `INSERT INTO public.customer (id, name, email) VALUES (1, 'Lab', 'lab@example.test');`를 실행한다. `liquibase rollback-count-sql --count=1`에서 `DROP COLUMN email`을 확인하고 `liquibase rollback-count --count=1`을 실행한다.
4. `email` 컬럼과 `002`의 이력 행이 제거되었는지 확인한다. `update`로 컬럼을 다시 추가한 뒤 기존 행의 `email`이 `NULL`인지 조회한다. 기존 값을 복구하려면 검증된 백업이나 별도 복제 데이터가 필요하다.

## Sources

- Liquibase 공식 문서 — Changeset checksum, logicalFilePath, preconditions, rollback-count. <https://docs.liquibase.com/>
- PostgreSQL 트랜잭션 — <https://www.postgresql.org/docs/current/tutorial-transactions.html>
