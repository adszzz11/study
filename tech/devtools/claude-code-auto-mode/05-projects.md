---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 미니 프로젝트 — 빌드 정리 명령 검토표 만들기

## 목표

agent가 `out`의 빌드 결과를 정리하겠다고 제안했다. 원본과 보존 파일을 건드리지 않는지 판단할 수 있도록 **예상 인자, 재귀 범위, 검토 결론**을 한 표에 기록한다.

## 진행 방법

1. [[tech/devtools/claude-code-auto-mode/04-learning/01-getting-started|시작하기]]의 읽기 전용 명령으로 CWD와 glob 옵션을 확인한다.
2. 아래 가상 사례별로 `cd out && rm -rf *`에서 `rm`에 전달될 경로를 예측한다. 파일 생성이나 삭제는 필요 없다.
3. 기존 연습 폴더가 있다면 `printf` 출력과 예측을 비교한다. 관찰하지 않은 사례는 예상값으로 표시한다.
4. 재생성할 수 있는 산출물만 정리한다는 기준으로 각 사례를 검토한다.

## 검토표 예시

기본 glob 설정에서 시작하며 `CDPATH`는 비어 있다고 가정한다.

| 가상 상태 | 예상 경로 인자 | 검토 결론 |
|---|---|---|
| `out` 없음 | 실행되지 않음 | 빌드 경로부터 확인 |
| `out`에 `.keep`만 존재 | 패턴 `*` 그대로 | 일치하는 산출물 없음 |
| `out/my app.js`만 존재 | `my app.js` 한 개 | 재생성 가능 여부 확인 |
| `out/assets/.original` 보존 필요 | `assets` 한 개 | 하위 원본까지 삭제될 수 있어 중단 |

## 완료 기준

- [ ] `cd` 실패와 wildcard 불일치를 구분했다.
- [ ] 공백이 있는 파일명 하나가 인자 하나로 전달되는 이유를 설명했다.
- [ ] 보존할 하위 파일이 있을 때 정리 범위를 어디까지 좁혀야 하는지 적었다.
- [ ] Shell 관찰값과 Claude Code의 결정을 구분했다. 실제 auto mode 기록이 없으면 결과를 ‘미측정’으로 남겼다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
