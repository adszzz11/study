---
date: 2026-12-30
tags: [tech]
type: tech-tool-study
status: draft
---

# Fire i js 출처 확인 기록

## 현재 증거

제공된 dossier에는 원문 URL, 코드, 버전 정보가 없다. 이름이 비슷한 검색 결과만으로 설치 대상을 정하지 않는다.

| 확보할 자료 | 대조할 항목 | 현재 상태 |
|---|---|---|
| 최초 소개 원문 | 정확한 표기, 수행한 작업, 입력과 출력 | 이름만 확보 |
| 공식 README와 API 문서 | 설치 명령, import 경로, 지원 runtime | 미확인 |
| npm 배포본이 있는 경우 | scope 포함 이름, 버전, repository와 directory | 미확인 |
| 소스 저장소 | release tag, 해당 경로의 package.json, LICENSE | 미확인 |
| 변경 이력 | 지원 중단 버전, breaking change, 마지막 release | 미확인 |

## 교차 확인 절차

1. 원문에서 설치명이나 import 문자열을 그대로 옮긴다. 공식 사이트에서 연결한 저장소의 README와 비교한다.
2. npm 배포가 명시된 경우에만 아래 명령으로 메타데이터를 조회한다. 변수에는 문서에서 확인한 값을 넣는다.
3. monorepo라면 해당 하위 패키지의 이름과 버전을 확인한다. 문서와 배포본이 다르면 버전별 문서를 찾아 불일치 원인을 기록한다.

```sh
npm view "${PACKAGE:?}@${VERSION:?}" name version repository homepage license engines exports types dependencies --json
```

저장소 링크만 일치해도 게시자의 신원이나 코드 안전성까지 증명되지는 않는다. 설치 전 배포 주체와 설치 스크립트도 검토한다.

## Sources

- [npm view 조회 문법](https://docs.npmjs.com/cli/v11/commands/npm-view/)
- [npm package.json의 repository와 license](https://docs.npmjs.com/cli/v11/configuring-npm/package-json/)
