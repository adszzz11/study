---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Docker와 Colima를 활용한 macOS 컨테이너 개발 환경

> **한 줄 정의**: Docker는 컨테이너 이미지를 빌드하고 컨테이너를 실행하는 도구 체계이며, Colima는 macOS에서 Linux VM을 띄워 Docker Engine 같은 컨테이너 런타임을 사용할 수 있게 하는 도구다.

## Overview

- **기본 구성** · macOS → Colima/Lima → Linux VM → Docker Engine
- **개발 인터페이스** · Docker CLI, Docker context, `Dockerfile`, Docker Compose
- **운영 확인 항목** · VM 리소스, 포트 공개, bind mount 파일 변경 감지, named volume 백업·복원
- **호환성 확인 항목** · `linux/arm64`·`linux/amd64` 이미지, 에뮬레이션, Docker API를 사용하는 IDE·테스트 도구

Docker Desktop에서 Colima의 Docker Engine으로 전환할 때 기존 `Dockerfile`과 Compose 구성은 대체로 재사용할 수 있다. 이미지, 컨테이너, named volume은 각 daemon에서 관리한다. 전환 후 PostgreSQL이 빈 상태로 뜨면 현재 context와 Compose 프로젝트에서 사용하는 volume부터 확인한다.

## Learning Path

- [ ] [[tech/devtools/docker-colima-local-development/01-overview|Overview]]에서 macOS, VM, Docker Engine의 역할을 구분한다.
- [ ] [[tech/devtools/docker-colima-local-development/02-ecosystem|Ecosystem]]에서 팀의 요구에 맞는 실행 환경을 비교한다.
- [ ] [[tech/devtools/docker-colima-local-development/03-references|References]]에서 설치 조건과 사용 중인 버전의 옵션을 확인한다.
- [ ] [[tech/devtools/docker-colima-local-development/04-learning/01-getting-started|시작하기]]에서 Compose 앱과 DB를 띄운다.
- [ ] [[tech/devtools/docker-colima-local-development/04-learning/02-deep-dive|심화 실습]]에서 DB 복원과 플랫폼·파일 성능을 검증한다.
- [ ] [[tech/devtools/docker-colima-local-development/05-projects|Projects]]에서 팀 전환과 CI 적용의 성공 기준을 정한다.
- [ ] [[tech/devtools/docker-colima-local-development/cheatsheet|Cheatsheet]]의 명령으로 연결 대상과 실행 상태를 점검한다.

## When To Use

- macOS에서 기존 Docker CLI와 Compose 기반 개발 환경을 터미널 중심으로 운영할 때
- 프로젝트의 DB와 의존 서비스를 구성 파일로 재현하고 VM 리소스나 파일 공유 설정을 직접 조정할 때

## When Not To Use

- 팀이 Docker Desktop의 GUI 또는 특정 통합 기능을 표준으로 사용해야 할 때
- 배포 대상과 동일한 CPU 아키텍처에서 성능이나 네이티브 의존성을 검증해야 하는데 로컬에서 에뮬레이션만 가능한 경우. 이때는 해당 아키텍처의 Linux 환경에서 검증한다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Devtools]]
- [[tech/infra/kubernetes/README|Kubernetes]]

## Sources

- Colima 설치와 런타임 구성 <https://github.com/abiosoft/colima>
- Docker context <https://docs.docker.com/engine/manage-resources/contexts/>
- Docker Compose 네트워크 <https://docs.docker.com/compose/how-tos/networking/>
