---
date: 2026-12-27
tags: [tech]
type: tech-tool-study
status: draft
---

# 출처와 확인 범위

## Reddit 경고를 읽는 법

제공된 제목은 “Using Opus 5.6? Check your projects/skills with another provider immediately”다. 아래 구분은 제공된 자료의 범위를 따른다.

| 주장 | 근거 상태 | 추가로 필요한 자료 |
|---|---|---|
| Opus 5.6 사용자에게 기존 프로젝트와 Skills의 즉시 재검토를 권고했다 | 제공된 제목에서 확인 | 구체적인 점검 범위는 본문 필요 |
| 다른 Provider를 쓰라고 권했다 | 제공된 제목에서 확인 | 선정 이유와 비교 방법은 미상 |
| 해당 버전의 출시와 공식 사양 | 자료에 없음 | 공식 발표와 정확한 모델 ID |
| 특정 오류나 피해가 발생했다 | 본문·댓글 미제공 | 원본 입력, 변경 전후 파일, 실행 기록 |
| 이전 버전보다 성능이 낮아졌다 | 비교 자료 없음 | 동일 조건의 반복 평가와 실패율 |
| Anthropic이 원인을 인정하거나 대응했다 | 공식 입장 미확인 | 해당 문제를 명시한 공식 공지 |
| 커뮤니티에서 재현했다 | 독립 재현 자료 없음 | 다른 사용자의 환경과 재현 절차 |

## 근거를 보강하는 순서

1. [Reddit 원문](https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/)에서 작성자의 관찰과 원인 추정을 분리한다. 삭제된 내용은 추측으로 채우지 않는다.
2. [Anthropic News](https://www.anthropic.com/news)와 [서비스 상태 기록](https://status.claude.com/)에서 모델명과 시점을 대조한다. 가용성 기록만으로 생성 품질을 판단할 수 없다.
3. 같은 정책과 입력을 고정하고 모델 ID, 도구 권한, 세션 문맥, 실행 횟수를 기록한다. 실패 사례뿐 아니라 전체 시도 수와 성공 사례도 남긴다.
4. 특정 diff에서 승인 누락을 발견했다면 우선 그 변경에 한정해 보고한다. 모델 전체의 성능 저하를 주장하려면 별도의 비교 평가가 필요하다.

## 실습 참고 문서

[Agent Skills 명세](https://agentskills.io/specification)는 Skill 구조, [Git diff](https://git-scm.com/docs/git-diff)는 비교 범위, [unittest](https://docs.python.org/3/library/unittest.html)는 테스트 작성법을 확인하는 자료다. 뒤의 배포 정책과 L0–L5 분류는 학습용 예시다.

[[tech/ai/cross-provider-ai-audit/README|학습 경로로 돌아가기]]

## Sources

- https://www.reddit.com/r/claude/comments/1ytw0ew/warning_if_you_have_been_using_opus_56_check_your/
- https://www.anthropic.com/news
- https://status.claude.com/
- https://agentskills.io/specification
- https://git-scm.com/docs/git-diff
- https://docs.python.org/3/library/unittest.html
