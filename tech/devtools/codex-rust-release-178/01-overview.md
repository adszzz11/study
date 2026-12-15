---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

## What

Codex Rust 0.178.0은 대화를 이어갈 때 각 대화의 권한과 workspace 폴더를 보존한다. `codex exec`의 완료 시점을 활성 Goal의 후속 turn까지 확장하고, `--json`이 기록하는 중간 활동도 늘렸다.

## Why

재연결 직후에는 화면에 대화가 복원돼도 실행에 필요한 권한 변경이나 앞선 메시지의 전달 여부가 확인 중일 수 있다. 전자는 queued prompt를 보류할 조건이고, 후자는 Cloud 메시지를 검토 대기 상태로 둘 조건이다. 자동화에서는 turn이 끝난 시점과 활성 Goal이 완료돼 최종 답변이 돌아오는 시점을 구분해야 한다.

## 특징과 실행 경계

| 영역 | 0.178.0의 동작 | 적용할 때 볼 점 |
|---|---|---|
| 대화 상태 | 전환·재개·fork에서 대화별 권한과 workspace 폴더를 보존한다. Cloud 재연결에서 놓친 답변을 복구하고 draft 편집을 이어간다. | transcript, draft, 권한, 메시지 전달 여부를 각각 확인한다. |
| Goal·steer | 지원 대화에서 `/goal` 단독 실행 뒤 작업을 보낸다. `/persistent`로 Persistent mode를 전환하고 sleep 중에도 `Tab`으로 현재 turn을 조정할 수 있다. | 사용자 steer의 대상은 현재 turn이다. `exec`의 최종 응답은 활성 Goal의 후속 turn까지 기다린다. |
| CLI 설정·이벤트 | `resume`·`fork`는 override가 없으면 저장된 model, provider, reasoning effort를 유지하고, 명시적 prompt 뒤에 piped stdin을 붙인다. `--json`은 tool call·hook prompt·subagent 활동과 warning을 보고한다. | 재실행 시 설정과 입력 양쪽을 기록한다. 중간 이벤트를 기록하면서 프로세스 완료 결과를 기다린다. |
| app-server 이력 | 이미지·tool output deferral, 재개 시 cache 재사용을 위한 item revision, tool call·파일 수정·subagent 활동을 포함하는 turn metadata가 changelog에 있다. | 목록은 metadata로 표시하고 상세는 항목을 펼칠 때 읽을 수 있다. 응답 크기와 렌더링 시간은 클라이언트에서 측정한다. |
| exec server | 연결당 기본 최대 32개 요청을 동시에 처리한다. 파일 변경과 각 프로세스의 stdin 쓰기는 각각 순서가 유지된다. | 동시 처리 수와 두 쓰기 경로에서 관찰한 순서를 별도로 기록한다. |
| sandbox·MCP | Linux·macOS에서는 쓰기 가능 경로가 겹쳐도 보호 대상 workspace metadata가 읽기 전용이다. Unix에서는 종료 또는 시작 실패 시 로컬 MCP server가 남긴 자식 프로세스를 정리한다. | 보호 정책의 경로 범위와 MCP 프로세스의 종료 조건을 확인한다. |
| 운영·배포 | 로컬 `/statusline`에서 실험 설정이나 재시작 없이 custom MCP footer를 선택한다. 지원 provider·gateway의 `/status`는 월간 지출을 표시하고 한도의 70%와 85%에서 경고한다. Linux x86-64 musl 빌드는 AVX·BMI2가 없는 구형 CPU에서도 실행된다. | UI 확장은 클라이언트의 렌더링 지원 범위를 확인한다. 지출 표시와 CPU 호환성은 각각 provider·gateway와 빌드 종류에 따라 판단한다. |

## 모델 선택 범위

GPT-6.3 Astra 기본값은 저장된 모델 설정이 없는 적격 개인·기업 계정의 **새 대화**에 적용된다. **Try in this thread**를 선택하면 저장된 기본값을 유지한 채 현재 대화의 모델만 바뀐다. 모델 품질·속도·비용을 비교할 때는 별도 측정이 필요하다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0
- https://github.com/openai/codex/compare/rust-v0.177.0...rust-v0.178.0

