---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner Cheatsheet

## 기술 요약

- 입력은 배포된 agent skill, historical execution traces, observed outcomes다.
- 긴 trajectory를 요약하고 반복 행동과 failure mode를 clustering한다.
- 성공 cluster로 절차를 강화하고 실패 cluster에서 얻은 guardrail과 수정안을 supporting evidence에 대조한다.
- 저자들은 세 평가 설정에서 초기 skill 개선과 경쟁 방법 대비 1.4–42배의 refinement token 절감 배율을 보고했다.

## 작업 체크리스트

- [ ] 실행 ID로 trace, skill 버전, outcome을 연결했다.
- [ ] 요약에 행동 순서, 첫 분기점, 확인 시점이 들어 있다.
- [ ] 같은 결과라도 오류가 시작된 단계가 다르면 별도로 묶었다.
- [ ] 성공과 실패 양쪽에 등장하는 행동의 조건·시점·후속 조치를 비교했다.
- [ ] 수정안에 적용 조건, 행동, 분기, 근거 trace를 기록했다.
- [ ] 보류 trace에서 적용 조건과 예외를 확인했다.
- [ ] 별도 평가가 가능하면 과제 결과와 refinement token을 각각 기록했다.

```text
Skill edit 기록
  Trigger → 어떤 입력이나 상태에서?
  Action  → 어떤 행동을 어느 시점에?
  Branch  → 확인 결과에 따라 다음 행동은?
  Evidence → 어떤 실행이 이 수정을 뒷받침하거나 적용 범위를 좁히는가?
```

- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
