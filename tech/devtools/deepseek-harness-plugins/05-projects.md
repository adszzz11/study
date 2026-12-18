---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects — 운영 실습 과제

[[tech/devtools/deepseek-harness-plugins/README|학습 경로]]

| 프로젝트 | 적용 방식 | 평가 기준 |
| --- | --- | --- |
| 병렬 코드 변경 검토 | 코드 변경, 테스트 검토, 문서 영향 조사를 각각 맡긴다. Board에서 작업과 파일 범위를 기록하고 sidebar의 질문에 응답한다. 제시된 커밋에는 줄 단위로 피드백한다. | 질문 도착부터 응답 대상 발견까지 걸린 시간, 리뷰 지적 반영 건수, 세션 간 수정 범위가 겹친 파일 수 |
| 장기 장애 조사 인계 | Sidecar에서 조사 목표와 문제를 읽은 뒤 재현 조건, 검증한 가설, 다음 점검이 brief에 반영됐는지 확인하고 새 세션으로 인계한다. | 같은 조사 단계의 반복 횟수, 누락된 결정 수, 인계 후 첫 검증까지 걸린 시간 |
| 반복 검증 절차 운영 | 정적 검사와 테스트를 YAML workflow로 묶는다. 별도 작업이 갱신하는 로컬 완료 상태를 scheduled script로 확인한다. | 재실행 시 단계 순서와 결과 기록의 일관성, 실패 단계 식별 여부, 완료부터 감지까지의 지연 |

비교할 때는 같은 범위의 작업을 기존 방식으로 한 번 수행해 기준값을 기록한다. 적용 후 팀 리뷰가 필요한 코드 변경은 기존 PR에서 승인과 검토 이력을 남긴다.

## Sources

- `@lukstei/dsh-plugins` User Guide · <https://lukstei.com/dsh-plugins/>
