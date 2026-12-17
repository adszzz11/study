---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 공식 레퍼런스

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

| 주제 | 읽을 자료 | 적용할 항목 |
|---|---|---|
| Colima 시작 | [Colima README](https://github.com/abiosoft/colima) | 현재 macOS 지원 범위, 설치 방식, 런타임과 프로필 |
| Colima 버전별 변경 | [Colima Releases](https://github.com/abiosoft/colima/releases) | 설치 버전의 기본 자원, VM 및 파일 공유 옵션 |
| VM과 파일 공유 | [Lima 문서](https://lima-vm.io/) | 가상화 백엔드, mount 방식 |
| CLI 연결 | [Docker contexts](https://docs.docker.com/engine/manage-resources/contexts/) | endpoint 선택과 환경 변수 |
| Compose | [네트워크](https://docs.docker.com/compose/how-tos/networking/), [시작 순서](https://docs.docker.com/compose/how-tos/startup-order/) | 서비스 DNS, 공개 포트, healthcheck |
| 저장소 | [Bind mounts](https://docs.docker.com/engine/storage/bind-mounts/), [Volumes](https://docs.docker.com/engine/storage/volumes/) | 호스트 경로, 데이터 수명, 이전 |
| 이미지 플랫폼 | [Multi-platform builds](https://docs.docker.com/build/building/multi-platform/) | 플랫폼별 이미지와 에뮬레이션 |
| PostgreSQL | [공식 이미지](https://hub.docker.com/_/postgres), [pg_dump](https://www.postgresql.org/docs/current/app-pgdump.html), [pg_restore](https://www.postgresql.org/docs/current/app-pgrestore.html) | 이미지 버전별 데이터 경로, 백업과 복원 |

팀 실습에는 `sw_vers`, `uname -m`, `colima version`, `docker version`, `docker compose version` 결과를 함께 기록한다. Colima 옵션은 설치 버전의 `colima start --help`에서 확인한다.

## Sources

- Colima 공식 문서와 소스 <https://github.com/abiosoft/colima>
- Docker 문서 <https://docs.docker.com/>
- PostgreSQL 문서 <https://www.postgresql.org/docs/>
