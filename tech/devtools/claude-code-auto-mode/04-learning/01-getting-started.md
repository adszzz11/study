---
date: 2026-12-25
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 — 삭제 없이 Bash 인자 관찰하기

## 준비

Windows Git Bash에서 내용이 익숙한 프로젝트를 연다. 아래 실습은 기존 `out`을 읽기만 한다. 해당 폴더가 없어도 실패 경로를 관찰할 수 있다.

```bash
printf 'Bash %s\n' "$BASH_VERSION"
pwd -P
shopt -p dotglob nullglob failglob
```

`shopt` 출력의 `-u`는 꺼짐, `-s`는 켜짐을 뜻한다. 아래 예상 결과는 세 옵션이 꺼져 있고 일반적인 Bash 기본 설정을 사용하는 경우다.

## 인자 미리 보기

```bash
(
  cd ./out && {
    pwd -P
    printf 'arg=<%s>\n' *
    ls -A
  }
)
```

- 괄호 안에서만 디렉터리를 바꾼다. 실습이 끝나면 원래 Shell의 CWD가 유지된다.
- `./out`은 현재 위치 아래의 폴더를 지정한다. `cd out`과 달리 `CDPATH` 검색을 피할 수 있다.
- `printf`는 확장된 인자를 하나씩 표시한다. `ls -A`는 숨김 항목까지 보여 주므로 두 결과를 비교할 수 있다.

## 결과 읽기

| `out` 상태 | 예상 관찰 |
|---|---|
| `app.js`, `my log.txt`, `.cache`가 있음 | `arg=<app.js>`와 `arg=<my log.txt>`가 각각 한 줄에 나온다. `.cache`는 `ls -A`에서만 보인다. |
| 비어 있음 | 기본 설정에서는 패턴이 남아 `arg=<*>`가 출력된다. |
| 폴더가 없음 | `cd` 오류가 발생하고 중괄호 안은 실행되지 않는다. |

`arg=<*>`만으로 폴더가 비었다고 판단할 수 없다. 숨김 항목만 있어도 같은 출력이 나온다. 이 실습은 Bash의 인자 확장을 확인한다. Claude Code의 승인 결과는 측정하지 않는다.

다음 단계에서 [[tech/devtools/claude-code-auto-mode/04-learning/02-deep-dive|재귀 삭제가 미치는 범위]]를 추적한다.

[[tech/devtools/claude-code-auto-mode/README|학습 경로로 돌아가기]]

## Sources

- [Anthropic · Claude Code v2.1.358](https://github.com/anthropics/claude-code/releases/tag/v2.1.358)
- [GNU Bash · Filename Expansion](https://www.gnu.org/software/bash/manual/html_node/Filename-Expansion.html)
- [GNU Bash · Lists of Commands](https://www.gnu.org/software/bash/manual/html_node/Lists.html)
