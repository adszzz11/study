---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Cube OS의 범위와 운영 책임

## What — 이름부터 식별하기

| 표기 | 식별 단서 | 분석 범위 |
|---|---|---|
| CubeOS | cubeos-app, Dashboard, Docker Swarm | 이 글에서 선택한 Self-hosting 후보 |
| Qubes OS | Xen, qubes, Desktop | 작업별 VM 격리가 목적 |
| 동명의 Embedded OS | 보드 모델, 제조사, Firmware 버전 | 해당 정보가 없어 확인 필요 |

## Why — 앱 하나를 설치한 다음 생기는 일

사진 관리 앱을 예로 들자. 처음에는 컨테이너를 실행하면 된다. 가족이 사용하려면 LAN에서 찾을 이름과 접근 권한이 필요하다. 디스크 교체 후에는 원본 사진과 앨범 정보를 담은 DB를 함께 복구해야 한다. 이 과정에서 배포, 네트워크, 데이터 관리의 책임이 갈린다.

CubeOS는 App Store와 Dashboard로 배포 진입점을 제공한다. 설치 가이드는 Proxy Manager와 선택형 Pi-hole DNS도 설명한다. 앱별 인증, TLS 갱신, DB 일관성을 보장하는 백업까지 어느 범위로 자동화하는지는 **확인 필요**다.

## OS라는 이름이 포함하는 것

| 분류 | 관리 대상 | CubeOS에 적용하는 방법 |
|---|---|---|
| Independent OS | Kernel, Bootloader, Userspace | 자체 Kernel 개발 여부는 이름만으로 판단할 수 없다. |
| Linux Distribution | Kernel 패키지와 시스템 구성 | 이미지의 기반 배포판과 업데이트 경로를 확인한다. |
| Appliance OS | 부팅 이미지와 앱 환경 | Raspberry Pi 전용 이미지 방식에 가까운 운영 모델이다. |
| Management Layer | 기존 Host 위의 서비스 | Linux 설치 경로에서는 Host 패치를 운영자가 별도로 추적한다. |
| Self-hosted PaaS | 앱 배포와 운영 | 앱 카탈로그 외에 소스 빌드와 배포 이력도 필요한지 구분한다. |

## 계층별로 읽는 설치 결과

기존 Linux 설치 가이드에 나온 구성 요소를 역할별로 정리했다. 각 줄은 분석 단위이며 실제 API 호출 순서는 버전별 확인이 필요하다.

```text
관리 인터페이스    Dashboard / CLI
관리 서비스        API / HAL (Hardware Abstraction Layer)
배포와 실행        Docker Swarm services → tasks → containers
통신과 상태        Proxy Manager / 선택형 DNS / 앱별 저장소
호스트             Linux kernel / network interfaces / disks
```

HAL은 하드웨어 기능을 API로 노출하는 계층이다. 장치 제어가 필요한 앱을 평가할 때는 허용한 장치와 호출 권한을 기록한다. 일반 앱의 요청 처리에 HAL이 필요한지도 따로 확인한다.

다음 단계에서는 [[tech/infra/cube-os/02-ecosystem|같은 앱을 직접 운영할 때의 차이]]를 비교한다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/
- https://get.cubeos.app/install/
- https://github.com/cubeos-app
- https://www.qubes-os.org/intro/
