---
date: 2026-12-09
tags: [tech]
type: tech-tool-study
status: draft
---

# UPO Cheatsheet

[[tech/ai/unlabeled-prompt-optimization/README|학습 경로로 돌아가기]]

```text
unlabeled inputs → execution trajectories → behavior patterns
→ pattern-level feedback → prompt or skill revision → held-out comparison
```

## 패턴 검토 양식

```yaml
pattern: id_missing_lookup_attempt
observed_behavior: 필수 ID가 비어 있는데 조회를 호출함
examples: [dev-03, dev-08]
boundary_example: dev-10  # 이전 메시지에서 ID를 이미 확인함
condition: 필수 ID를 현재 입력과 대화 문맥에서 확정할 수 없음
expected_behavior: 조회를 호출하기 전에 사용자에게 ID를 묻는다
regression_check: ID가 명확하면 조회를 바로 호출한다
```

## 실행 체크리스트

- [ ] 입력 유형, tool 이름과 호출 순서, 반환 상태, 최종 응답을 기록했다.
- [ ] 대표 사례와 경계 사례에 같은 수정 규칙을 적용할 수 있다.
- [ ] 피드백에 적용 조건과 확인 가능한 다음 행동이 들어 있다.
- [ ] 수정에 쓰지 않은 입력으로 대상 실패율과 정상 경로 회귀를 비교했다.
- [ ] Review unit 수, 검토 시간, clustering·재실행 비용을 각각 기록했다.

## Sources

- 논문 초록 <https://arxiv.org/abs/2612.06387>
