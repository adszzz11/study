---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — Linux VM에서 첫 앱까지

## 1. 실험 환경 준비

공식 Linux 설치 가이드는 Debian 12 이상, Ubuntu 22.04 이상 등을 예로 들며 RAM 2 GB 이상, 디스크 10 GB 이상과 관리자 권한을 요구한다. 앱 데이터 공간은 따로 확보한다.

- 관리 PC에서만 접근할 수 있는 테스트 VM을 준비한다. 설치용 인터넷 연결은 허용하되 공유기 포트 포워딩은 설정하지 않는다.
- 기존 Swarm이나 실제 데이터가 없는지 확인하고 VM Snapshot을 만든다. 원복할 때는 실습 중 생성한 데이터가 사라진다.
- Raspberry Pi 이미지 경로는 SD 카드에 기록하는 방식이다. 아래 절차는 **기존 Linux 설치**에 한정한다.

## 2. 변경 전 기준선 수집

```bash
cat /etc/os-release
uname -m
free -h
df -h /
ip -brief address
sudo ss -lntup
```

`53`은 DNS, `67`은 선택형 DHCP, `80/443`은 Proxy, `5000`은 Registry, `6000–6039`는 플랫폼 서비스용이다. 이미 사용 중인 포트는 소유 프로세스를 확인한다. 기존 resolver가 53을 사용하면 첫 실습에서는 Pi-hole 설정을 건너뛴다. 이 목록은 외부 방화벽 개방 목록이 아니다.

## 3. 설치와 첫 접속

[공식 설치 페이지](https://get.cubeos.app/install/)의 Linux 경로를 확인한다. 아래처럼 다운로드와 실행을 분리하면 관리자 권한을 주기 전에 내용을 검토할 수 있다. 빈 실습 디렉터리에서 실행한다.

```bash
curl -fsSL https://get.cubeos.app -o cubeos-install.sh
less cubeos-install.sh
```

HTML이 내려오거나 출처와 변경 사항을 확인할 수 없으면 중단한다. Docker 설치, Swarm 초기화, DNS 변경 범위와 추가 다운로드 대상을 검토한 뒤에만 다음 명령을 실행한다.

```bash
sudo bash cubeos-install.sh
```

VM의 IP를 선택하고 전용 관리자 암호를 설정한다. 신뢰할 수 있는 실습망에서 `http://<VM-IP>:6011`에 접속한다. 이 주소는 평문 HTTP이므로 공용망에서 사용하지 않는다.

## 4. 배포 결과 대조

```bash
sudo docker node ls
sudo docker service ls
curl -sS -o /dev/null -w '%{http_code}\n' http://127.0.0.1:6011/
```

1. Manager에서 노드가 Ready인지, 각 서비스의 실행 수가 목표 수와 일치하는지 확인한다. HTTP 응답 코드와 실제 로그인 성공 여부는 구분한다.
2. App Store에서 비밀값 없이 실행 가능한 간단한 웹 앱을 고른다. 앱 이름, 이미지 버전, 접속 주소를 기록한다.
3. 서비스 목록을 다시 조회한다. 추가된 서비스와 앱 화면을 대조한다. 목록에 변화가 없으면 `sudo docker ps`에서 독립 컨테이너인지 확인한다.

**완료 기준**은 Dashboard 접속, 앱 응답, 해당 실행 단위 식별 세 가지다. 실패 시 [[tech/infra/cube-os/cheatsheet|증상별 점검표]]를 사용한다. 실험을 마치면 필요한 관찰 기록만 남기고 설치 전 Snapshot으로 복귀한다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/install/
- https://github.com/cubeos-app
- https://docs.docker.com/engine/swarm/services/
