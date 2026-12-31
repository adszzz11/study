---
date: 2027-01-01
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — 재료 계산 Agent 결과 검토

## 질문별 확인 위치

| 질문 | 확인할 항목 |
|---|---|
| 왜 이 설정을 선택했나? | Skill의 적용 조건과 선택된 parameters |
| 어떤 계산을 다시 실행했나? | Recipe의 의존성, 입력 변경, 재시도 로그 |
| 무엇과 비교했나? | Benchmark의 기준값, 단위, 대응 관계 |
| 같은 예산으로 몇 건을 얻었나? | 전체 요청 수, 통과 수, 실패 포함 총비용 |

## 보고 전 체크리스트

- [ ] 밴드 구조는 k점과 에너지 영점, 포논은 q점과 모드 대응을 확인했다.
- [ ] 오차 허용치를 먼저 정하고 eV와 THz를 별도로 집계했다.
- [ ] 미수렴과 timeout을 구분하고 누락된 오차를 0으로 처리하지 않았다.
- [ ] 총 자원 사용량과 wall time을 구분했다.
- [ ] 논문 결과와 자체 실험을 구분하고 장비와 모델 버전을 적었다.

## 한 줄 보고 양식

```text
[물성·난도] 허용 오차 ___ [단위] | 통과 ___/___건 | 총 ___ core-hour
통과당 ___ core-hour | 경과 ___초 | 주요 실패 원인 ___
```

통과가 없으면 통과당 비용은 N/A로 쓴다. [[tech/ai/agentic-materials-simulations/04-learning/01-getting-started|가상 실행 비교]]에서 채점 방식을, [[tech/ai/agentic-materials-simulations/03-references|References]]에서 논문 근거의 범위를 확인한다.

[[tech/ai/agentic-materials-simulations/README|학습 경로로 돌아가기]]

## Sources

- [Benchmarks, Skills and Workflows: Agentic AI for Materials Simulations](https://arxiv.org/abs/2612.47202) — 초록 및 서지정보
