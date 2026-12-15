---
date: 2026-12-16
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet

[[tech/devtools/codex-rust-release-178/README|릴리스 분석 · 학습 경로]]

| 하고 싶은 일 | 명령·동작 | 기억할 조건 |
|---|---|---|
| 버전 확인 | `codex --version` | 실습 기준은 Rust CLI 0.178.0이다. |
| Goal 시작 | `/goal` → 다음 메시지에 작업 | 지원되는 대화에서 단독 실행한다. |
| Persistent mode 전환 | `/persistent` | 현재 대화에서 모드 상태를 확인한다. |
| 현재 turn 조정 | `Tab`으로 steer | sleep 중인 turn에도 적용할 수 있다. |
| 자동 실행 관측 | `codex exec --json '작업'` | 중간 활동과 warning을 분류하고, 활성 Goal의 후속 turn까지 기다린다. |
| 기존 대화 이어가기 | `codex exec resume` | 별도 override가 없으면 저장된 model·provider·reasoning effort가 적용된다. |
| 기존 대화 분기 | `codex exec fork` | 저장 설정 유지 규칙은 resume과 같다. 두 명령 모두 명시적 prompt 뒤에 piped stdin을 붙인다. |
| 현재 대화 모델 전환 | **Try in this thread** | 저장된 기본값은 유지된다. GPT-6.3 Astra 기본값은 모델 미설정 적격 계정의 새 대화에 적용된다. |
| 월간 지출 보기 | `/status` | 지원 provider·gateway의 한도 70%·85%에서 경고한다. |
| MCP footer 고르기 | 로컬 대화의 `/statusline` | 실험 설정과 재시작 없이 선택할 수 있다. |
| Cloud skill 고르기 | Windows 실험적 `/agents` → Cloud chat에서 `$` | 업로드한 skill, 내장 ChatGPT skill, 설치한 plugin의 skill을 선택한다. |

## 재연결·통합 점검

- [ ] 권한 변경 확인에 실패하면 queued prompt가 보류되는지 확인한다.
- [ ] Cloud의 놓친 답변 복구, draft 편집, 전달 불확실 메시지 검토 상태를 각각 확인한다.
- [ ] 이력 클라이언트는 turn metadata로 목록을 표시하고 이미지·tool output을 필요할 때 읽는 구성을 검증한다.
- [ ] exec server의 기본 동시 처리 한도는 연결당 32개다. 파일 변경과 프로세스별 stdin 쓰기에서 각각 순서를 확인한다.

## Sources

- https://github.com/openai/codex/releases/tag/rust-v0.178.0

