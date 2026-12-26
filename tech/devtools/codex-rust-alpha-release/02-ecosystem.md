---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 검증 목적에 맞는 배포 채널 고르기

## 채널 비교

아래는 일반적인 배포 관행이다. Codex가 모든 단계를 순서대로 운영하거나 각 단계에 고정된 지원 기간을 제공한다는 근거는 없다.

| 채널 | 주된 질문 | 변경 위험 가정 | 적합한 검증 |
|---|---|---|---|
| Alpha | 초기 빌드에서 무엇이 깨지는가? | 높음 | 격리 환경에서 최소 재현 |
| Beta | 기존 환경과 함께 동작하는가? | 비교적 높음 | IDE·MCP·설정 조합 테스트 |
| Release Candidate | 출시를 막을 결함이 남았는가? | 변경 범위가 좁아짐 | 전체 회귀 및 rollback 연습 |
| Stable | 지원 대상에 배포할 수 있는가? | 상대적으로 낮음 | 제한 배포 후 오류율 관찰 |

`alpha.23`은 버전명에 Alpha가 있고 GitHub의 Pre-release 플래그도 켜져 있다. 플래그만으로는 Alpha와 Beta를 구별할 수 없다.

## 같은 버전을 조사하는 세 가지 방법

| 출발점 | 얻는 정보 | 주의점 |
|---|---|---|
| GitHub Release 화면 | 게시 주체, 상태, 본문, Assets 총수 | 목록 로딩 실패 시 파일별 정보가 보이지 않을 수 있다. |
| REST API | 파일별 이름, 바이트 크기, digest | 소스 압축본 URL은 업로드 목록과 분리된다. |
| Git tag로 지정한 소스 | 코드와 workflow 정의 | 실제 실행 로그와 빌드에 쓰인 환경은 별도 확인이 필요하다. |

예를 들어 “Linux에서만 실패한다”는 보고에는 먼저 API에서 CPU와 ABI가 일치하는 파일을 찾는다. 이후 같은 환경에서 기존에 검증한 버전과 Alpha를 비교한다. macOS 패키지와 Linux 패키지를 바꿔 가며 비교하면 버전 효과와 환경 효과를 구별하기 어렵다.

[[tech/devtools/codex-rust-alpha-release/README|학습 경로로 돌아가기]]

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.181.0-alpha.23
- https://api.github.com/repos/openai/codex/releases/498336837
- https://docs.github.com/en/rest/releases/releases#get-a-release-by-tag-name
- https://semver.org/lang/ko/
