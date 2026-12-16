---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# OCI 기반 Agent Skill 배포와 이중 서명 검증

> **한 줄 정의**: Agent Skill의 지침·스크립트·참조 파일을 버전이 지정된 OCI artifact로 배포하고, 설치 전에 승인된 manifest digest와 OCI package 서명, 내장 Skill 서명을 검증하는 소프트웨어 공급망 방식이다.

## Overview

Skill을 설치하면 coding agent가 읽는 지침과 실행할 수 있는 코드가 바뀐다. 승인 기록에 manifest digest를 남기면 검토한 릴리스와 실제 설치에 사용한 릴리스를 대조할 수 있다. NVIDIA는 GitHub에서 평가·서명한 Skill과 Plugin을 배포하고, NGC Catalog Registry에서는 일부 Skill을 서명된 OCI package로 제공한다.

- **배포** — NGC Catalog Registry에서 ORAS로 OCI artifact를 가져오고, OCI Referrers API로 제공되는 연관 증빙을 찾는다.
- **검증** — SHA-256으로 릴리스를 고정하고, Cosign 2.x로 package 서명을, `model_signing`으로 추출된 Skill 서명을 검증한다.
- **승인** — SkillEvaluator 결과, plugin card, 서명된 benchmark report와 제공되는 SBOM·VEX를 검토해 승인 기록을 digest에 연결한다.
- **실행** — 검증한 Skill을 `npx skills add`로 설치한다. cuOpt 예제는 solver `26.10.1`과 지원되는 NVIDIA GPU·driver를 사용한다.

## Learning Path

- [ ] [[tech/infra/verifiable-oci-agent-skills/01-overview|Overview]] — package 구조와 두 서명의 검증 범위 파악
- [ ] [[tech/infra/verifiable-oci-agent-skills/02-ecosystem|Ecosystem]] — GitHub, NGC, 사내 registry의 도입 조건 비교
- [ ] [[tech/infra/verifiable-oci-agent-skills/03-references|References]] — 원문에서 실습 경로와 근거 확인
- [ ] [[tech/infra/verifiable-oci-agent-skills/04-learning/01-getting-started|시작하기]] — cuOpt Skill 가져오기·검증·설치
- [ ] [[tech/infra/verifiable-oci-agent-skills/04-learning/02-deep-dive|Deep Dive]] — 검증 실패 실습과 solver 결과 검토
- [ ] [[tech/infra/verifiable-oci-agent-skills/05-projects|Projects]] — 승인 파이프라인, 단절 환경, 채택 평가 설계
- [ ] [[tech/infra/verifiable-oci-agent-skills/cheatsheet|Cheatsheet]] — 설치 전 검증 순서와 기록 항목 확인

## When To Use

- 조직이 검토한 Skill 릴리스를 고정하고, 릴리스별 승인 기록과 설치 이력을 연결해야 할 때.
- 기존 OCI registry를 활용해 승인된 Skill과 검증 자료를 내부에 배포할 때.
- 단절 환경을 대상으로 검증 도구와 실행 의존성까지 내부에서 제공할 수 있을 때.

## When Not To Use

- 개인이 직접 관리하는 Skill을 로컬에서 반복 수정하며 시험하고, 릴리스 단위 승인이나 설치 추적이 필요 없을 때.
- 검증할 공개키·인증서와 승인된 digest를 확보할 수 없을 때.
- agent의 실제 설치 경로에 승인 목록을 적용할 수 없거나, 현재 필요한 판단이 업무 품질 평가에만 한정될 때.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/Infra]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills 생태계]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
