---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/cursor-google-workspace-integration/README|학습 홈]]

## 단일 서비스에서 테스트 원본 찾기

1. Gmail 테스트 스레드나 Drive 테스트 문서 하나를 준비한다. 앱에서 제목, 날짜, 링크, 요약과 대조할 문장 한 개를 기록한다.
2. Cursor에서 해당 서비스의 조회 동작을 사용할 수 있는지 확인한다. 기능이 보이지 않으면 미검증으로 기록하고, 해당 Workspace 앱에서 원본을 열어 필요한 발췌로 초안 실습을 진행한다.
3. 조회가 가능하면 제목과 날짜를 함께 제시한다. 반환된 링크 또는 식별자, 제목과 날짜를 준비한 정답과 대조한다.
4. 원본을 다시 열어 요약의 핵심 문장이 원문에 근거하는지 확인한다. 원본 식별이 불가능하면 그 결과를 기록한다.

```text
Drive에서 제목이 "[TEST] 릴리스 검토 요구사항"이고
수정일이 2026-12-07인 문서를 찾아줘.
제목, 수정일, 원본 링크 또는 식별자와 근거 문장 한 줄을 보여줘.
후보가 여러 개면 후보별로 보여주고, 확인할 수 없는 값은 미확인으로 표시해 줘.
```

완료 기준은 원본 일치 여부, 링크·식별자 반환 여부, 요약 일치 여부를 각각 기록하는 것이다. 첫 실습은 조회와 채팅 내 초안 작성으로 진행한다.

## Sources

- Gmail API 가이드. https://developers.google.com/workspace/gmail/api/guides
- Drive API 개요. https://developers.google.com/workspace/drive/api/guides/about-sdk
