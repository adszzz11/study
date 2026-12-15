---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquibase 데이터베이스 변경 관리

> **한 줄 정의**: Liquibase는 데이터베이스 스키마와 데이터 변경을 버전 관리 가능한 changelog로 정의하고, 환경별 적용 이력을 기록하는 migration 도구다.

## Overview

- SQL·XML·YAML·JSON changelog를 애플리케이션 코드와 함께 Git에서 관리한다. CLI 또는 CI/CD에서 changeset을 순서대로 적용한다.
- `DATABASECHANGELOG`에서 실행 이력과 checksum을 확인하고, `DATABASECHANGELOGLOCK`으로 같은 이력·잠금 테이블을 사용하는 Liquibase 실행을 직렬화한다.
- 배포 전 대상 DB에서 생성 SQL, DDL 잠금과 트랜잭션 동작을 검증한다. 실패 후에는 실제 스키마와 적용 이력을 대조해 복구 범위를 판단한다.

## Learning Path

- [ ] [[tech/devtools/liquibase-database-migrations/01-overview|Overview]] — changelog, changeset, 이력 테이블을 이해한다.
- [ ] [[tech/devtools/liquibase-database-migrations/02-ecosystem|Ecosystem]] — 팀의 SQL 리뷰 방식과 대상 DB를 기준으로 도구를 비교한다.
- [ ] [[tech/devtools/liquibase-database-migrations/03-references|References]] — 공식 문서에서 설치 조건과 명령 옵션을 확인한다.
- [ ] [[tech/devtools/liquibase-database-migrations/04-learning/01-getting-started|시작하기]] — PostgreSQL에서 변경을 적용하고 재실행 결과를 확인한다.
- [ ] [[tech/devtools/liquibase-database-migrations/04-learning/02-deep-dive|심화 실습]] — checksum, 경로, preconditions, 실패와 rollback을 실험한다.
- [ ] [[tech/devtools/liquibase-database-migrations/05-projects|Projects]] — 기존 서비스 도입, 컬럼 교체, CI/CD 검증을 설계한다.
- [ ] [[tech/devtools/liquibase-database-migrations/cheatsheet|Cheatsheet]] — 배포 단계별 명령과 확인 항목을 찾아본다.

## When To Use

- 개발·검증·운영 DB에 같은 변경 집합을 적용하고 각 환경의 적용 이력을 남겨야 할 때.
- 애플리케이션 배포와 맞물리는 DDL이나 데이터 변경을 코드 리뷰와 CI에서 다루고 싶을 때.
- 여러 DB 엔진에 공통 변경을 정의하고 엔진별 생성 SQL을 검증할 수 있을 때.

## When Not To Use

- 변경이 드물고 DBA 승인 SQL의 실행 순서, 이력, 재시도 절차가 이미 배포 스크립트에 갖춰진 경우에는 도입 비용이 더 클 수 있다.
- 기존 SQL 파일 순서만 관리하면 되는 팀은 Flyway의 버전 기반 migration도 검토할 수 있다.
- 대량 데이터 backfill에 처리량 제어와 중단 후 재개가 필요하면 별도 배치 작업으로 실행하고, 스키마 migration과 배포 순서를 조율한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/data/dolt/README|Dolt]] — SQL 데이터베이스 자체의 버전 관리를 다룬다.

## Sources

- Liquibase 공식 문서 — <https://docs.liquibase.com/>
- Liquibase 소스와 릴리스 — <https://github.com/liquibase/liquibase>
