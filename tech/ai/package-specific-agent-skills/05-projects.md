---
date: 2026-12-19
tags: [tech]
type: tech-tool-study
status: draft
---

# Projects

## Package 릴리스용 skill 평가

- **입력** — 릴리스 후보 package, 직전 배포 skill, 대표 workflow와 자주 틀리는 API 사용 사례.
- **실행** — 수정에 사용할 사례와 릴리스 평가에 사용할 사례를 미리 나눈다. 동일 package 버전에서 no-skill, 직전 skill, 릴리스 후보 skill을 실행한다.
- **산출물** — 조건별 성공률·로드율·run당 비용 표와 배포할 skill 버전. 기존 버전이 없으면 no-skill을 기준선으로 삼는다.

## Optimizer와 실행 모델 교차 평가

- **입력** — 동일 초기 문서, 동일 task 묶음, optimizer 두 개 이상, 고정된 실행 모델군.
- **실행** — optimizer마다 같은 수정 기회와 예산을 적용한다. Validation에서 각 optimizer의 후보를 선택하고 같은 held-out task로 평가한다.
- **산출물** — optimizer × 실행 모델 비교표. 성공 건수와 분모를 함께 적어 개선이 여러 실행 모델에 걸쳐 나타났는지 확인한다.

## API 변경 이후 skill 회귀 점검

- **입력** — 변경된 함수, 기본값, 입력 형식과 이전부터 지원해 온 workflow.
- **실행** — 새 API를 다루는 task를 추가하고 기존 skill이 오래된 사용법을 유도하는 실행을 수집한다. 지침을 수정한 뒤 변경된 API와 기존 workflow를 함께 평가한다.
- **산출물** — 변경 전후 skill diff와 workflow별 회귀 결과. Package 버전과 호환되는 skill 버전을 릴리스 기록에 남긴다.

[[tech/ai/package-specific-agent-skills/README|학습 경로]]

## Sources

- [acumen: optimizing package-specific agentic skills](https://arxiv.org/abs/2612.27552)
