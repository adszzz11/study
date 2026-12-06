---
date: 2026-12-06
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기

[[tech/devtools/single-html-architecture-diagram/README|단일 HTML 파일로 표현하는 앱 아키텍처 다이어그램]]

가상의 메모 앱에서 메모 목록을 열고 편집한 메모를 저장하는 두 동작을 그린다.

| 구성 요소 | 조회 | 저장 |
| --- | --- | --- |
| 메모 UI | 목록을 요청하고 결과를 표시한다. | 편집 내용을 전송하고 성공·실패를 표시한다. |
| 메모 API | 조회 요청을 받아 메모를 읽는다. | 내용을 검증하고 유효하면 DB 쓰기를 요청한다. |
| 메모 DB | 읽기 결과를 API에 돌려준다. | 메모를 기록하고 쓰기 성공·실패를 API에 돌려준다. |

1. 아래 코드를 `memo-architecture.html`로 저장하고 브라우저에서 연다.
2. 구조도에서 화면, API, DB를 찾고, 단계 목록에서 조회와 저장의 응답 방향을 따라간다. SVG는 저장의 성공 경로 중 요청과 쓰기를 요약한다.
3. 좁은 화면과 인쇄 미리보기에서 본문이 잘리지 않는지 확인한다. 오프라인 공유를 목표로 하면 이 HTML 하나를 빈 폴더에 복사하고 네트워크를 끈 상태에서 다시 연다.

```html
<!doctype html>
<html lang="ko">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>메모 앱 구조도</title>
<style>
  body { max-width: 44rem; margin: 2rem auto; padding: 0 1rem; font: 1rem/1.6 system-ui; }
  svg { display: block; width: 100%; height: auto; }
  @media print { figure { break-inside: avoid; } }
</style>
<main>
  <h1>메모 앱 구조도</h1>
  <dl>
    <dt>메모 UI</dt><dd>목록과 편집 화면을 보여주고 요청을 보낸다.</dd>
    <dt>메모 API</dt><dd>요청을 검증하고 DB 접근과 응답을 담당한다.</dd>
    <dt>메모 DB</dt><dd>메모를 저장하고 읽기·쓰기 결과를 돌려준다.</dd>
  </dl>
  <figure>
    <svg viewBox="0 0 420 80" role="img" aria-labelledby="save-title">
      <title id="save-title">메모 UI에서 API로 저장 요청, API에서 DB로 쓰기</title>
      <defs>
        <marker id="arrow" viewBox="0 0 10 10" refX="9" refY="5"
                markerWidth="7" markerHeight="7" orient="auto">
          <path d="M0 0 10 5 0 10Z" fill="currentColor"/>
        </marker>
      </defs>
      <g fill="none" stroke="currentColor">
        <rect x="1" y="25" width="95" height="42"/>
        <rect x="162" y="25" width="96" height="42"/>
        <rect x="324" y="25" width="95" height="42"/>
        <path d="M96 46H160" marker-end="url(#arrow)"/>
        <path d="M258 46H322" marker-end="url(#arrow)"/>
      </g>
      <g fill="currentColor" text-anchor="middle" font-size="15">
        <text x="48" y="51">메모 UI</text>
        <text x="210" y="51">메모 API</text>
        <text x="372" y="51">메모 DB</text>
        <text x="129" y="19">저장 요청</text>
        <text x="291" y="19">쓰기</text>
      </g>
    </svg>
    <figcaption>저장 요청이 DB 쓰기로 이어지는 경로</figcaption>
  </figure>
  <h2>조회</h2>
  <ol>
    <li>UI → API · 메모 목록 요청</li>
    <li>API → DB · 메모 읽기</li>
    <li>DB → API · 조회 결과 반환</li>
    <li>API → UI · 목록 응답</li>
  </ol>
  <h2>저장</h2>
  <ol>
    <li>UI → API · 편집한 메모 전송</li>
    <li>API · 입력 검증. 실패하면 UI에 오류를 반환하고 흐름을 끝낸다.</li>
    <li>API → DB · 메모 쓰기</li>
    <li>DB → API · 쓰기 결과 반환</li>
    <li>API → UI · 성공 시 저장 완료, 실패 시 저장 오류 표시</li>
  </ol>
</main>
</html>
```

완료 기준은 문서만 본 사람이 “DB에 누가 쓰는가?”, “저장이 실패하면 화면에 어떤 결과가 오는가?”에 답할 수 있는 상태다.

## Sources

- HTML에 삽입한 SVG의 구조. [MDN · SVG in HTML](https://developer.mozilla.org/en-US/docs/Web/SVG/Guides/SVG_in_HTML)
- 인쇄 미리보기용 스타일. [MDN · Printing](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Printing)
