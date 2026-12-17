---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 적용 프로젝트

[[tech/devtools/docker-colima-local-development/README|학습 경로]]

## 팀 개발 환경 전환

1. 기존 context에서 서비스, 이미지, named volume과 Docker API를 사용하는 IDE·테스트 도구를 목록으로 만든다. 필요한 DB 데이터를 백업하고 복원 검증을 마친다.
2. Colima context에서 같은 `Dockerfile`과 Compose 구성으로 빌드하고 서비스 전체를 기동한다. 새 DB에 백업을 복원하고 앱이 복원된 데이터를 읽는지 확인한다.
3. IDE·테스트 도구 연결과 hot reload를 확인한다. 팀 문서에 context 확인 명령, 백업 대상, 복원 순서, 기존 환경으로 돌아가는 조건을 남긴다.

**완료 기준** · 이미지 빌드, 전체 서비스 기동, DB 복원, IDE·테스트 도구 연결, hot reload가 모두 통과한다.

## Apple Silicon과 CI의 아키텍처 정합성 검증

서비스별 base image, 로컬 실행 플랫폼, CI 빌드 플랫폼, 배포 플랫폼을 표에 기록한다. 네이티브 라이브러리를 사용하는 서비스는 배포 대상과 같은 플랫폼에서 통합 테스트한다.

| 서비스 | Base image | 로컬 실행 | CI 빌드 | 배포 | 배포 플랫폼 테스트 |
|---|---|---|---|---|---|
| 예시 앱 | 프로젝트 Dockerfile 기준 | linux/arm64 | linux/amd64 | linux/amd64 | 네이티브 의존성 로딩과 주요 요청 확인 |

**완료 기준** · 배포 플랫폼용 이미지가 생성되고 해당 플랫폼에서 실행과 통합 테스트가 통과한다.

## 로컬 개발 성능 비교

동일한 저장소, 이미지 플랫폼, VM 리소스를 기준으로 초기·반복 빌드, 의존성 설치, 파일 변경 후 재시작 시간을 측정한다. 파일 공유 방식과 VM 자원은 개별 실험에서 하나씩 바꾼다.

**완료 기준** · 자주 실행하는 작업의 중앙값과 실패 횟수가 비교표에 남고, 선택한 설정에서 hot reload가 통과한다. 측정 방법은 [[tech/devtools/docker-colima-local-development/04-learning/02-deep-dive|심화 실습]]을 따른다.

## Sources

- Docker context 관리 <https://docs.docker.com/engine/manage-resources/contexts/>
- Docker 다중 플랫폼 빌드 <https://docs.docker.com/build/building/multi-platform/>
- Docker 빌드 캐시 <https://docs.docker.com/build/cache/>
