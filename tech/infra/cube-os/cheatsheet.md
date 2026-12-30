---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# CubeOS Cheatsheet

기존 Linux에 설치한 단일 노드 Swarm 기준이다. Docker 조회는 Manager에서 실행한다.

## 증상별 첫 점검

| 증상 | 명령 | 읽는 법 |
|---|---|---|
| 관리 화면 접속 실패 | `sudo ss -lntup` | 6011 바인딩 주소와 소유 프로세스 확인 |
| DNS 설정 충돌 | `sudo ss -lnutp 'sport = :53'` | 기존 resolver와 Pi-hole 점유 여부 확인 |
| 앱 배포 지연 | `sudo docker service ls` | REPLICAS의 실행 수와 목표 수 비교 |
| task 반복 교체 | `sudo docker service ps --no-trunc "$svc"` | 최근 오류와 이전 종료 이력 구분 |
| 저장 실패 | `df -h`, `df -i` | 용량과 inode 고갈을 각각 확인 |
| Volume 위치 불명 | `sudo docker volume ls` | 이름을 Mount 설정과 대조 |

## 이름 해석과 Proxy 분리

테스트 도메인과 Proxy IP로 바꿔 실행한다. HTTPS가 설정된 앱에만 적용한다.

```bash
host=app.example.test
proxy_ip=192.0.2.10
getent hosts "$host"
curl -sS -o /dev/null -w '%{http_code}\n' "https://$host/"
curl -sS --resolve "$host:443:$proxy_ip" -o /dev/null -w '%{http_code}\n' "https://$host/"
```

두 번째 요청만 성공하면 DNS 응답과 지정한 IP를 비교한다. 둘 다 인증서 오류가 나면 이름과 신뢰 체인을 확인한다. 인증서 검증은 유지한다.

## 업데이트 직전

- [ ] `svc`에 실제 서비스 이름을 넣고 이미지 digest와 Mount를 [[tech/infra/cube-os/04-learning/02-deep-dive|조회]]했다.
- [ ] DB migration의 역호환성과 이전 버전의 읽기 가능 여부를 검토했다.
- [ ] 별도 저장소에 백업하고 빈 환경에서 복원했다.
- [ ] 변경 전후에 동일한 읽기·쓰기 요청으로 검증한다.

로그와 inspect 출력은 내부 주소나 Secret을 포함할 수 있다. 공개 기록에는 필요한 필드만 가려서 남긴다.

[[tech/infra/cube-os/README|학습 경로로 돌아가기]]

## Sources

- https://get.cubeos.app/install/
- https://docs.docker.com/engine/swarm/services/
- https://docs.docker.com/engine/storage/volumes/
