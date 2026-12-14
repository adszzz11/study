---
date: 2026-12-15
tags: [tech]
type: tech-tool-study
status: draft
---

# Deep Dive · 실행 환경 검증

[[tech/devtools/claude-code-release-analysis/README|릴리스 분석]]

## 대화형과 무인 실행의 권한

테스트 저장소에 `sample.txt`를 두고 아래 읽기 전용 명령을 Claude Code의 Bash 도구로 각각 요청한다. 직접 터미널에서 실행하면 Claude Code의 승인 동작을 관찰할 수 없으므로 같은 설정으로 각 클라이언트를 실행하고 승인 프롬프트, 종료 상태, 출력을 기록한다.

```bash
sed -n '1p' sample.txt
printf '%s\n' sample.txt | xargs sed -n '1p'
printf '%s\n' "$PWD"
```

- `Bash(sed *)` 같은 기존 allow rule로 직접 호출과 `xargs` 경유 호출을 비교한다. `xargs`가 실행하는 명령에는 해당 rule이 적용되지 않아 대화형에서는 승인을 요청하고 `claude -p`에서는 거부된다.
- Agent SDK와 GitHub Actions에서는 `$PWD`처럼 shell 구문을 쓰는 읽기 전용 명령에도 앱 권한 또는 Bash allow rule이 필요하다. 팀에서 실제로 허용한 설정으로 결과를 확인한다.

## 세션과 파일 복원

1. VS Code 테스트 파일에서 편집한 뒤 저장을 보류한다. 해당 파일을 @-mention해 모델이 버퍼 변경을 참조하는지 본다.
2. 테스트 메시지로 subagent를 시작하고 그 메시지를 제거하는 `/rewind`를 수행한다. 대화가 지정한 시점으로 돌아왔는지, 해당 subagent가 종료됐는지, 메시지 전의 저장되지 않은 편집이 남는지 각각 확인한다.
3. `/compact` 직후 다른 작업을 요청하고 그 요청이 처리되는지 본다. `--rewind-files`를 쓰는 자동화는 사용 가능한 백업이 없어 복원 파일이 0개일 때 종료 코드 `1`을 처리한다.

## MCP skill·tool·task

| 실습 | 관찰할 결과 |
|---|---|
| 관리되는 Bedrock·Vertex·Foundry 등에서 `disableDirectMcpSkills=false` 설정 후 MCP skill 제공 | 대화형 클라이언트에서 skill 로딩을 확인한다. `claude -p`는 이 베타의 지원 범위 밖이다. |
| 테스트 HTTP 서버에서 도구 목록 변경 | 세션에서 갱신된 도구가 보이는지 확인한다. 초기 목록의 잘림이나 로딩 중 변경이 세션 전체에 영향을 주던 문제가 수정됐다. |
| Fork와 VS Code·Claude Desktop subagent에서 장시간 tool call 실행 | 요청이 종료될 때까지 결과를 관찰한다. `CLAUDE_CODE_DISABLE_MCP_TASKS=1`로 다시 시작하고 MCP tasks가 꺼졌는지 확인한다. |

## 기업 환경 호환성

- `CLAUDE_CONFIG_DIR` 사용 시 `~/.claude` 지침이 자동으로 로딩되지 않는다. 전역 지침이 필요하면 별도 config의 `CLAUDE.md`에 아래 참조를 추가하고, 그 디렉터리의 `rules`를 `~/.claude/rules`에 연결한다.

  ```markdown
  @~/.claude/CLAUDE.md
  ```

- TLS는 CA로 표시되지 않았거나 다른 용도로 제한된 신뢰 root·intermediate 인증서를 거부한다. Staging에서 현재 체인을 확인하고, 해당 시 인증서를 재발급해 이전 사본을 교체한다.
- Custom base URL, gateway, Bedrock·Vertex·Foundry에서는 첫 응답 대기 한도가 5분이다. 원인 불명의 `400`에 대한 복구가 일어난 세션은 한 번 재시도한 뒤 선택적 API 기능을 끄며 `/clear`로 해당 상태를 초기화할 수 있다.

## Sources

- [Claude Code v2.1.347 공식 릴리스 노트](https://github.com/anthropics/claude-code/releases/tag/v2.1.347)
