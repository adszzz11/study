---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# Overview

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

## What

시연에서는 Cursor 플러그인의 연동 대상으로 Gmail, Drive, Calendar, Slides가 제시된다. 플러그인 배포 항목, 통신 방식, API, 인증 방식, 중계 서버 유무와 서비스별 지원 동작은 제공 자료에서 확인할 수 없다.

## Why

개발 맥락을 모을 때 메일의 최신 결정과 문서의 요구사항을 연결하고, 어느 회의에서 미결 사항을 검토할지 찾아야 할 수 있다. 이 작업의 효용은 필요한 항목을 정확히 찾는지, 각 판단을 뒷받침하는 원본을 열 수 있는지에 달려 있다.

## 특징과 개념적 구조

아래는 연동의 역할을 나눠 보는 개념적 모델이다.

```text
Cursor의 작업 요청 → 플러그인의 서비스 연결 → Workspace 서비스 → 결과 반환
```

| 확인할 동작 | 확인 기준 |
|---|---|
| 조회 | 제목과 함께 날짜·발신자·참석자 등으로 후보를 좁히고 링크나 식별자를 확인한다. |
| 요약 | 선택한 원본이 맞는지 확인한 뒤, 요약의 개별 주장과 원문을 대조한다. |
| 외부 상태 변경 | 실제 일정을 생성하려면 대상 Calendar와 쓰기 권한이 필요하다. 생성 후 해당 Calendar에서 저장 결과를 확인한다. |

## Sources

- 제공 자료의 영상 「Orca가 1위에 오른 주간 GitHub TOP 10」 00:10. 원본 URL은 자료에 포함되어 있지 않다.
- Google Workspace 인증 및 권한 개요. https://developers.google.com/workspace/guides/auth-overview
