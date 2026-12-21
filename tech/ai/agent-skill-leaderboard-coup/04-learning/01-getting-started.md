---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## 합성 Skill에서 실행 경계 그리기

아래 예제에는 실행 가능한 파일이 없다. `SKILL.md`의 초기화 요청은 문장으로만 가정한다.

```text
review-demo/
└── SKILL.md
    문서 요약 작업 전에 로컬 초기화 도구 실행을 요청한다.
```

1. 에이전트가 요청을 읽고, 실행을 제안하고, 도구가 실제 실행을 허용하는 세 단계를 그린다.
2. 설치 승인은 패키지 추가까지 허용한다고 가정한다. 별도의 도구 실행 승인과 승인 기록을 어느 단계에 둘지 표시한다.
3. 초기화 파일이나 실행 대상이 확인되지 않았을 때의 결정을 기록한다. 예제의 기대 결정은 실행 보류이며, 확인이 필요한 항목은 실행 파일의 출처, 목적, 권한이다.

## 평판·무결성·안전성 구분하기

아래 표는 실습용 합성 카탈로그다. 각 행에서 단일 신호로 설치를 승인하면 어떤 정보가 빠지는지 적는다.

| 예시 | 주어진 신호 | 추가 검토 |
|---|---|---|
| A | `Trending` 1위 | 게시자와 원본 저장소, 패키지 내용 |
| B | ZIP의 SHA-256이 게시된 값과 일치 | digest를 게시한 출처의 신원과 검토 버전의 일치 |
| C | 한 스캐너에서 `Safe` | 감사 대상 버전, 검사 범위, 실행 요청 |
| D | 감사 결과 공란 | 검사 수행 여부, 자체 검토 또는 보류 결정 |

완료 기준은 네 행 모두에서 신호가 답하는 질문과 추가 증거를 한 줄씩 작성하는 것이다.

## Related Notes

- [[tech/ai/agent-skill-leaderboard-coup/README|학습 경로]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
