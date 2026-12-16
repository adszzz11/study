---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# OCI로 배포하는 Agent Skill

## What

OCI package는 manifest, package configuration, payload layer로 구성된다. Payload에는 Skill이나 Plugin의 지침, 지원 스크립트, 참조 파일이 들어간다. 사람이 릴리스를 선택할 때는 `26.10.00` 같은 태그를 사용한다. 승인·설치 기록에는 `sha256:…` 형태의 manifest digest를 남긴다. 태그가 다른 manifest를 가리키게 되어도 digest로 동일한 릴리스를 지정할 수 있다.

## Why

| 승인 질문 | 확인에 쓰는 자료 |
|---|---|
| 누가 package를 게시했는가? | 신뢰하는 NGC 공개키로 검증한 OCI 서명 |
| 추출한 Skill이 서명된 내용과 일치하는가? | NVIDIA Agent root certificate로 검증한 내장 Skill 서명 |
| 설치 대상이 검토한 릴리스와 같은가? | 승인 목록의 manifest digest와 내려받은 manifest의 SHA-256 |
| 업무 정확성·보안·효율에 어떤 영향이 있는가? | 격리 환경에서 수행한 Skill 사용 전후 평가 |

## 핵심 특징

- **Package 검증** — ORAS로 digest가 지정된 package를 로컬 OCI layout에 복사한다. 로컬 manifest의 SHA-256을 승인된 값과 대조하고 Cosign 2.x로 OCI 서명을 검증한다. manifest의 layer descriptor는 payload layer를 digest로 가리킨다.
- **Skill 검증** — OCI 서명 검증을 통과한 뒤 payload를 추출한다. `model_signing`으로 추출한 Skill의 `skill.oms.sig`를 NVIDIA Agent root certificate에 대해 별도로 검증한다. 각 검증은 검증자가 신뢰하는 공개키 또는 인증서를 전제로 한다.
- **평가 증빙** — SkillEvaluator는 품질·보안·성능 평가에 쓰인다. NVIDIA Plugin 검증에는 구조·metadata 검사, 구성 요소 보안 검사, 격리 환경에서 여러 coding agent의 Plugin 사용 전후 비교가 포함된다. 비교 항목은 보안, 정확성, 기능 발견 용이성, 효과성, 효율성이다.
- **연관 artifact** — NGC는 OCI Referrers API로 package에 연결된 자료를 조회한다. SBOM은 구성 요소를 열거하고, VEX는 알려진 취약점이 해당 artifact에 영향을 주는지 설명한다. 내부 registry로 승격할 때 필요한 서명·평가 자료·SBOM·VEX와 연결 관계를 함께 확인한다.

[[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
