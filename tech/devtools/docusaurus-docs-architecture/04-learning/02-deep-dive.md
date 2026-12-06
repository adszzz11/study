---
date: 2026-12-07
tags: [tech]
type: tech-tool-study
status: draft
---

# 심화 실습 — MDX, 문서 버전, 하위 경로 배포

- [[tech/devtools/docusaurus-docs-architecture/README|Docusaurus 문서 사이트 아키텍처와 적용 기준]]

## MDX로 설정값을 선택하는 예제

`src/components/TimeoutExample.jsx`를 만들고, 두 타임아웃 설정 중 하나를 선택하면 복사할 JSON이 바뀌게 한다.

```jsx
import React, {useState} from 'react';

export default function TimeoutExample() {
  const [timeoutMs, setTimeoutMs] = useState(1000);

  return (
    <div>
      <label>
        요청 타임아웃
        <select
          value={timeoutMs}
          onChange={(event) => setTimeoutMs(Number(event.target.value))}
        >
          <option value={1000}>1초</option>
          <option value={5000}>5초</option>
        </select>
      </label>
      <pre><code>{JSON.stringify({timeoutMs}, null, 2)}</code></pre>
    </div>
  );
}
```

`docs/configuration.md`를 `docs/configuration.mdx`로 바꾸고 본문에 아래 코드를 추가한다. 확장자를 명시한 기존 Markdown 링크도 `.mdx`에 맞춰 수정한다.

```mdx
import TimeoutExample from '@site/src/components/TimeoutExample';

<TimeoutExample />
```

정적 빌드에서 초기값 1초가 렌더링되는지 확인하고, 미리보기에서 키보드로 5초를 선택한 뒤 JSON을 복사한다. 스냅샷이 같은 컴포넌트를 import하면 이후 컴포넌트 수정이 구버전 예제에도 반영될 수 있다. 릴리스별 동작 차이는 문서에서 props로 전달하거나 버전별 컴포넌트로 관리한다.

## 릴리스 문서 스냅샷

```bash
npm run docusaurus docs:version 1.0.0
```

1. `versions.json`, `versioned_docs/version-1.0.0/`, `versioned_sidebars/`에 기록된 문서와 탐색 구조를 확인한다.
2. `docs/configuration.mdx`에만 다음 릴리스의 변경 내용을 추가한다. 예를 들어 새 재시도 옵션의 기본값을 설명한다.
3. 기존 navbar items에 `{type: 'docsVersionDropdown', position: 'right'}`를 추가한다. 기본 설정에서 `/docs/configuration`은 최신 발행 버전이고 `/docs/next/configuration`은 현재 작업 중인 버전이다. 두 페이지를 직접 열고 dropdown으로 전환해 변경 내용이 Next에만 나오는지 확인한다.
4. 두 번째 버전을 발행하는 실험에서도 이전 릴리스의 직접 링크를 기록한다. 기본 경로에서 최신 발행 버전이 바뀌면 이전 버전의 경로에 버전 번호가 붙을 수 있다. 릴리스마다 영구 링크가 필요하면 경로 정책을 정하고 배포 전에 검증한다.

## 하위 경로에서 배포 확인

사이트 설정에서 `url`에는 origin을, `baseUrl`에는 호스팅의 하위 경로를 지정한다. 아래는 예시다.

```js
url: 'https://example.com',
baseUrl: '/sdk-docs/',
```

`npm run build` 후 빌드 산출물을 해당 하위 경로에 배포하거나 `npm run serve`로 미리 본다. 실제 호스팅에서도 다음 항목을 확인한다.

- [ ] `/sdk-docs/docs/configuration` 직접 접속과 새로고침이 동작한다.
- [ ] Next 경로, sidebar, 내부 링크, CSS, 이미지와 MDX 동작을 확인했다.
- [ ] 기존 URL을 옮겼다면 redirect의 도착 페이지와 HTTP 동작을 확인했다. HTTP redirect가 필요할 경우 호스팅 설정을 확인한다.
- [ ] 검색을 연결했다면 동일 제목의 결과에서 기대한 버전과 locale을 찾을 수 있다.

## Sources

- [MDX and React](https://docusaurus.io/docs/markdown-features/react)
- [Versioning](https://docusaurus.io/docs/versioning)
- [Deployment](https://docusaurus.io/docs/deployment)
- [Client redirects plugin](https://docusaurus.io/docs/api/plugins/@docusaurus/plugin-client-redirects)
- [Search](https://docusaurus.io/docs/search)
