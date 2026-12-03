---
date: 2026-12-04
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

## FAQ 데모 두 개 비교하기

카탈로그에서 `424` FAQ 아코디언과 `044` 자주 묻는 질문 아코디언을 연다. 자동 시연이 진행 중이면 직접 조작하거나 Tab으로 진입해 시연을 멈춘다. 새로 연 상태와 두 항목을 연달아 조작한 상태를 각각 기록한다.

| 관찰 항목 | `424` | `044` |
|---|---|---|
| 초기 상태에서 열린 항목 | 직접 확인 | 직접 확인 |
| 두 번째 항목을 열었을 때 첫 번째 항목의 상태 | 직접 확인 | 직접 확인 |
| Tab 이동 순서, Enter·Space 동작, 포커스 표시 | 직접 확인 | 직접 확인 |

하나를 골라 **코드 파일 받기**로 받은 HTML을 브라우저에서 연다. 갤러리에서 기록한 동작을 다시 실행한 뒤 소스에서 `.ux`, `.uNNN`, `--ux-*`의 사용 위치를 찾는다.

## 에이전트에 전달하기

자료의 공용 Skill 설치 명령이다. Claude Code 플러그인 설치 방식은 공식 페이지에 따로 안내돼 있다.

```bash
npx skills add Seokwoooo/lucian-uxui
```

Codex에서 Skill을 설치한 뒤 사용할 요청 예시다.

```text
$lucian-uxui로 056을 가격 페이지의 요금제 카드 위에 적용해 줘.
기존 Button과 테마 토큰을 재사용해 줘.
월·연 선택을 바꾸면 선택 표시와 모든 카드의 가격·단위가 함께 갱신돼야 해.
키보드로도 두 선택지를 조작할 수 있는지 확인해 줘.
```

[[tech/devtools/agent-ui-pattern-catalog-148b99aa/README|학습 경로]]

## Sources

- FAQ 데모, 코드 파일 받기, Skill 설치 및 호출 안내. https://lucianlabs.dev/uxui-prompt/
