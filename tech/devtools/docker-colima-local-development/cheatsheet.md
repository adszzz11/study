---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Docker와 Colima Cheatsheet

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

| 하고 싶은 일 | 명령 | 확인할 결과 |
|---|---|---|
| 기본 프로필 시작 | `colima start --runtime docker` | Docker Engine을 쓰는 VM |
| VM 상태 확인 | `colima status` | VM 실행 상태와 런타임 |
| CLI 연결 확인 | `docker context ls`, `docker context show`, `docker version` | 활성 context, endpoint, Client·Server |
| Shell 환경 변수 확인 | `printenv DOCKER_CONTEXT DOCKER_HOST` | endpoint 선택에 영향을 주는 설정 |
| 한 명령만 기본 Colima context로 실행 | `docker --context colima ps` | `docker context ls`에 `colima`가 있을 때 그 daemon의 컨테이너 |
| Compose 검증과 시작 | `docker compose config --quiet`, `docker compose up -d --build` | 구성 검증과 서비스 기동 |
| 포트 및 로그 확인 | `docker compose port app 8080`, `docker compose logs app db` | 시작하기 실습의 공개 주소와 오류 |
| DB volume 확인 | `docker volume ls`, `docker volume inspect colima-study_db-data` | 시작하기 실습의 현재 daemon 저장소 |
| 서비스 정리 | `docker compose down` | 컨테이너와 네트워크 정리, 실습 named volume 유지 |
| 이미지 플랫폼 조회 | `docker buildx imagetools inspect postgres:16` | 레지스트리의 플랫폼 목록 |
| VM 정지 | `colima stop` | Colima 기본 프로필의 VM 정지 |

- **DB가 비어 있을 때** · context → Compose 프로젝트 이름 → 연결된 volume → 백업 순서로 확인한다.
- **macOS에서 앱이 안 열릴 때** · 공개 포트 → 컨테이너 프로세스의 listen 주소 → 서비스 로그 순서로 확인한다.
- **DB 연결이 실패할 때** · 같은 Compose 네트워크의 서비스 이름(`db`), 내부 포트(`5432`), DB healthcheck를 확인한다.
- **연결 대상이 헷갈릴 때** · `DOCKER_CONTEXT`, `DOCKER_HOST`, 명령의 `--context` 지정과 활성 context를 함께 확인한다.

## Sources

- Colima 명령과 설정 <https://github.com/abiosoft/colima>
- Docker CLI 옵션과 환경 변수 <https://docs.docker.com/reference/cli/docker/>
- Compose down과 volume 옵션 <https://docs.docker.com/reference/cli/docker/compose/down/>
