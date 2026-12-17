---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 적용 프로젝트

| 프로젝트 | 적용 내용 | 완료 기준 |
|---|---|---|
| Stacked PR 리뷰 시범 적용 | 겹치는 변경이 있는 두 테스트 branch를 준비하고 `/code-review --stack`의 finding을 검토한다. 테스트 PR에서 `--comment`도 비교한다. | 발견한 문제마다 유입 branch와 게시된 PR을 기록하고 일치 여부를 확인했다. |
| MCP repository별 승인 | 테스트 settings에서 MCP tool의 `repo` 값에 따라 `deny`와 `ask`를 검증한다. | 일치·불일치 인자를 각각 실행해 차단, 승인 요청, 기존 정책 적용을 관찰했다. |
| 자동화 재개 점검 | `claude -p` 응답, headless·SDK 세션 재개, 대화형 환경의 `PostToolUse`를 각각 검사한다. | 다단락 출력과 이전 지시를 확인하고, hook 시각과 명령 완료 시각을 구분해 기록했다. |
| Self-hosted runner 전환 | `WARNING` 중 `NOT delivered` 또는 `never acked`를 포착하도록 필터를 갱신한다. Wrapper가 진입하는 repository를 조사해 `cd` 또는 시작 시 `--add-dir`을 적용한다. | 두 새 로그 문구에 대한 알림과 지정 경로에서의 작업 실행을 테스트 runner에서 확인했다. |
| 프록시와 gateway 점검 | 테스트 프록시에서 `/v1/messages`와 그 하위 경로가 모두 통과하는지 확인한다. Gateway 환경에서는 모델 별칭과 실제 선택된 모델 ID를 기록한다. | 기본·하위 경로가 허용되고, 지원 모델과 fallback 결과를 재현할 수 있다. |

결과에는 CLI 버전, provider, 설정 범위, 예상 동작, 실제 동작을 남긴다. 공유할 로그에서는 계정 정보와 토큰을 제거한다.

[[tech/devtools/claude-code-release-2-1-352/04-learning/01-getting-started|시작하기]] · [[tech/devtools/claude-code-release-2-1-352/04-learning/02-deep-dive|심화 실습]] · [[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
