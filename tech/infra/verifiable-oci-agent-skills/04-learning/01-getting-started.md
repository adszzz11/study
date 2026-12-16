---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — cuOpt Skill 검증과 설치

## 실습 준비

- NGC의 cuOpt Numerical Optimization API Skill에서 `26.10.00`을 선택하고 `Get Skill → Manual`을 연다. Agent Assisted 경로도 제공된다. 각 검증 단계를 관찰하는 이 실습에서는 Manual을 사용한다.
- Bash에서 ORAS, Cosign 2.x, `model_signing`, `curl`, `jq`, `shasum`, `awk`, `tar`를 준비한다. 설치에는 Node.js와 `npx`가 필요하다.
- 승인 목록에서 기대 manifest digest를, 신뢰하는 배포 경로에서 NGC 공개키와 NVIDIA Agent root certificate를 확보한다. 격리된 실습 환경에서 시작한다.

## 가져오기부터 설치까지

1. Manual의 ORAS 명령으로 `@sha256:…`가 붙은 package reference를 로컬 OCI layout에 복사한다.
2. 로컬 manifest 파일의 SHA-256을 계산해 승인값과 일치하는지 확인한다. 아래 예제의 두 환경 변수에는 각각 승인된 digest와 실제 manifest 파일 경로를 넣는다.

```bash
(
  set -euo pipefail
  : "${APPROVED_DIGEST:?승인 목록의 sha256 digest 필요}"
  : "${LOCAL_MANIFEST:?로컬 OCI layout의 manifest 파일 경로 필요}"
  actual_hash=$(shasum -a 256 "$LOCAL_MANIFEST" | awk '{print $1}')
  if [[ "sha256:$actual_hash" != "$APPROVED_DIGEST" ]]; then
    printf '%s
' 'Manifest digest mismatch' >&2
    exit 1
  fi
  printf '%s
' 'Manifest digest verified'
)
```

3. Manual의 Cosign 2.x 명령으로 같은 digest의 OCI package 서명을 NGC 공개키에 대해 검증한다. 원문 예제는 `--insecure-ignore-tlog=true`를 사용하므로 이 단계의 확인 범위는 공개키 기반 서명 검증이다.
4. Payload를 추출한다. Manual의 `model_signing` 명령으로 `skill.oms.sig`를 NVIDIA Agent root certificate에 대해 검증한다.
5. 모든 검증이 성공한 경우에만 Manual의 `npx skills add` 명령으로 검증한 payload를 설치한다. 예제의 `--global --copy`는 전역 설치를 선택하고 파일을 복사하므로 대상 agent와 설치 위치를 확인한다.

검증 명령이 실패하면 그 자리에서 실습을 중단한다. 자동화에서는 digest 대조와 두 서명 검증의 종료 상태가 모두 성공일 때만 설치 단계에 진입시킨다. 릴리스 태그, manifest digest, 사용한 신뢰 자료와 설치 위치를 기록한다.

[[tech/infra/verifiable-oci-agent-skills/04-learning/02-deep-dive|심화 실습]] · [[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
