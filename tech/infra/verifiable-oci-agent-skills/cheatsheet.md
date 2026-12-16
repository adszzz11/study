---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — 설치 전 검증

```text
승인된 manifest digest 확인
  → ORAS로 digest 지정 package를 OCI layout에 복사
  → 로컬 manifest SHA-256 대조
  → Cosign 2.x와 NGC 공개키로 OCI 서명 검증
  → payload 추출
  → model_signing과 NVIDIA Agent root certificate로 Skill 서명 검증
  → 검증된 payload를 npx skills add로 설치
```

| 항목 | 기억할 점 |
|---|---|
| 태그 / digest | `26.10.00`은 Skill 릴리스 태그다. 승인·설치 이력의 식별자는 manifest digest다. |
| OCI 서명 | manifest를 인증한다. manifest의 layer descriptor는 payload를 digest로 가리킨다. |
| Skill 서명 | 추출한 Skill을 `skill.oms.sig`로 검증한다. |
| Transparency log | 원문의 Cosign 옵션 `--insecure-ignore-tlog=true`는 log 확인을 생략한다. |
| 설치 중단 | digest 불일치 또는 서명 검증 실패 시 설치를 중단한다. |
| 연관 증빙 | 제공되는 서명, 평가 보고서, SBOM, VEX와 package의 연결 관계를 확인한다. |
| cuOpt 실행 | Skill `26.10.00`, solver `26.10.1`. 원문 결과는 `Optimal`, `A=2`, `B=2`, `$10.00`이다. |

## 승인·설치 기록

- [ ] Source registry, 릴리스 태그, manifest digest
- [ ] 검증 공개키·인증서 식별 정보, OCI·Skill 서명 검증 결과
- [ ] 확보한 평가 자료, 승인 결과, 사내 registry의 복제 확인
- [ ] 설치에 사용한 digest와 설치 위치

[[tech/infra/verifiable-oci-agent-skills/04-learning/01-getting-started|수동 실습]] · [[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
