---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem — 한 대의 서버에서 어디까지 맡길까

## 사진 앱과 DB를 배포하는 경우

| 선택지 | 운영자가 다루는 단위 | 선택할 이유 | 먼저 확인할 비용 |
|---|---|---|---|
| Docker Compose | YAML의 services, networks, volumes | 한 대에서 구성을 파일로 재현 | DNS, Proxy, 백업 절차를 직접 연결 |
| CubeOS의 Linux 설치 | Dashboard 앱과 하위 Swarm service | 카탈로그 배포와 네트워크 관리를 함께 실습 | 기존 포트 충돌, 설정 내보내기, 릴리스 호환성 |
| Docker Swarm 직접 운영 | service, task, node | 복제 수와 업데이트 정책을 직접 제어 | Manager 유지, 노드별 저장소 배치 |
| Kubernetes / K3s | Deployment, Service, PVC | 여러 워크로드의 배치와 정책을 선언적으로 관리 | 클러스터 업데이트와 Storage 구성 |
| NAS OS | 공유 폴더, 사용자, Snapshot | 파일 공유와 복원이 우선인 경우 | 앱 DB 백업과 파일 권한의 정합성 |

Docker Engine과 Podman은 컨테이너 실행 방식을 검토할 때 비교한다. Compose는 여러 서비스를 기술하고 실행하는 도구이고, Swarm은 서비스의 목표 상태를 유지하는 Orchestrator다. CubeOS의 설치 문서에서 확인되는 초기 구성은 **단일 노드 Swarm**이다. 이 구성에서 서버 전원이 꺼지면 같은 서버의 복제본도 함께 중단된다.

## 선택을 바꾸는 조건

- **구성 재현**이 목표라면 Compose 파일과 별도 백업만으로 새 VM에서 복구하는 시간을 먼저 잰다. CubeOS에서도 같은 작업을 반복해 생략되는 수동 단계를 센다.
- **장비 장애 대응**이 목표라면 다른 노드에서 원본 사진과 DB에 접근할 수 있는지 확인한다. 로컬 Volume 이름만 같아도 내용은 다를 수 있다.
- **Desktop 보안 격리**가 목표라면 Qubes OS의 VM 경계를 검토한다. 서버 앱 배포 실험과 평가 기준이 다르다.

클러스터의 선언적 상태 관리 개념은 [[tech/infra/kubernetes/README|Kubernetes]]와 연결해 읽는다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/install/
- https://docs.docker.com/compose/
- https://docs.docker.com/engine/swarm/services/
- https://kubernetes.io/docs/concepts/overview/
- https://www.qubes-os.org/intro/
