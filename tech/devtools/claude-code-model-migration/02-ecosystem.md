---
date: 2026-12-22
tags: [tech]
type: tech-tool-study
status: draft
---

# Ecosystem

[[tech/devtools/claude-code-model-migration/README|학습 경로]]

| 환경·대안 | v2.1.354의 선택 규칙 | 적용 시 확인할 점 |
|---|---|---|
| Claude Code Enterprise | 5.6은 처음에 비활성화된다. 관리자가 허용하면 `opus`, `sonnet`, 저장된 5.5 선택이 5.6으로 이동한다. 세션 기본값은 당분간 Opus 5.5다. | 관리자 허용 여부와 새 기본 세션의 실제 모델을 각각 확인한다. |
| Claude apps gateway | `auto_include_builtin_models`는 5.6을 넣지 않는다. 관리자가 `models`에 추가하기 전에는 5.6 요청이 거부된다. | Allowlist와 provider model ID를 확인한다. |
| Google Cloud Agent Platform (Vertex) | Opus·Sonnet이 5.6으로 이동한다. 기본적으로 5.5의 region을 재사용하며, 그 region에 5.6이 없으면 5.5를 유지한다. Opus 5.6 fast mode가 추가됐다. | Quota, region 및 새 fast mode 세션의 모델을 확인한다. 필요하면 `VERTEX_REGION_CLAUDE_5_6_OPUS` 또는 `VERTEX_REGION_CLAUDE_5_6_SONNET`을 검토한다. |
| Claude Models on Google Cloud (Anthropic managed) | Opus 5.6 fast mode를 지원한다. 계정에 새 모델 접근 권한이 없으면 같은 계열의 이전 모델을 사용한다. | Managed 환경의 모델 접근과 fast mode 적용 결과를 확인한다. |
| Amazon Bedrock | 대부분 region에서 5.6으로 이동한다. EU·일본·호주는 5.6 profile이 없어 구버전을 유지한다. `bedrock-mantle`에는 두 5.6 모델이 아직 없다. | Endpoint, region, inference profile, quota를 확인한다. `ANTHROPIC_BEDROCK_REGION_PREFIX=global`은 전체 모델을 global profile로 전환한다. |
| Microsoft Foundry | 기본 모델이 Sonnet 5.6으로 바뀐다. | `claude-sonnet-5-6`을 배포하거나 `ANTHROPIC_DEFAULT_SONNET_MODEL`에 배포된 모델을 지정한다. |
| Opus 5.5 유지 | `/model claude-opus-5-5`로 세션 모델을 선택하거나 `ANTHROPIC_DEFAULT_OPUS_MODEL`로 Opus 계열의 기본값을 지정한다. | 선택한 세션 모델과 계열 기본값을 각각 기록한다. |
| GitHub Copilot | GitHub가 작업·프로젝트·자동화를 위한 AI coding agent로 소개한다. | 제공된 릴리스 자료로는 모델, 비용, CLI 및 agent 실행 제어를 비교할 수 없다. |

- 터미널·VS Code의 새 세션은 fast mode가 켜져 있고 Opus 5.6 fast mode를 사용할 수 없으면 Opus 5.5를 유지한다. 모델 메뉴에서 Opus 5.6을 직접 선택할 수 있다.
- Bedrock에서 `claude-opus-5-6`처럼 전체 ID를 지정해도 해당 region에 profile이 없으면 `global.` profile을 사용할 수 있다. 특정 region을 유지하려면 `modelOverrides`에 regional profile을 매핑하고 실제 선택 결과를 확인한다.
- 새 기본 Opus는 해당 모델에 대한 조직의 zero data retention이 확인된 경우를 제외하면 데이터 보존을 요구한다. 조직의 적용 조건을 확인하고 필요하면 `ANTHROPIC_DEFAULT_OPUS_MODEL`로 5.5를 유지한다.

## Sources

- [Anthropic Claude Code v2.1.354 릴리스](https://github.com/anthropics/claude-code/releases/tag/v2.1.354)
