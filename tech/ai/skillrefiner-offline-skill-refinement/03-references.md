---
date: 2026-12-17
tags: [tech]
type: tech-tool-study
status: draft
---

# SkillRefiner References

## 읽는 순서

1. arXiv의 abstract에서 기존 trace와 outcome을 입력으로 삼는 이유, summarization → clustering → targeted edits 흐름을 확인한다.
2. DOI로 같은 논문의 서지 정보를 찾는다. arXiv 페이지와 DOI는 동일 논문을 가리킨다.
3. 본문을 읽을 때는 평가 표의 과제별 변화량과 baseline별 token 분모·분자, 방법 섹션의 clustering과 evidence check 구현을 확인한다.

## 초록에서 인용할 수 있는 범위

| 항목 | 제공된 초록 자료의 내용 |
|---|---|
| 평가 설정 | Spreadsheet manipulation, mathematical reasoning, production pull-request review |
| 초기 지침 | LLM-authored skill과 human-authored skill의 개선을 저자가 보고 |
| 비용 | 경쟁 refinement 방법 대비 1.4–42배의 refinement token 절감 배율을 저자가 보고 |
| 추가 확인 | 설정별 성능 수치, token 집계 범위, 개별 baseline, clustering 알고리즘, evidence check 구현 |

이 노트는 제공된 dossier의 초록 요약을 바탕으로 작성했다. 학습 노트의 예제와 평가 절차는 원리를 연습하기 위한 별도 설계다.

- [[tech/ai/skillrefiner-offline-skill-refinement/README|SkillRefiner 학습 경로]]

## Sources

- [SkillRefiner: Offline Skill Refinement from Historical Agent Traces — arXiv](https://arxiv.org/abs/2612.22969)
- [arXiv DOI](https://doi.org/10.48550/arXiv.2612.22969)
