---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive — 관리 장애와 데이터 장애 구분하기

## 두 요청의 경로

아래는 장애 지점을 찾기 위한 참조 모델이다. 실제 앱의 Proxy 사용 여부와 DB 위치는 배포 설정에서 확인한다.

```text
Control Plane
  운영자 → Dashboard → Management API → Swarm service spec
                                         ↓ reconciliation
                                     task → container

Data Plane
  사용자 → DNS 조회 → Proxy 또는 공개 포트 → 앱 → DB / 파일
```

앱 설치 버튼을 누르면 관리 요청이 발생한다. 이미 배포된 앱을 읽는 요청은 별도 경로를 탈 수 있다. 두 경로가 같은 DNS나 인증 서비스에 의존하면 장애가 함께 나타날 수 있다.

## 목표 상태와 관찰 상태

Manager에서 `docker service ls`의 NAME을 아래 변수에 넣는다.

```bash
svc='example-service'
sudo docker service inspect --format '{{.Spec.TaskTemplate.ContainerSpec.Image}}' "$svc"
sudo docker service ps --no-trunc "$svc"
sudo docker service inspect --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}' "$svc"
```

- Image 출력에서 태그와 digest를 구분한다. 같은 태그가 가리키는 이미지가 바뀌면 재현이 어려워진다.
- task 이력에서 Desired State와 Current State를 비교한다. 이전 task의 Shutdown과 현재 task의 반복 실패를 구별한다.
- Mount의 Source와 Target을 기록한다. Mount가 비어 있다면 외부 DB나 Object Storage 사용 여부도 확인한다.

## Networking과 Service Discovery

LAN 클라이언트의 이름 해석과 컨테이너 사이의 서비스 이름 해석은 별개다. 예를 들어 브라우저가 앱의 LAN 주소를 찾더라도 앱이 내부 DB 이름을 해석하지 못하면 저장 요청은 실패한다.

| 관찰 | 다음 확인 |
|---|---|
| Dashboard만 실패하고 앱은 읽고 쓸 수 있음 | Dashboard와 API 각각의 응답, 공통 인증 의존성 |
| 도메인 접속만 실패함 | DNS 응답 IP, Proxy의 Host 규칙, TLS 인증서 이름 |
| 앱 화면은 열리지만 저장에 실패함 | DB 연결, Volume 권한, 디스크 여유 공간 |

HTTPS를 IP 주소로 직접 호출하면 Host와 TLS SNI가 바뀔 수 있다. [[tech/infra/cube-os/cheatsheet|curl --resolve 예시]]로 이름을 유지하면서 DNS만 우회해 비교한다.

## Storage와 Lifecycle

`Configure → Deploy → Health Check → Monitor → Backup → Update → Verify`

| 저장 방식 | 복원 전에 확인할 사항 |
|---|---|
| Bind Mount | 새 Host의 절대 경로, UID/GID, 쓰기 권한 |
| Docker Volume | 실제 Volume 이름, Driver, 연결 노드와 백업 위치 |
| NFS / SMB | 원격 공유의 접근 권한, 재연결과 지연 시 동작 |
| Btrfs / ZFS Snapshot | 촬영 시점의 DB 일관성과 별도 장비 복제 여부 |

예를 들어 v2가 사진 설명 열을 삭제했다면 v1 이미지를 다시 실행해도 삭제한 값은 돌아오지 않는다. 업데이트 전 쓰기를 멈추거나 앱의 일관성 보장 절차를 사용해 DB와 파일을 같은 복구 시점으로 맞춘다. 설정과 Secret은 별도 보호하고, 새 환경에서 호환되는 버전으로 복원한 뒤 사진과 설명을 대조한다.

RAID는 디스크 고장에, 로컬 Snapshot은 특정 시점 복귀에 유용하다. 장비 전체 손실에 대비하려면 다른 장애 영역에 백업을 두고 [[tech/infra/cube-os/05-projects|복원 훈련]]으로 확인한다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/install/
- https://docs.docker.com/engine/swarm/services/
- https://docs.docker.com/engine/storage/volumes/
- https://www.postgresql.org/docs/current/backup.html
