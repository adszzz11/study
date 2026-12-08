---
date: 2026-09-18
tags: [tech]
type: tech-tool-study
status: draft
---

# 설정 화면과 테마 실습

## 1. 설정 화면 조합

1. 랜딩의 설정 화면을 참고해 `Card`에 `Tabs`를 구성한다. 알림 탭에 `Field`와 `Switch`를 배치한다.
2. 화면에서 탭 선택, 알림 값, 저장 상태의 소유권을 정한다. 저장 전 수정값과 마지막으로 저장된 값을 구분하면 실패 후 다시 저장하는 흐름을 확인하기 쉽다.
3. 키보드로 탭 이동, 스위치 값 변경, 저장 순서까지 실행한다. 스위치의 레이블과 저장 실패 메시지가 해당 설정을 식별할 수 있는지 확인한다.

```text
Card
  Tabs
    Notifications
      Field "이메일 알림"
        Switch [편집 중인 값]
      Button "저장" [저장 상태]
      ErrorMessage [저장 실패 시]
```

## 2. 토큰과 CSS layers

1. Foundations의 DTCG tokens와 CSS layers 문서에서 색상·간격의 정의 위치와 스타일 우선순위를 살핀다.
2. Playground에서 공통 색상이나 간격을 한 번에 하나씩 바꾼다. `Tabs`, `Switch`, `Button`에서 어떤 상태와 요소에 변화가 나타나는지 기록한다.
3. 설정 화면에만 필요한 스타일을 추가해 적용 범위를 확인한다. 다른 화면에서 같은 컴포넌트를 사용해 변경이 번지지 않는지도 비교한다.

## 완료 기준

- [ ] 탭 선택, 알림 값, 저장 상태의 소유 위치를 설명할 수 있다.
- [ ] 공통 토큰 변경의 영향과 화면 전용 스타일의 적용 범위를 구분할 수 있다.
- [ ] 키보드로 설정 변경부터 저장까지 완료할 수 있다.

[[tech/devtools/todae-design-system-d1335b30/README|Todae 디자인 시스템 기반]]

## Sources

- [Todae 한국어 랜딩 페이지](https://todae.omsoo.design/ko)
