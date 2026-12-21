---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 1차 자료

Yair Benamou와 David Cohen이 2026년 12월 21일 발표한 JFrog Security Research 보고서는 배포 채널, 리더보드 스냅샷, Skill 로더, 감사 표시 집계의 출처다. 이 연구 노트의 사건 수치는 해당 보고를 요약한 dossier를 따른다.

| 확인할 주장 | 근거로 읽을 내용 |
|---|---|
| 위장 Skill의 상위 노출 | `Trending (24h)`와 `Hot`의 조사 시점 스냅샷 |
| 9,105개 캠페인 귀속과 4,164개 로더 확인 | 두 배포 채널의 집계 및 샘플 확인 범위 |
| 약 1억 140만 회 표시 | `surge.sh` 출처 디렉터리 검색 결과를 합산한 수치 |
| 설치량 부풀리기 가능성 | 비슷한 수치가 반복된 패턴에 대한 연구진의 해석. 원본 텔레메트리와 증가 방식은 미확인 |
| 감사 결과의 차이 | 관측 시점과 전체 후보군이라는 분모. 로더 확인 집단의 스캐너별 교차 집계는 미공개 |

## 읽는 순서

1. 배포 채널별 집계에서 샘플 확인과 패턴 귀속을 구분한다.
2. 순위 스냅샷과 표시 설치 수에서 각각 알 수 있는 범위를 기록한다.
3. 설치 문서부터 후속 프로세스까지 관측된 경로를 읽고 팀이 확보할 수 있는 증거에 대응시킨다.

## Related Notes

- [[tech/ai/agent-skill-leaderboard-coup/README|학습 경로]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
