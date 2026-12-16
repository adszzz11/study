---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Agent Skill 배포 방식 비교

| 배포 방식·구성 요소 | 배포 단위와 검증 | 도입 시 판단 기준 |
|---|---|---|
| NVIDIA GitHub verified skills | 개별 Skill, 암호화 서명, SkillEvaluator 평가 | GitHub 접근이 가능하고 개별 Skill을 도입할 때 적합하다. |
| NVIDIA Plugin Catalog | DOCA·FLARE처럼 관련 Skill을 묶은 Plugin, bundle 서명, plugin card, 서명된 benchmark report | 함께 쓰는 기능을 한 번에 설치하고 Plugin 단위로 검토할 때 적합하다. |
| NGC Catalog Registry | 일부 Skill의 버전 지정 OCI package, manifest digest, OCI 서명, 내장 Skill 서명 | 릴리스를 digest로 고정하고 기존 registry 승인·배포 흐름에 편입할 때 적합하다. |
| 사내 OCI registry | 승인한 package와 검증 자료의 내부 복제본 | 대상 registry에서 같은 digest로 조회되고 필요한 자료의 연결 관계가 유지되는지 확인한다. |
| Agent Package Specification | registry·marketplace·agent harness 간 같은 릴리스의 배포·검증을 위한 공개 초안 | 상호운용성이 필요하면 지원 범위를 확인한다. 원문은 Red Hat·JFrog 협력을 검토·승인 흐름에 관한 작업으로 소개한다. |

- **신뢰 자료** — package를 내부로 복제해도 검증에 쓰는 공개키와 root certificate는 조직이 신뢰하는 경로로 공급해야 한다.
- **승격 기준** — 대상 registry를 실제 설치 경로로 사용해 같은 manifest digest와 필요한 검증 자료를 조회할 수 있는지 확인한다. 사내 설치 경로에는 승인 목록을 적용한다.
- **단절 환경** — registry 외에 키·인증서, 검증 도구, agent 모델, runtime 의존성도 내부에서 이용할 수 있어야 한다. 원문의 시연 범위는 연결된 환경의 NGC 다운로드와 설치다.

[[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
