---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

## 발견 신호와 설치 통제 비교

| 접근 | 판단에 쓰는 신호 | 사례에 적용할 때 확인할 범위 |
|---|---|---|
| skills.sh `Hot`·`Trending` | 설치량과 최근 증가세 | 탐색 후보를 찾는다. 게시자 신원과 코드 동작은 별도 확인이 필요하다. |
| Gen Agent Trust Hub·Socket·Snyk | 디렉터리에 표시되는 Skill별 감사 결과 | 검사 결과가 있는 항목에서 리뷰의 우선순위를 잡는다. 감사 공백과 위험 판정 후 노출 여부도 확인한다. |
| JFrog Skill Scanner·Xray | Skill 내용과 실행 지침 탐지, 정책 기반 차단 | JFrog는 최초 `security-audit` 샘플의 필수 실행 지시, 동적 평가, 성공 출력 위장을 탐지했다고 보고했다. 공개 자료의 근거는 공급업체 사례 보고다. |
| 승인된 게시자·고정 아티팩트·실행 승인 | 게시자 식별자, 검토 버전·digest, 개별 실행 요청 | 배포 채널에 관계없이 승인한 패키지와 설치 대상을 맞추고, 문서에서 유도한 실행은 별도 승인으로 다룬다. |

## 감사 표시 집계

| 스캐너 | GitHub 후보 5,327개 중 `Malicious`로 표시 |
|---|---:|
| Gen Agent Trust Hub | 3 |
| Socket | 511 |
| Snyk | 1,722 |

집계는 하루 동안 관측된 전체 GitHub 후보군 기준이다. 스캐너별 표시 건수는 같은 항목에서 중복될 수 있다. 로더를 확인한 4,164개 Skill만의 교차 집계가 공개되지 않아 이 표로 스캐너별 탐지율을 계산할 수 없다. 조사에서 `Malicious` 표시와 실제 디렉터리 노출이 공존했다. 검사를 설치 정책에 연결할 때는 탐지 결과가 노출 또는 실행 제한으로 이어지는지 확인한다.

## Related Notes

- [[tech/ai/agent-skill-leaderboard-coup/README|학습 경로]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
