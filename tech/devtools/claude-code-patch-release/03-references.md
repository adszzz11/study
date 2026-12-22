---
date: 2026-12-23
tags: [tech]
type: tech-tool-study
status: draft
---

# References

## 공식 릴리스 노트

> Bug fixes and reliability improvements

공식 노트는 변경 설명으로 이 한 줄을 제공한다. 특정 장애의 해결 여부나 개선 폭을 판단하려면 팀 작업의 재현 결과가 필요하다.

## 배포 자산 조회

| 조회 경로 | 확인한 내용 |
| --- | --- |
| GitHub 웹 화면의 수집 기록 | `Assets 13` 표시. 로딩 오류로 개별 항목에 접근할 수 없었다. |
| GitHub REST API 태그 조회 | `assets` 배열에 업로드 항목 10개가 응답했다. macOS·Linux용 `.tar.gz`와 Windows용 `.zip` 총 8개, `SHASUMS256.txt`와 `SHASUMS256.txt.sig`가 포함됐다. |

두 표본은 조회 경로가 다르며 항목 수 차이의 원인은 확인하지 않았다. 체크섬 및 서명 파일은 이름과 응답상의 존재를 확인했다. 파일 다운로드와 서명 검증은 수행하지 않았다.

## Sources

- GitHub Releases 공식 릴리스 노트 <https://github.com/anthropics/claude-code/releases/tag/v2.1.356>
- GitHub REST API의 태그별 릴리스 응답 <https://api.github.com/repos/anthropics/claude-code/releases/tags/v2.1.356>
