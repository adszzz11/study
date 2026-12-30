---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Cube OS — Self-hosted 인프라와 운영체제 아키텍처 분석

> **한 줄 정의**: Cube OS는 여러 대상을 가리킬 수 있는 이름으로, 이 노트에서는 Linux와 Docker Swarm을 기반으로 앱과 네트워크를 관리하는 Self-hosting 플랫폼 **CubeOS**를 분석한다.

## Overview

원자료에는 프로젝트 URL이 없어 의도한 대상과의 일치 여부는 **확인 필요**다. 여기서는 `cubeos-app`이 배포하는 CubeOS를 기준으로 삼는다. Xen으로 Desktop 환경을 격리하는 Qubes OS는 별개 프로젝트다.

같은 CubeOS라도 Raspberry Pi에 이미지를 기록할 때와 기존 Linux에 설치할 때 운영자가 맡는 범위가 달라진다. 후자를 기준으로 다음 질문을 추적한다.

| 질문 | 관찰할 증거 |
|---|---|
| OS 업데이트는 누가 맡는가? | Host 배포판과 CubeOS 배포 버전 |
| Dashboard가 열리지 않아도 앱은 동작하는가? | 관리 화면, 앱 응답, 저장한 데이터의 독립적인 확인 결과 |
| 새 장비에서 복구할 수 있는가? | 이미지 버전, 설정, Volume, DB 백업의 복원 기록 |

## Learning Path

- [ ] [[tech/infra/cube-os/01-overview|Overview]]에서 설치 방식별 책임 범위를 구분한다.
- [ ] [[tech/infra/cube-os/02-ecosystem|Ecosystem]]에서 같은 서비스를 운영할 대안을 비교한다.
- [ ] [[tech/infra/cube-os/03-references|References]]에서 대상 릴리스와 근거를 확인한다.
- [ ] [[tech/infra/cube-os/04-learning/01-getting-started|시작하기]]에서 격리된 Linux VM의 설치 전후를 비교한다.
- [ ] [[tech/infra/cube-os/04-learning/02-deep-dive|Deep Dive]]에서 관리 요청과 사용자 요청을 따로 추적한다.
- [ ] [[tech/infra/cube-os/05-projects|Projects]]에서 Offline 동작과 데이터 복구를 시험한다.
- [ ] [[tech/infra/cube-os/cheatsheet|Cheatsheet]]로 장애 증상별 첫 점검을 연습한다.

## When To Use

- 폐기 가능한 Homelab에서 Web Dashboard로 앱을 배포하고 Swarm에서 그 결과를 관찰할 때
- 인터넷 연결이 불안정한 현장에 가져갈 이미지와 의존성을 미리 파악할 때

## When Not To Use

- 공식 설치 가이드가 경고하는 pre-release를 운영 서비스나 유일한 데이터 사본에 적용하려 할 때
- 기존 DNS·DHCP에 영향을 줄 수 있는 변경을 격리하거나 원복할 수 없을 때

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Infra]]
- [[tech/infra/kubernetes/README|Kubernetes]]
- [[tech/infra/server-monitoring-analysis/README|서버 모니터링 분석]]

## Sources

- https://get.cubeos.app/
- https://get.cubeos.app/install/
- https://www.qubes-os.org/intro/
