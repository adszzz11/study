---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive

## diff와 runtime 관찰

커밋 객체가 있는 `openai/skills` checkout에서 변경 파일과 공백 오류를 확인한다.

```bash
git show 49f948faa9258a0c61caceaf225e179651397431 -- skills/.system/skill-installer/SKILL.md
git diff --check 49f948faa9258a0c61caceaf225e179651397431^ 49f948faa9258a0c61caceaf225e179651397431
```

`git diff --check`는 diff의 공백 오류 등을 검사한다. 사용자 응답과 다음 턴의 skill 사용은 [[tech/devtools/codex-skill-installer-guidance/04-learning/01-getting-started|두 턴 실습]]에서 관찰한다.

## 설치 성공 후 결과 해석

| 턴 1 안내 | 턴 2 관찰 | 확인할 항목 |
| --- | --- | --- |
| 다음 턴부터 사용 가능 | 사용 기록 확인 | 관찰한 환경에서 안내와 동작이 일치한다. |
| 재시작 요구 또는 시점 누락 | 사용 기록 확인 | 실제로 로드한 installer 사본과 모델 응답을 확인한다. |
| 다음 턴부터 사용 가능 | skill을 발견하지 못함 | 설치 위치와 catalog 발견 경로를 확인한다. |
| 다음 턴부터 사용 가능 | skill은 보이나 사용 기록 없음 | 명시 호출이나 작업 요청이 skill의 조건과 맞는지 확인한다. |

관찰 결과에는 Codex 버전과 installer 사본을 함께 기록한다. 설치·발견·사용 중 어느 단계까지 직접 확인했는지 적으면 같은 결과를 다시 점검할 수 있다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
