---
date: 2026-12-11
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

| 프로젝트 | 산출물 | 완료 기준 |
|---|---|---|
| 중단 가능한 문서 인덱싱 workflow | 연습 저장소의 폴더별 요약과 중단·재개 기록 | 완료 agent가 재실행되지 않았음을 확인한다. 중단 단계의 출력과 재개 후 diff를 대조한다. |
| Enterprise 업데이트 승인 비교표 | Bash, WebFetch, hook 출처별 관찰 표와 로그인 점검 기록 | 테스트 계정의 로그인 성공 여부와 예상·실제 승인 결과를 비교한다. 차이가 나는 행에 적용 규칙의 출처를 남긴다. |
| Provider별 모델 확인표 | 선택 모델, 요청 모델, 리전, context window, 비용 기록 | 각 테스트 요청을 모델 선택 결과와 대조한다. Gateway가 있으면 재개 전후 모델 ID를 기록한다. |
| Self-hosted runner 업데이트 검증 | 등록·probe·종료·push 타임라인과 테스트 원격 브랜치의 commit ID | 등록 지연과 느린 push 중에도 설정한 유예 안에서 runner 상태를 판별하고 push 결과를 확인한다. 새 세션 디스크와 Git wrapper 호환성을 점검한다. |

## 결과 기록 양식

```text
Claude Code 버전 / 클라이언트 / provider:
재현 조건:
예상 결과:
실제 결과와 근거(로그, 파일 diff, commit ID):
후속 확인 항목:
```

실행 순서는 [[tech/devtools/claude-code-release-analysis/04-learning/01-getting-started|시작하기]]와 [[tech/devtools/claude-code-release-analysis/04-learning/02-deep-dive|심화 실습]]을 참고한다.

[[tech/devtools/claude-code-release-analysis/README|Claude Code v2.1.345 릴리스 분석]]

## Sources

- [Claude Code v2.1.345 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.345)
