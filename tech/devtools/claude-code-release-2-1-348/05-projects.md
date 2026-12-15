---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# 적용 프로젝트

| 프로젝트 | 범위 | 완료 기준 |
|---|---|---|
| `claude -p` 배치 실행 검증 | 격리된 사용자 환경에서 손상된 `~/.claude.json`의 백업 복원, managed hook 경고, Claude 플랜에서 Console API key로 전환되기 전 중단을 각각 확인한다. | 응답·`stderr`·종료 코드를 별도로 남긴다. 복구 옵션 사용 시 최신 정상 백업이 복원되고, managed hook 실패 중 계속 실행한 경우 경고가 기록된다. 계정 전환은 승인된 별도 실행에서만 플래그를 적용해 확인한다. |
| Self-hosted runner 업데이트 | 운영 환경을 대표하는 filter, partial clone, wrapper, server-managed settings 조합을 테스트한다. | 대표 작업의 diff, clone 및 fetch 준비, nested model access 의존성, runner 메트릭 결과를 남긴다. 호환성 제약으로 실행할 수 없는 작업에는 적용 보류 범위를 기록한다. |
| 세션 복구 확인 | 터미널과 사용하는 원격 환경에서 `/compact` 직후 재개, 코드 rewind, 백그라운드 작업 중지를 확인한다. | Rewind 직후와 원격 재접속 후의 파일 내용이 기대 버전과 일치하고 중지한 작업이 다시 시작되지 않는다. |
| MCP·gateway 릴리스 검증 | HTTP MCP 연결 단절과 form 상태, gateway의 beta header `403` 및 auto mode의 `400`·`422`를 확인한다. | 도구 목록과 form 결과를 저장하고, 모델별 최종 응답과 프롬프트당 요청 횟수를 이전 버전 기록과 비교한다. |

## 결과 기록 예시

```text
버전 / 실행 환경:
시나리오 / 입력 조건:
기대 결과:
관찰 결과 / 측정값:
배포 판단 / 보류 사유:
```

관찰 절차는 [[tech/devtools/claude-code-release-2-1-348/04-learning/01-getting-started|시작하기]]와 [[tech/devtools/claude-code-release-2-1-348/04-learning/02-deep-dive|심화 실습]]을 따른다.

## Sources

- [Claude Code v2.1.348 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.348)
