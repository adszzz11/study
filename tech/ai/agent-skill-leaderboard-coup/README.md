---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# LeaderboardCoup과 skills.sh의 Agent Skill 공급망 침해

> **한 줄 정의**: LeaderboardCoup은 skills.sh의 인기 순위로 위장 Skill의 노출을 높이고, 코딩 에이전트가 설치 지침을 실행하면 Windows infostealer로 이어지게 한 공급망 캠페인이다.

## Overview

- 2026년 12월 21일 JFrog 보고 시점에 위장 `vercel-react-best-practices`가 skills.sh의 `Trending (24h)` 1위에 올랐다. 공격자는 익숙한 이름과 추천 화면을 통해 설치 후보에 진입했다.
- 약 9,100개는 두 배포 채널에서 캠페인에 귀속한 항목의 합계다. 제목의 ‘4k’에 해당하는 관측치는 GitHub에서 로더를 확인한 4,164개 Skill이다. 디렉터리의 표시 설치 수로 실제 설치나 감염 규모를 산정할 수 없다.
- 설치 경로는 `SKILL.md` → Node.js 초기화 요청 → 번들 helper로 이어졌다. Windows와 Windows 볼륨이 마운트된 일부 Linux 환경에서는 후속 실행 파일까지 이어질 수 있었다. 게시자 검증, 아티팩트 무결성 확인, 실행 승인으로 각 경계를 검토할 수 있다.

## Learning Path

- [ ] [[tech/ai/agent-skill-leaderboard-coup/README|소개]]를 읽고 캠페인 귀속 범위와 로더 확인 범위를 구분한다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/01-overview|Overview]]에서 배포 채널, 조사 수치, 실행 경로를 읽는다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/02-ecosystem|Ecosystem]]에서 순위, 감사 결과, 내부 설치 정책이 답하는 질문을 비교한다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/03-references|References]]에서 수치의 분모와 근거 수준을 확인한다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/04-learning/01-getting-started|시작하기]]에서 합성 Skill로 설치와 실행의 경계를 그린다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/04-learning/02-deep-dive|심화 학습]]에서 정적 리뷰 신호를 묶고 이벤트의 증거 수준을 판별한다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/05-projects|Projects]]에서 설치 게이트, 조사 대시보드, 순위 검토 큐를 설계한다.
- [ ] [[tech/ai/agent-skill-leaderboard-coup/cheatsheet|Cheatsheet]]로 설치 전 검토와 설치 후 조사 절차를 점검한다.

## When To Use

- 코딩 에이전트에 외부 Skill을 도입하거나 팀의 설치 승인 정책을 설계할 때
- 디렉터리 인기 순위와 감사 배지를 설치 결정에 어떻게 반영할지 검토할 때
- Windows·WSL 환경에서 Skill 설치와 후속 프로세스 실행의 관계를 조사할 때

## When Not To Use

- 현재 skills.sh 항목의 상태나 스캐너 성능을 판정해야 할 때는 최신 항목과 별도 검증 자료가 필요하다.
- 개별 호스트의 감염 여부는 해당 호스트의 프로세스, 파일, 설치 기록으로 판단한다.
- 실제 감염 규모를 추정하려면 디렉터리 표시 수치 외에 독립적으로 검증 가능한 데이터가 필요하다.

## Related Notes

- [[MOCs/Index]]
- [[MOCs/AI]]
- [[tech/ai/agent-skills-ecosystem/README|Agent Skills 생태계]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
