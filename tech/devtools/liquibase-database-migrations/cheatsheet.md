---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquibase Cheatsheet

시작하기 실습과 같이 접속 정보 및 changelog를 CLI 환경 변수 또는 설정 파일에 지정한 뒤 실행한다. [[tech/devtools/liquibase-database-migrations/04-learning/01-getting-started|로컬 설정 예제]]

| 명령 | 용도 |
|---|---|
| `liquibase validate` | changelog 구성, 식별자, 기록된 checksum을 검사한다. DDL 실행 가능성은 대상 DB에서 테스트한다. |
| `liquibase status --verbose` | 대상 DB에 아직 적용되지 않은 changeset을 나열한다. |
| `liquibase update-sql` | 현재 이력과 실행 설정을 기준으로 적용 예정 SQL을 출력한다. |
| `liquibase update` | 실행 대상 changeset을 순서대로 적용한다. |
| `liquibase history` | 대상 DB에 적용된 변경 이력을 조회한다. |
| `liquibase rollback-count-sql --count=1` | 최근 changeset 1개의 rollback SQL을 미리 본다. |
| `liquibase rollback-count --count=1` | rollback 정의가 있는 최근 changeset 1개를 되돌린다. |
| `liquibase changelog-sync-sql` | 현재 범위의 미적용 changeset을 이력으로 등록하는 SQL을 조회한다. |
| `liquibase changelog-sync` | 현재 범위의 미적용 changeset을 실행한 것으로 이력에 기록한다. 기존 DB의 baseline 확인 후 사용한다. |

## 이력 조회

```sql
SELECT id, author, filename, md5sum, exectype, dateexecuted
FROM databasechangelog
ORDER BY dateexecuted, orderexecuted;
```

이력 테이블을 별도 스키마에 설정했다면 해당 스키마를 지정한다.

- **배포 전** — DB 연결 대상과 changelog 경로, 필터, 생성 SQL, 대상 DB의 DDL 잠금 영향을 확인한다.
- **checksum 오류** — 이력의 식별자와 Git에서 배포된 파일을 찾아 비교한다. 기존 파일을 복원하고 수정은 새 changeset으로 작성한다.
- **중간 실패** — 남은 오브젝트와 이력 행을 함께 조회한다. 재시도 조건과 데이터 복구에 필요한 백업을 확인한다.
- **잠금 대기** — 다른 migration이 진행 중인지 확인한다. 실행이 끝났는데 고아 잠금이 남은 경우에만 담당자가 `release-locks`를 검토한다.

## Sources

- Liquibase 공식 문서 — CLI commands와 Changelog Tracking Tables. <https://docs.liquibase.com/>
