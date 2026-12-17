---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습

[[tech/devtools/docker-colima-local-development/README|학습 경로]] · [[tech/devtools/docker-colima-local-development/04-learning/01-getting-started|시작하기]]

## PostgreSQL 백업과 복원

시작하기 실습의 레코드를 macOS 파일에 백업하고 같은 daemon의 별도 DB에 복원한다. `docker compose exec -T`를 사용해 터미널 할당 없이 dump를 파일로 전달한다. 처음 실행할 때 `study-restore-check.dump` 파일과 `study_restore_check` DB가 없는 상태에서 시작한다.

```sh
docker context show
docker compose exec -T db pg_dump -U study -Fc study > study-restore-check.dump &&
  docker compose exec -T db createdb -U study study_restore_check &&
  docker compose exec -T db pg_restore --exit-on-error --single-transaction     -U study -d study_restore_check < study-restore-check.dump &&
  docker compose exec -T db psql -v ON_ERROR_STOP=1     -U study -d study_restore_check -c 'TABLE notes;'
```

복원 대상에서 `volume persists`를 확인한다. 다른 daemon으로 옮길 때는 기존 context에서 dump를 생성하고, 대상 context의 DB 이미지 버전·확장·역할을 점검한 뒤 빈 DB에 복원한다. `pg_dump`는 DB 하나를 백업한다. 팀 환경에서 역할과 권한을 재현하는 방법도 확인한다.

## 이미지 플랫폼 확인

```sh
uname -m
docker buildx imagetools inspect postgres:16
docker image inspect postgres:16 --format '{{.Os}}/{{.Architecture}}'
```

`imagetools inspect`로 레지스트리에서 제공하는 플랫폼을 확인하고, `image inspect`로 로컬에 내려받은 이미지의 플랫폼을 확인한다. Apple Silicon에서 amd64 전용 이미지가 필요하다면 비교 실험에서 `--platform linux/amd64`로 대상을 지정한다. 현재 Colima 프로필의 에뮬레이션 지원, 실행 결과, 성능을 각각 기록한다. CI나 배포에서 사용하는 플랫폼에서도 네이티브 의존성을 포함한 통합 테스트를 실행한다.

## 파일 공유와 빌드 성능 측정

| 측정 항목 | 확인 방법 |
|---|---|
| Bind mount와 hot reload | 실제 프로젝트의 소스를 bind mount하고 파일을 수정한다. 컨테이너에서 바뀐 내용이 보이는지, 개발 서버가 변경을 감지하는지 각각 확인한다. 저장과 응답 반영 사이 시간을 기록한다. |
| 초기 빌드 | VM CPU·메모리·디스크 설정, 이미지 플랫폼, 의존성 다운로드 조건을 기록하고 `time docker compose build --no-cache app`을 측정한다. |
| 반복 빌드 | 같은 입력으로 `time docker compose build app`을 반복해 캐시 적중 로그와 시간을 기록한다. 테스트 명령의 경과 시간은 따로 적는다. |
| 병목 격리 | 리소스, 파일 공유 방식, 이미지 플랫폼을 한 번에 하나씩 바꾸고 같은 작업을 여러 번 실행한다. 변경 전후의 중앙값과 실패 횟수를 비교한다. |

Colima 버전별 VM 기본 리소스와 파일 공유 옵션은 `colima start --help`와 릴리스 문서에서 확인한다. 컨테이너에서 macOS의 개발 서버에 연결해야 한다면 현재 백엔드에서 지원되는 호스트 이름과 포트를 실제 요청으로 확인한다.

## Sources

- PostgreSQL 논리 백업 <https://www.postgresql.org/docs/current/app-pgdump.html>
- PostgreSQL 논리 복원 <https://www.postgresql.org/docs/current/app-pgrestore.html>
- 다중 플랫폼 빌드와 에뮬레이션 <https://docs.docker.com/build/building/multi-platform/>
- Docker 빌드 캐시 <https://docs.docker.com/build/cache/>
- Colima 릴리스 <https://github.com/abiosoft/colima/releases>
