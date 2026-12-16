---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 출처와 읽을 지점

| 확인할 내용 | NVIDIA 원문에서 볼 지점 |
|---|---|
| Skill과 Plugin의 검증 차이 | GitHub Skill 평가·서명과 Plugin 검증 절차, DOCA·FLARE의 증빙 구성 |
| 수동 검증 명령과 신뢰 자료 | cuOpt Skill 페이지의 `Get Skill → Manual`, digest·서명 검증과 설치 순서 |
| 설치 후 코드 검토 | 정수 최적화 예제, solver 버전, 실행 결과 |
| 배포 범위와 상호운용성 | NGC Registry, OCI Referrers API, Agent Package Specification 및 파트너 협력 |

수동 실습에 사용할 registry reference, 서명 검증 명령, 공개키·인증서 위치는 해당 릴리스의 Manual 안내에서 확인한다. 내부 registry 승격과 단절 환경 검증은 이 학습 노트의 적용 과제다.

[[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
