---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Docker와 Colima의 역할

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

## What

Linux 컨테이너는 Linux 커널의 격리 기능을 사용한다. macOS에서 Linux 컨테이너를 실행하려면 Linux 커널이 있는 환경이 필요하다. Docker Desktop은 Linux VM과 Docker Engine을 데스크톱 앱에 통합한다. Colima는 Lima를 통해 Linux VM을 만들고 터미널에서 그 수명 주기와 컨테이너 런타임을 관리한다.

```text
macOS 호스트
  Docker CLI / Docker Compose
        │ Docker context가 가리키는 endpoint
        ▼
  Colima가 Lima를 통해 관리하는 Linux VM
        └─ Docker Engine → images · containers · named volumes
```

## Why

- **환경 재현** · `Dockerfile`로 빌드 입력을 선언하고 Compose로 앱, DB, 네트워크, volume을 함께 정의한다.
- **점진적 전환** · Docker Engine을 사용하면 Docker CLI·Compose와 기존 파일을 대체로 재사용할 수 있다. Docker Desktop과 Colima의 daemon은 각각 별도의 상태를 가지므로 전환 전에 필요한 데이터와 이미지를 식별한다.

## 특징

| 항목 | 확인할 동작 |
|---|---|
| CLI와 daemon | `docker context ls`, `docker context show`, `docker version`으로 대상과 연결 상태를 확인한다. `DOCKER_CONTEXT`나 `DOCKER_HOST` 같은 환경 변수도 연결에 영향을 준다. Colima에서 containerd를 선택하면 일반적으로 `nerdctl`을 사용한다. |
| Bind mount | macOS 소스가 VM을 거쳐 컨테이너에 연결된다. 저장소에서 실제 hot reload와 파일 읽기·쓰기 시간을 확인한다. |
| Named volume | Engine이 수명 주기를 관리한다. 다른 daemon에서 같은 이름의 volume을 만들어도 내부 데이터는 별도로 백업·복원해야 한다. |
| 네트워크 | 컨테이너 안의 `localhost`는 해당 컨테이너다. Compose 서비스끼리는 서비스 이름과 컨테이너 포트로 연결한다. macOS에서 접근할 포트는 `ports`로 공개한다. 컨테이너에서 macOS로 역접속하는 이름과 동작은 현재 환경에서 확인한다. |
| 아키텍처 | Apple Silicon에서는 의존 이미지의 `linux/arm64` 지원을 확인한다. `--platform linux/amd64`는 대상 플랫폼을 지정하며, 실행과 성능은 가상화·에뮬레이션 설정에 따라 검증한다. |
| VM 리소스 | VM에 할당된 CPU, 메모리, 디스크를 여러 서비스가 공유한다. 빌드가 느리면 VM 리소스, 파일 I/O, 캐시 적중, 교차 아키텍처 실행을 각각 확인한다. |

## Sources

- Lima의 가상화 및 파일 공유 <https://lima-vm.io/>
- Docker context와 연결 대상 <https://docs.docker.com/engine/manage-resources/contexts/>
- Bind mount <https://docs.docker.com/engine/storage/bind-mounts/>
- Named volume <https://docs.docker.com/engine/storage/volumes/>
