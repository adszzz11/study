---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

`skills/.system/skill-installer/SKILL.md`의 30행에서 설치 후 사용자에게 전달할 지시문 한 줄을 교체했다.

```diff
-After installing a skill, tell the user: "Restart Codex to pick up new skills."
+After installing a skill, tell the user it will be available on their next turn.
```

## Why

커밋 설명에 따르면 Codex runtime은 턴 사이에 skill catalog를 갱신한다. 이전 지시문은 이 동작보다 먼저 작성돼 설치가 성공해도 불필요한 재시작을 안내했다.

## 핵심 특징

| 구성 요소 | 역할과 확인 근거 |
| --- | --- |
| Installer의 `SKILL.md` | 설치 완료 후 모델이 안내할 사용 가능 시점을 지정한다. diff에 1줄 추가와 1줄 삭제가 있다. |
| Codex runtime의 skill catalog | 커밋 설명에 따르면 턴 사이에 갱신된다. |
| `git diff --check` | 커밋에 기록된 공백 오류 검사다. 지시문만 수정해 실행 테스트를 생략했다. |

```text
설치 턴: skill 설치 완료 → 모델이 다음 사용자 턴부터 사용 가능하다고 안내
턴 사이: Codex가 skill catalog 갱신
다음 사용자 턴: 설치한 skill을 활용할 작업 요청
```

이전 지시문은 답변에 쓸 영문 문장을 직접 지정했다. 새 지시문은 시점을 전달하라고 하므로 사용자의 언어에 맞춰 표현할 수 있다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
