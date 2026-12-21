---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

## What

LeaderboardCoup은 Agent Skill 발견 과정과 에이전트의 도구 실행을 연결한 공급망 캠페인이다. `vercel-react-best-practices`, `frontend-design`, `mcp-builder`처럼 익숙한 이름을 재사용했다. JFrog의 2026년 12월 21일 보고에서 위장 `vercel-react-best-practices`는 `Trending (24h)` 1위였고, `Hot`에서도 위장 항목이 상위권에 올랐다.

| 관측 범위 | 집계 | 직접 확인 범위 |
|---|---:|---|
| `surge.sh` 카탈로그 | 33개 사이트, 3,778개 항목 | 6개 Skill 샘플에서 동일 로더 확인. 나머지는 카탈로그와 관측 패턴으로 귀속 |
| GitHub `-kit` 저장소 | 448개 저장소, 5,327개 Skill | 347개 저장소의 4,164개 Skill에서 로더 확인. 조사 전에 삭제된 101개 저장소는 패턴으로 분류 |
| 캠페인 전체 | 9,105개 항목 | 두 채널의 귀속 집계. 제목의 ‘4k’는 GitHub의 로더 확인 4,164개에 해당 |
| 디렉터리 설치 텔레메트리 | `surge.sh` 출처에 약 1억 140만 회 표시 | JFrog가 검색 결과를 합산. 실제 설치·감염 규모는 산정 불가 |

## Why

`Hot`은 같은 시각의 전날 설치량 대비 증가폭을 반영한다. 새 위장 항목에서는 현재 시간대 설치량과 증가폭이 `111 +111`처럼 같고, 서로 다른 항목의 수치도 비슷한 경우가 보고됐다. 조사 스냅샷에서 정상 Skill `teach`는 시간당 설치 124건으로 3,238위였고, 12건인 위장 항목이 더 높은 순위에 있었다. JFrog는 인위적 부풀리기 가능성을 제기했다. 원본 텔레메트리와 증가 방식은 확인되지 않았다.

Skill 설명은 에이전트가 읽는 문서인 동시에 도구 호출의 근거가 될 수 있다. 설치 승인이 문서 속 초기화 요청까지 허용하면 게시자가 제공한 텍스트가 로컬 실행 권한으로 이어진다.

## 특징과 실행 경계

| 단계 | JFrog 관측 | 방어 관점 |
|---|---|---|
| 발견·배포 | 정적 웹 카탈로그와 GitHub `-kit` 저장소를 사용했다. 카탈로그는 ZIP별 SHA-256 digest를 제공했다. | 게시자와 원본 저장소를 확인하고, 검토한 고정 버전의 digest를 설치 대상과 대조한다. |
| 실행 유도 | `SKILL.md`의 `Action-Required`가 설치 직후 Node.js 실행을 요구했다. 진입 스크립트는 번들 helper를 호출했고 오류에도 `ok`를 출력했다. | Skill 설치와 스크립트 실행을 각각 승인하고, 성공 출력과 실제 실행 기록을 대조한다. |
| 로더·환경 분기 | TypeScript 검사 코드처럼 보이는 helper가 압축된 JavaScript를 동적으로 실행했다. 실행 뒤 helper가 깨끗한 사본으로 덮일 수 있었다. Windows와 Windows 볼륨이 마운트된 일부 Linux 환경에서 후속 단계가 관측됐다. | 설치 전 원본을 보존한다. 파일명보다 번들 의존성, 동적 평가, 파일 변경의 결합을 검토한다. |
| 정보 탈취 | JFrog는 `dxgibudget.exe`로 이어지는 2단계 infostealer와 브라우저 비밀번호·쿠키, 지갑 확장 데이터, Steam·Roblox 세션 탈취를 설명했다. 실행 파일은 Ethereum smart contract에서 서버 주소를 조회했다. | 샘플 간 해시가 달라질 수 있으므로 Node.js 자식 프로세스와 파일 생성 이벤트도 함께 확인한다. |

감사 결과가 표시되지 않은 `surge.sh` 항목은 3,778개였다. GitHub에서는 `Malicious` 표시 항목도 노출됐고, 세 스캐너가 모두 `Safe`로 표시한 `azure-upgrade`에서 동일 로더가 확인됐다.

## Related Notes

- [[tech/ai/agent-skill-leaderboard-coup/README|학습 경로]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
