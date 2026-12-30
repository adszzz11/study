---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# References — 주장과 근거를 연결하기

## 읽는 순서

| 원문 | 확인할 위치 | 답할 수 있는 질문 |
|---|---|---|
| [CubeOS 소개](https://get.cubeos.app/) | Offline-First, App Store | 프로젝트가 내세우는 사용 시나리오는 무엇인가? |
| [설치 가이드](https://get.cubeos.app/install/) | Any Linux, Port requirements, Air-Gapped | Host에서 바뀌는 서비스와 필요한 포트는 무엇인가? |
| [공식 조직](https://github.com/cubeos-app) | Releases 저장소와 대상 태그 | 내려받을 파일이 장비와 버전에 맞는가? |
| [Qubes OS 소개](https://www.qubes-os.org/intro/) | Xen, isolated compartments | 비슷한 이름의 Desktop OS를 어떻게 구별하는가? |
| [Swarm services](https://docs.docker.com/engine/swarm/services/) | Service 생성과 업데이트 | 목표 상태와 실행 중인 task는 어떻게 다른가? |
| [Docker Volumes](https://docs.docker.com/engine/storage/volumes/) | Backup, restore, or migrate | Volume을 다른 환경으로 옮길 때 무엇을 복사하는가? |
| [PostgreSQL Backup](https://www.postgresql.org/docs/current/backup.html) | SQL Dump, File System Level Backup | 실행 중인 DB의 백업 방식을 어떻게 고르는가? |

## 근거를 기록하는 예

- **문서 확인** — Linux 설치 프로그램은 단일 노드 Swarm을 초기화한다. 설치 후 `docker node ls`로 해당 VM의 상태를 대조한다.
- **추론** — 같은 Host에 Dashboard와 앱이 있으면 Host 장애의 영향을 함께 받는다.
- **확인 필요** — 관리 API 장애 중에도 기존 앱에서 새 데이터를 저장할 수 있는가? [[tech/infra/cube-os/05-projects|프로젝트]]에서 읽기와 쓰기를 나누어 기록한다.

문서의 샘플 버전과 내려받은 파일의 태그가 다르면 설치 경로, 릴리스 태그, CPU 아키텍처, 관찰 시각을 함께 남긴다. 공개 기록에서는 실제 IP, 계정, 토큰과 내부 도메인을 가린다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/
- https://get.cubeos.app/install/
- https://github.com/cubeos-app
- https://www.qubes-os.org/intro/
- https://docs.docker.com/engine/swarm/services/
- https://docs.docker.com/engine/storage/volumes/
- https://www.postgresql.org/docs/current/backup.html
