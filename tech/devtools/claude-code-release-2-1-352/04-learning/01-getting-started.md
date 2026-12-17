---
date: 2026-12-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

`claude --version`으로 v2.1.352를 확인한다. 코멘트를 게시할 수 있는 테스트 PR 두 개와 MCP 테스트 계정을 준비한다.

## Branch별 리뷰 귀속 확인

1. 테스트 repository에서 `base`를 기준으로 `feature-a`를 만들고, `feature-a`에서 `feature-b`를 만든다.
2. 각 feature branch에 다른 파일로 작은 오류를 하나씩 추가한다. 예를 들어 빈 목록의 개수를 1로 반환하는 오류와 합계에서 마지막 항목을 누락하는 오류를 넣고, 커밋과 파일 경로를 기록한다.
3. `feature-a → base`, `feature-b → feature-a`를 대상으로 각각 PR을 연다.
4. `feature-b`에서 Claude Code를 열고 아래 첫 명령을 입력한다. 발견한 문제의 branch 그룹이 커밋과 일치하는지 확인한다.
5. 테스트 PR에 게시할 때 두 번째 명령을 사용한다. 각 코멘트가 대응하는 PR에 있는지 확인한다.

```text
/code-review --stack
/code-review --stack --comment
```

## MCP 인자별 정책 확인

테스트 프로젝트의 `.claude/settings.local.json`에 다음과 같이 설정한다. 기존 settings가 있으면 이 규칙을 해당 배열에 추가한다.

```json
{
  "permissions": {
    "deny": ["mcp__github__create_pull_request(repo:acme*)"]
  }
}
```

- 실제 연결된 tool의 이름이 예시와 일치하는지 확인한다. 테스트 계정이 접근 가능한 두 repository에서 `repo` 값으로 `acme-sandbox`와 `demo-sandbox`를 사용해 호출해 본다.
- 첫 번째 값에 대해 호출이 차단되는지 확인한다. 두 번째 값에는 이 규칙이 적용되지 않으며, 결과는 나머지 권한 설정에 따른다.
- 같은 규칙을 `deny`에서 제거해 `ask`에 넣고 같은 두 호출을 비교한다. 일치하는 호출에서 승인 요청을 확인한 뒤 실제 PR 생성이 필요 없으면 거절한다. 테스트 결과에 적용된 규칙, 인자, 차단 또는 프롬프트 여부를 기록한다.

[[tech/devtools/claude-code-release-2-1-352/04-learning/02-deep-dive|심화 실습]] · [[tech/devtools/claude-code-release-2-1-352/README|릴리스 분석]]

## Sources

- [Anthropic · Claude Code v2.1.352 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.352)
