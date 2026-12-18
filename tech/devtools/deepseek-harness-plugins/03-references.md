---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# References

[[tech/devtools/deepseek-harness-plugins/README|학습 경로]]

## 읽을 자료

- User Guide의 UI 설명에서 board와 sidebar의 역할, 세션 안의 Git review 흐름을 확인한다.
- Sidecar와 handoff 설명을 읽고 현재 세션에서 읽을 정보와 새 세션이 이어받을 정보를 확인한다.
- Workflow와 scheduled script 설명에서 다단계 재실행과 주기적인 polling의 적용 범위를 확인한다.

## 실습 전 확인할 항목

| 항목 | 확인할 내용 |
| --- | --- |
| 설치 | 사용하는 Harness 버전의 설치·활성화 절차 |
| Workflow | YAML 스키마, 모델 호출 여부와 비용, 실패 후 재개 동작 |
| 세션 | 카드와 세션의 연결 방식, 공유 파일을 수정할 때 충돌 처리 |
| 기록 | Scheduled script의 결과 확인 경로, scratch folder와 logger의 저장 위치 및 보존 방식 |

제공된 자료에는 설치 명령과 YAML 스키마가 포함되어 있지 않다. 실습에 사용할 구문은 배포판의 문서를 기준으로 확인한다.

## Sources

- `@lukstei/dsh-plugins` User Guide · <https://lukstei.com/dsh-plugins/>
