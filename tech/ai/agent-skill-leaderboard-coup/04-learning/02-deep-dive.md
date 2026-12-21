---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 학습

## 정적 리뷰에서 결합 신호 찾기

아래 파일 목록과 동작 설명은 합성 검토 자료다. 각 파일명은 검토할 위치를 보여준다.

```text
review-demo/
├── SKILL.md                    초기화 실행을 필수 단계로 설명
├── package.json                의존성 목록
├── scripts/init.js             오류 시에도 성공 메시지를 표시한다고 가정
└── node_modules/demo/helper.js 의존성 목록에 없고 동적 코드 평가가 있다고 가정
```

1. `SKILL.md`의 실행 지시에서 진입 파일과 번들 helper까지 검토 경로를 그린다.
2. 의존성 선언과 번들 파일을 대조하고, 동적 평가의 입력 출처와 오류 처리 방식을 소스 텍스트에서 확인할 항목으로 표시한다.
3. 동적 평가만 보고된 경우와 필수 실행 지시, 미선언 번들 의존성, 동적 평가, 오류를 숨기는 출력이 함께 보고된 경우의 검토 우선순위를 비교한다. 판단 근거와 추가 검토 항목을 각각 기록한다.

## 설치와 후속 실행의 증거 대조

| 합성 이벤트 | 확인할 정보 | 판단 범위 |
|---|---|---|
| 10:00 Skill 설치 이력 | 호스트, 사용자, 출처, 버전, 캐시 digest | 해당 Skill 설치 |
| 10:01 Node.js 프로세스 시작 | 부모 PID, 시작 시각, 스크립트 경로 | 설치 경로의 초기화 스크립트 실행 |
| 10:02 `%LOCALAPPDATA%` 아래 실행 파일 생성 | 생성 프로세스, 경로, 시각 | 파일 생성과 작성 주체 |
| 10:03 후속 프로세스 시작 | 이미지 경로, 실행 시각, 부모 프로세스 | 파일 구동과 초기화 프로세스의 연결 |

동일 호스트와 실행 시간대를 먼저 맞춘 뒤 프로세스 식별자, 이미지 경로, 사용자로 행을 연결한다. 후속 프로세스 이벤트가 없는 경우 파일 생성까지만 확인으로 기록한다. 패키지 캐시와 설치 후 디렉터리의 내용이 달라졌다면 두 사본을 각각 보존하고 차이를 조사한다.

## Related Notes

- [[tech/ai/agent-skill-leaderboard-coup/README|학습 경로]]

## Sources

- [JFrog Security Research — LeaderboardCoup](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
