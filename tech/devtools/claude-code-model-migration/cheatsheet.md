---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

| 목적 | 명령·설정 |
|---|---|
| 버전과 세션 확인 | `claude --version`, `/status`, `/model` |
| 현재 세션에서 Opus 5.5 선택 | `/model claude-opus-5-5` |
| 계열 기본 모델 지정 | `ANTHROPIC_DEFAULT_OPUS_MODEL`, `ANTHROPIC_DEFAULT_SONNET_MODEL` |
| 5.6 설정 재적용 | `/effort`, `/autocompact` |
| Bedrock global profile 사용 | `ANTHROPIC_BEDROCK_REGION_PREFIX=global`로 전체 모델에 적용 |
| Bedrock regional profile 유지 | `modelOverrides`에 regional profile 매핑 |
| Sonnet 5.6에서 to-do list 유지 | `CLAUDE_CODE_ENABLE_TODO_TOOLS=1` |
| 자동 mode 시작 차단 | `"disableAutoMode": "disable"` |
| Headless 구조화 결과 검증 | `claude -p --json-schema`의 종료 상태, 구조화 값, background 결과 확인 |
| 구조화 출력 hook | `StructuredOutput`에 `PreToolUse` |
| MCP hook 재시도 실패 시 차단 | `"onFailure": "block"` |
| Sandbox 경로 접근 전 승인 | `sandbox.filesystem.ask` |

모델 고정 예시는 해당 ID가 제공되는 환경에서 사용한다.

```bash
ANTHROPIC_DEFAULT_OPUS_MODEL=claude-opus-5-5 claude --model opus
```

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
