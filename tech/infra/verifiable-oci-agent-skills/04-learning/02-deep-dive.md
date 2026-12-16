---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 — 설치 차단과 solver 결과 검토

## 실패 경로 실습

정상 릴리스에서 세 검증이 성공하는지 먼저 확인한다. 실패 실습에는 각각 별도의 복사본을 사용하고 검증 종료 상태와 설치 단계의 호출 여부를 기록한다.

| 실습 | 바꾸는 대상 | 기대 결과 |
|---|---|---|
| Digest 불일치 | 복사한 manifest의 바이트 | 로컬 SHA-256 대조가 실패하고 설치 단계가 호출되지 않는다. |
| OCI 서명 검증 실패 | 실습에서 사용하는 검증 공개키를 릴리스의 서명 키와 다른 키로 선택 | 같은 digest에 대한 Cosign 검증이 실패하고 설치 단계가 호출되지 않는다. |
| 내장 Skill 서명 검증 실패 | 검증한 package에서 추출한 payload 복사본의 서명 대상 파일 | 같은 인증서와 `skill.oms.sig`를 사용한 `model_signing` 검증이 실패하고 설치 단계가 호출되지 않는다. |

## cuOpt 실행 결과 검토

Skill 릴리스는 `26.10.00`이며, 원문 Python 예제의 cuOpt solver는 `26.10.1`이다. 실행에는 cuOpt가 지원하는 NVIDIA GPU, driver, Python 의존성이 필요하다. 재현 기록에는 Skill digest와 solver 버전을 각각 남긴다.

```text
maximize  3A + 2B
subject to
          A + B <= 4
          A <= 2
          A, B ∈ nonnegative integers
```

| 확인 항목 | 원문 결과와 검산 |
|---|---|
| Solver 상태 | `Optimal` |
| 해와 제약 | `A=2`, `B=2`. 합계는 4이고 A의 상한 2와 비음수 정수 조건을 만족한다. |
| 목적값 | `3×2 + 2×2 = 10`. 원문 출력은 `$10.00`이다. |

가능한 해에서 `3A + 2B = 2(A+B) + A ≤ 10`이며, 보고된 해가 상한에 도달한다. Skill의 성능 기여도를 판단할 때는 Skill 사용 전후를 비교한 benchmark report를 확인한다.

[[tech/infra/verifiable-oci-agent-skills/05-projects|실전 과제]] · [[tech/infra/verifiable-oci-agent-skills/README|학습 경로]]

## Sources

- [NVIDIA Technical Blog — Making Agentic Artifact Distribution More Secure with Verifiable, OCI-Packaged Skills](https://developer.nvidia.com/blog/making-agentic-artifact-distribution-more-secure-with-verifiable-oci-packaged-skills/)
