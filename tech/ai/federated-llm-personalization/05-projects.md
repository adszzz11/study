---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

아래 프로젝트는 survey의 분류를 실제 적용 조건에 대입한 설계 예시다.

| 프로젝트 | 공유 자산 | client가 로컬에 두는 정보 | 평가 |
|---|---|---|---|
| 조직별 문서 질의응답 agent | 공통 답변 template과 재사용 가능한 질의응답 사례 | 조직 문서, 검색 권한, 인용 규칙 | 근거 인용 정확도, 조직별 답변 성공률, 공유 사례 적용 전후 성능 차이 |
| 이기종 tool 환경의 운영 지원 agent | 문의 분류, 진단 정보 수집, 결과 요약 skill | 팀별 tool 연결, 입력 매핑, 접근 권한 | 로드·실행 성공률, 전체 작업 완료율, 권한·스키마·가용성별 실패 건수 |
| Fine-tuning과 agent adaptation 비교 | 모델 학습 신호 또는 prompt·memory·skill | client별 데이터, 정책, 평가 입력 | client별 품질, 초기 적응 비용, 요청당 비용, 정책 변경 후 재적응 시간 |

## 첫 실험의 완료 기준

- **문서 질의응답** — 조직마다 적응용과 평가용 질문을 분리하고, 공유 사례 사용 전후에 같은 평가 질문으로 점수를 매긴다.
- **운영 지원** — 두 팀에서 같은 문의 유형을 처리하고 각 tool을 사용할 수 있는 조건과 없는 조건에서 단계별 실패 원인을 남긴다.
- **적응 방식 비교** — 각 방식에 Local-only, Shared-only, Shared + local을 적용한다. 같은 client 분할을 쓰고 한 가지 로컬 정책을 바꾼 뒤 목표 품질을 회복할 때까지 걸린 시간을 기록한다.

[[tech/ai/federated-llm-personalization/README|학습 경로로 돌아가기]]

## Sources

- Qiao 외 (2026), [Federated LLM Personalization: from Fine-Tuning to Non-Parametric Agent Adaptation](https://arxiv.org/abs/2612.03187).
