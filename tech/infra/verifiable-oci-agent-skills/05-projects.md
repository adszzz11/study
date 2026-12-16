---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 프로젝트 — 승인·배포·채택 평가

## 사내 Skill 승인·배포 파이프라인

1. 릴리스별 source registry, 태그, manifest digest, 검증에 사용한 공개키·인증서, 확보한 평가 자료와 승인 결과를 기록한다.
2. 승인한 package와 필요한 검증 자료를 사내 registry에 복제한다. 대상 registry에서 같은 digest와 증빙을 조회할 수 있는지, OCI Referrers 연결이 유지되는지 확인한다.
3. 개발자 설치 경로에서 승인 목록을 적용하고, 검증을 통과한 릴리스의 digest를 설치 기록에 남긴다.

완료 기준은 승인 기록, 내부 registry의 manifest, 개발자 설치 기록을 같은 digest로 대조할 수 있는 상태다. 미승인 digest 또는 필수 검증 실패가 설치를 차단하는지도 확인한다.

## Air-gapped 설치 검증

1. 내부 registry, 검증 도구, 신뢰 키·인증서, agent 모델, runtime 의존성과 필요한 설치 도구를 내부에서 제공한다.
2. 원문의 온라인 키·인증서 획득 단계를 내부 신뢰 자료 조회로 바꾸고, 외부 접근이 차단된 시험 환경에서 가져오기·검증·설치·실행을 재현한다.

완료 기준은 외부 조회 없이 두 서명 검증과 설치, 대표 업무 실행까지 성공하는 것이다. 실습 중 외부 다운로드가 필요한 구성 요소가 있으면 내부 공급 경로를 마련하고 다시 시험한다.

## 업무별 Skill 채택 평가

1. 실제 업무를 대표하는 소수의 과제와 채점 기준을 선정한다.
2. 같은 agent와 runtime을 사용해 격리 환경에서 Skill 사용 전후를 비교한다. cuOpt 과제라면 API 사용의 정확성, solver 상태 처리, 제약 충족 확인, 목적값 재계산을 각각 채점한다.
3. 과제, agent·solver 버전, 결과와 승인 대상 digest를 함께 보관한다.

완료 기준은 검토자가 평가 대상 릴리스와 비교 조건을 확인하고 채택 근거를 재검토할 수 있는 상태다.

[[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
