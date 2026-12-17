---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# macOS 컨테이너 실행 환경 비교

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

| 선택지 | 구성 | 적합한 상황 | 전환 시 검증할 항목 |
|---|---|---|---|
| Docker Desktop | Linux VM, Docker Engine, 데스크톱 UI | 팀이 같은 GUI와 데스크톱 통합 기능을 쓸 때 | 조직에 적용되는 라이선스 조건과 요구 기능의 지원 범위 |
| Colima + Docker Engine | Colima/Lima가 VM을 관리하고 Docker CLI가 VM의 daemon에 연결 | 기존 Docker CLI·Compose를 터미널 중심으로 운영할 때 | Docker context, Compose 플러그인, bind mount, volume 데이터 이전, IDE와 SDK 연결 |
| Colima + containerd | Colima/Lima VM에서 containerd를 사용하고 일반적으로 `nerdctl`로 조작 | containerd 중심의 실습이나 작업 환경이 필요할 때 | Docker API를 사용하는 SDK·IDE·테스트 도구의 연결 방식과 필요한 Compose 기능의 지원 여부 |
| 원격 Linux의 Docker Engine | macOS의 Docker CLI가 원격 Linux daemon에 연결 | 원격 서버의 CPU 아키텍처나 자원으로 빌드·테스트할 때 | 연결 권한, 소스 전달 방법, 원격 daemon 기준의 bind mount 경로 |

1. 팀이 실제로 호출하는 명령과 Docker API 사용 도구를 목록으로 정리한다.
2. 대표 프로젝트에서 이미지 빌드, 서비스 기동, DB 복원, hot reload를 검증한다.
3. Apple Silicon과 CI의 아키텍처가 다르면 배포 대상 플랫폼에서 통합 테스트를 한 번 더 실행한다.

## Sources

- Docker Desktop 및 구독 조건 <https://docs.docker.com/desktop/>
- Colima 런타임과 프로필 <https://github.com/abiosoft/colima>
- nerdctl 명령과 Compose 지원 범위 <https://github.com/containerd/nerdctl>
- SSH를 통한 Docker daemon 연결 <https://docs.docker.com/engine/security/protect-access/>
