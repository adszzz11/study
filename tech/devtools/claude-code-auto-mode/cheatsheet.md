---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# Cheatsheet — Git Bash에서 정리 명령 검토하기

**v2.1.358 · Windows Git Bash**에서 `cd out && rm -rf *` 같은 명령이 auto mode 검사 대상에 포함됐다. 최종 허용 여부는 별도로 확인한다.

## 실행 전 30초 점검

| 질문 | 확인 방법 |
|---|---|
| 어디에서 시작하는가? | `pwd -P`로 실제 위치 확인 |
| 이동에 실패하면? | `&&` 뒤 명령은 건너뜀 |
| 어떤 이름이 전달되는가? | `printf`로 인자별 출력 확인 |
| 숨김 항목도 있는가? | `ls -A`와 `dotglob` 설정 확인 |
| 하위 폴더를 통째로 지워도 되는가? | `-r`이 적용될 폴더 안의 원본·숨김 파일 확인 |
| 확인 질문이 없는 이유는? | `-f`는 `rm` 자체의 질문을 생략함. agent 승인과 별개 |

## 읽기 전용 미리 보기

```bash
pwd -P
shopt -p dotglob nullglob failglob
( cd ./out && pwd -P && printf 'arg=<%s>\n' * && ls -A )
```

- `dotglob`이 켜져 있으면 `*`가 숨김 이름에도 일치할 수 있다.
- 일치 항목이 없으면 기본적으로 `*`가 남는다. `nullglob`은 패턴을 제거하고 `failglob`은 확장 오류를 낸다.
- `nullglob`으로 인자가 사라져도 `printf`가 빈 필드를 출력할 수 있다. 파일 개수는 출력 줄 수만으로 판단하지 않는다.

경로가 예상과 다르거나 재생성할 수 없는 파일이 보이면 중단한다. [[tech/devtools/claude-code-auto-mode/04-learning/02-deep-dive|숨김 파일 예시]]에서 재귀 처리 범위를 다시 확인한다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
