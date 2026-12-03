---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# SC2SE Cheatsheet

[[tech/ai/agentic-test-time-learning/README|학습 경로로 돌아가기]]

| 용어 | 확인할 점 |
|---|---|
| Initial ACC | 추가 교정 전의 답변을 채점한다. |
| Final ACC | 설정된 검증과 교정을 마친 답변을 채점한다. |
| Skill | 적용 조건, 수행할 점검, 예외를 solver가 읽을 수 있게 적는다. |
| Role calibration | 개별 지침과 aggregation 결과가 모두 solver에게 실행 가능한지 확인한다. |
| 14.3%p | SC2SE의 최종 평균 ACC와 최고 비교 baseline의 평균 ACC 간 차이다. |

```text
문제 ID / 순서
초기 풀이 / 최초 오류 단계 / 오류 이유 / 수정 행동
skill 버전 / 적용 조건 / 수행할 점검 / 예외 / 실행 여부
최종 풀이 / 호출 수 / 입력·출력 토큰 수
채점 전용 기록: 초기 정오 / 최종 정오 / 정답→오답 여부
```

## 실행 전후 체크리스트

- [ ] 현재 문제에는 앞선 문제까지 축적한 skill만 제공한다.
- [ ] 학습 입력에서 채점용 정답을 제외한다.
- [ ] Aggregation 전후의 적용 조건과 예외를 대조한다.
- [ ] 전이 평가에는 동결한 skill과 보류 문제를 사용한다.

## Sources

- [SC2SE 논문 초록](https://arxiv.org/abs/2612.03069)
