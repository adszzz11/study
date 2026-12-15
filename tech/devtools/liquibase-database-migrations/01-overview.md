---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Liquibase의 역할과 실행 모델

## What / Why

DB는 애플리케이션을 다시 배포해도 스키마와 데이터를 유지한다. 새 버전에 컬럼 하나를 추가해도 환경별 적용 여부, DDL과 애플리케이션의 배포 순서, 데이터 변경의 재실행 가능성을 챙겨야 한다. 수동 SQL 배포에서는 이 정보가 작업자의 기록에 의존하기 쉽다.

Liquibase는 변경 정의를 애플리케이션 코드와 함께 리뷰하고, 대상 DB의 적용 이력을 읽어 실행 항목을 결정한다. 운영자가 적용 완료된 컬럼을 직접 삭제해도 이력 테이블에는 컬럼 추가 기록이 남는다. 실제 스키마는 DB 카탈로그 조회, 스키마 비교, 배포 전 검증으로 확인한다.

## 구성 요소

| 구성 요소 | 역할과 운영상 의미 |
|---|---|
| Changelog | changeset과 실행 순서를 정의한다. SQL, XML, YAML, JSON을 지원한다. 구조화된 변경 타입은 대상 DB용 SQL을 생성하며, DB 고유 기능은 SQL로 표현할 수 있다. |
| Changeset | 하나 이상의 변경을 묶는다. 기본 식별은 `id`, `author`, changelog 경로 조합이다. 배포 후 파일을 옮기면 경로 변경으로 새 changeset으로 인식될 수 있다. |
| `DATABASECHANGELOG` | changeset 식별 정보, checksum, 실행 상태 등을 기록한다. 이미 배포한 일반 changeset의 checksum에 영향을 주는 내용을 변경하면 검증 오류가 날 수 있다. 보완 사항은 후속 changeset으로 추가한다. |
| `DATABASECHANGELOGLOCK` | 같은 이력·잠금 테이블에 연결하는 Liquibase 실행을 직렬화한다. DDL과 애플리케이션 쿼리가 사용하는 DB 잠금은 대상 DB에서 별도로 검증한다. |
| Preconditions | 테이블이나 컬럼 존재 여부 같은 실행 조건을 확인한다. 조건 실패 시 중단하려면 `onFail: HALT`를 명시한다. |
| Contexts / Labels | 실행할 changeset을 선택한다. 환경별 필터가 달라지면 실행 이력과 최종 스키마도 달라질 수 있다. |
| Rollback | 일부 구조화된 변경 타입은 역연산을 생성한다. 직접 작성한 SQL에는 필요한 rollback SQL을 정의한다. 삭제된 컬럼의 기존 값을 복원하려면 백업 등 별도 데이터 원본이 필요하다. |

## Update와 실패 처리

1. changelog를 파싱하고 기존 이력과 대조해 식별자 및 checksum을 검사한다.
2. 필터를 적용하고 실행 대상 changeset의 preconditions를 평가한다. Liquibase는 업데이트 중 공유 잠금 테이블을 사용한다.
3. 실행 대상 변경을 정의된 순서대로 적용하고 결과를 이력에 기록한다.

실패 시점의 스키마는 DB의 DDL 트랜잭션 지원과 changeset 구성에 따라 달라진다. DDL이 자동 커밋되는 DB에서는 중간 문장이 실패해도 먼저 실행한 DDL이 남을 수 있다. 재시도 전에 실제 오브젝트와 이력 행을 함께 확인한다.

## Sources

- Liquibase 공식 문서 — Changesets, Preconditions, Changelog Tracking Tables, Rollback. <https://docs.liquibase.com/>
