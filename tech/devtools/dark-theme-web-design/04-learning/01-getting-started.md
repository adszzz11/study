---
date: 2026-12-01
tags: [tech]
type: tech-tool-study
status: draft
---

# 시작하기 · 카드, 메뉴, 선택 상태

아래 코드를 임시 `index.html`로 저장하고 브라우저에서 연다. 페이지 위의 카드와 카드 위로 열리는 메뉴가 서로 다른 표면을 사용한다. 선택 버튼에는 토글 상태를 전달하는 `aria-pressed`를 사용한다.

```html
<!doctype html>
<html lang="ko">
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>다크 테마 실습</title>
<style>
  :root {
    color-scheme: dark;
    --surface-page: #12151c;
    --surface-card: #1d2330;
    --surface-menu: #2a3345;
    --surface-hover: #2e374a;
    --surface-selected: #344563;
    --text-primary: #f1f4f9;
    --text-muted: #b9c5d8;
    --border-control: #8291aa;
    --focus-ring: #a9d7ff;
  }

  body {
    max-width: 44rem;
    margin: 2rem auto;
    padding-inline: 1rem;
    background: var(--surface-page);
    color: var(--text-primary);
    font: 1rem/1.6 system-ui, sans-serif;
  }

  article, [popover] {
    padding: 1rem;
    border: 1px solid var(--border-control);
    border-radius: .5rem;
    background: var(--surface-card);
    color: var(--text-primary);
  }

  [popover] { background: var(--surface-menu); }
  .meta { color: var(--text-muted); }

  button {
    padding: .4rem .75rem;
    background: var(--surface-card);
    color: inherit;
    border: 1px solid var(--border-control);
    border-radius: .25rem;
    font: inherit;
  }

  button:hover { background: var(--surface-hover); }
  button[aria-pressed="true"] {
    background: var(--surface-selected);
    font-weight: bold;
  }

  .selected-marker { display: none; }
  [aria-pressed="true"] .selected-marker { display: inline; }

  button:focus-visible {
    outline: 2px solid var(--focus-ring);
    outline-offset: 2px;
  }
</style>
<main>
  <h1>이슈 목록</h1>
  <article>
    <h2>테마 대비 검토</h2>
    <p>카드와 메뉴에서 보조 텍스트를 비교한다.</p>
    <p class="meta">담당자 미지정</p>
    <ul>
      <li>
        <button id="issue" type="button" aria-pressed="false">
          로그인 화면 <span class="selected-marker" aria-hidden="true">✓</span>
          <small class="meta">검토 중</small>
        </button>
      </li>
    </ul>
    <button type="button" popovertarget="actions">작업 메뉴</button>
    <div id="actions" popover>
      <p class="meta">이슈 작업</p>
      <button type="button" popovertarget="actions" popovertargetaction="hide">
        닫기
      </button>
    </div>
  </article>
</main>
<script>
  const issue = document.querySelector('#issue');
  issue.addEventListener('click', () => {
    const pressed = issue.getAttribute('aria-pressed') === 'true';
    issue.setAttribute('aria-pressed', String(!pressed));
  });
</script>
</html>
```

## 실습 순서

1. 카드의 `padding`과 경계선을 각각 바꿔 보고, 페이지와 카드가 어느 시점에 구분되는지 기록한다. 메뉴를 열어 카드와 겹치는 표면도 비교한다.
2. `Tab`으로 이슈 버튼에 이동하고 `Space`로 선택한다. `Tab`으로 다음 버튼에 이동했다가 `Shift+Tab`으로 돌아온다. 체크 표시와 포커스 링이 동시에 보여야 한다.
3. 포인터를 행 위로 옮겨 `hover`를 비교한다. 예제에서는 선택된 행의 배경이 우선하므로 선택이 유지된다. 메뉴를 열고 `Tab`과 `Escape`로 이동 및 닫기 동작을 확인한다.
4. 개발자 도구에서 `.meta`의 실제 글자색과 배경색을 확인한다. 같은 보조 텍스트를 페이지에도 놓고 카드, 메뉴, 선택된 행과의 대비를 비교한다.

[[tech/devtools/dark-theme-web-design/04-learning/02-deep-dive|심화 실습]] · [[tech/devtools/dark-theme-web-design/README|학습 경로]]

## Sources

- [MDN CSS Custom Properties](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Cascading_variables/Using_custom_properties)
- [MDN :focus-visible](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Selectors/:focus-visible)
- [MDN popover](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/popover)
