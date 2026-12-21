---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

## 모델 선택 재현

1. 같은 플랜과 provider에서 실행 버전과 현재 모델을 기록한다. 저장된 alias로 새 세션을 열고, 접근 가능한 고정 ID를 지정한 새 세션과 비교한다. Third-party provider에서는 `/model`에서 저장된 alias 행을 다시 선택한 후에도 alias가 유지되는지 확인한다.
2. 5.6 세션에서 초기 effort가 `medium`인지 확인한다. `/effort`와 `/autocompact`로 운용값을 설정하고 결과를 기록한다.
3. 터미널·VS Code에서 fast mode를 켠 새 세션을 별도로 연다. 실제 모델과 fast mode 가능 여부를 기록한다.
4. 조직에서 5.6을 열기 전에 데이터 보존 조건과 allowlist, 배포, quota를 확인한다. 5.5로 되돌리는 실습은 해당 ID가 가용한 환경에서 수행한다.

```bash
claude --version
claude --model sonnet
# 새 세션에서 /status, /effort, /autocompact 확인
claude --model claude-sonnet-5-6
```

| 관찰값 | 기록할 내용 |
|---|---|
| 환경 | 플랜, provider, endpoint, region |
| 선택 | alias 또는 고정 ID, 실제 model ID, fast mode 여부 |
| 세션 설정 | 초기 effort, 변경한 effort, auto-compact window |
| 사용 실패 | allowlist, 배포 가용성, quota 중 확인한 원인 및 오류·대기 여부 |

## Bedrock 실습

- 대상 region에서 `sonnet`으로 시작한 새 세션과 `opusplan`의 **실행 단계**가 사용하는 실제 모델을 확인한다. 두 선택에서 Sonnet 5.6으로 이동한 환경은 to-do list가 기본으로 꺼진다.
- To-do list가 필요한 새 실행은 `CLAUDE_CODE_ENABLE_TODO_TOOLS=1 claude --model sonnet`으로 시작해 도구의 가용성을 확인한다.
- Sonnet 5.6으로 이동한 터미널·VS Code 세션은 mode를 지정하지 않으면 auto mode로 시작할 수 있다. 차단이 필요한 환경에서는 설정에 `"disableAutoMode": "disable"`을 적용하고 새 세션의 mode를 비교한다.
- Sonnet 5.6에서 `CLAUDE_CODE_EXTRA_BODY`의 thinking 값이 `disabled` 또는 `between_tools`면 오류가 난다. 해당 설정을 제거하거나, `between_tools`가 필요한 경우 이를 지원하는 Sonnet 5.5 고정을 검토한다.

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
