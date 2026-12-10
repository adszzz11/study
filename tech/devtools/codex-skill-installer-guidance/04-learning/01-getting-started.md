---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 설치와 첫 사용을 두 턴으로 관찰하기

1. Codex와 Skill Installer를 사용할 수 있는 실습 환경을 준비한다. 현재 설치되지 않았으며 쉽게 관찰할 수 있는 출력 형식을 가진 skill을 고른다.
2. 첫 사용자 턴에서 그 skill의 설치를 요청한다. 설치 성공 여부와 실제 응답을 기록한다. 성공한 경우 다음 사용자 턴부터 쓸 수 있다고 안내하는지, 재시작을 요구하는지 확인한다.
3. 같은 대화에서 다음 사용자 메시지를 보낸다. skill 이름을 명시하고 그 skill에 정의된 출력 형식이나 작업 절차를 쓰는 과제를 요청한다.
4. 사용 환경에서 제공하는 skill 호출 또는 `SKILL.md` 로딩 기록을 확인한다. 출력만 관찰했다면 형식 일치 여부를 기록하고 실제 사용 여부는 미확인으로 둔다.

```text
Codex 버전 / installer 사본:
설치한 skill:
턴 1 설치 결과:
턴 1 안내:
턴 2 요청:
턴 2 사용 근거:
```

설치에 실패했다면 해당 실행은 설치 실패로 기록한다. 안내와 다음 턴의 사용 여부는 설치가 성공한 실행에서 평가한다.

[[tech/devtools/codex-skill-installer-guidance/README|학습 경로로 돌아가기]]

## Sources

- 설치 후 안내와 턴 사이 갱신의 근거. [openai/skills 커밋 `49f948f` · Update skill installer post-install guidance (#507)](https://github.com/openai/skills/commit/49f948faa9258a0c61caceaf225e179651397431)
