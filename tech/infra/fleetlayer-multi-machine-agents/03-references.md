---
date: 2026-11-29
tags: [tech]
type: tech-tool-study
status: draft
---

# Fleetlayer References

## 근거 지도

| 자료 | 용도 | 근거 수준 |
|---|---|---|
| https://fleetlayer.ai/ | 제품의 정의·아키텍처·기능·도입 대상 | dossier에 인용된 제품 설명; 이 작업에서 원문 재조회하지 않음 |
| 사용자 제공 dossier | 이 노트 모음의 직접 작성 근거 | 2차 정리 자료; 마지막 비교 행이 잘림 |
| Show HN: Fleetlayer – Framework for running many AI agents on multiple machines | 소개 맥락 | 제목만 제공됨; discussion URL·댓글 검증 없음 |

## 읽을 때 구분할 것

- **제품 설명:** outbound node 연결, 주소화, policy·approval·audit, Pages와 계정 관리.
- **분석:** 세션 운영과 권한 관리의 병목을 해소하는 infrastructure라는 해석.
- **학습 제안:** 시작하기·Deep Dive·Projects의 검증 절차. 실제 실행 결과가 아니다.

## 후속 확인 질문

- [ ] 공식 설치 방법, 요구 runtime·OS, 현재 CLI 옵션은 무엇인가?
- [ ] herdr 외 Rex·tmux의 지원 단계와 제한은 무엇인가?
- [ ] CI branch-session 매핑, 종료 세션 fallback, retry·중복 처리 보장은 무엇인가?
- [ ] Node key와 token의 회수·복구·폐기 절차는 무엇인가?
- [ ] Outside-data 표시를 수신 agent가 어떻게 처리하며 권한은 어디서 강제되는가?
- [ ] Linux network policy, scrubbing, admin cleanup의 실패 경로는 무엇인가?
- [ ] Audit의 보존·검증 절차와 control plane 장애 시 동작은 무엇인가?
- [ ] 현재 FSL-1.1-ALv2 원문의 사용 조건은 무엇인가?

설치 script, repository URL, HN discussion ID, 성능 수치 등 제공되지 않은 정보는 추정해 넣지 않았다.

## Related Notes

- [[tech/infra/fleetlayer-multi-machine-agents/README|Fleetlayer 학습 진입점]]

## Sources

- https://fleetlayer.ai/ — 제공 dossier가 분석한 제품 설명의 출처. 이 노트에서는 원문 재조회나 실행 검증을 수행하지 않았다.
- 사용자 제공 dossier — 기능, 아키텍처, 제약의 직접 근거. Show HN의 정확한 discussion URL은 제공되지 않았다.
