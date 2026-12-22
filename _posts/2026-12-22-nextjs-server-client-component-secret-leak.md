---
layout: post
title: "화면엔 안 보이는데 HTML엔 비밀 키가 찍혀 있었다 — Next.js 서버·클라이언트 컴포넌트의 경계"
date: 2026-12-22 14:03:10 +0900
categories: [Frontend]
tags: [nextjs, server-component, client-component, security, react]
mermaid: true
---

## 들어가며 (Situation)

[라우팅 단원]({% post_url 2026-12-01-nextjs-file-based-routing-route-group-private-folder %})에서 만든 페이지들은 모두 **서버 컴포넌트**였다. 아무 표시도 하지 않으면 Next.js는 컴포넌트를 서버에서 실행한다. 이번에는 비워 뒀던 두 번째 단원의 TODO를 채우며 서버와 브라우저의 경계를 확인했다.

식당에 비유하면 이렇다.

| 구분 | 비유 | 할 수 있는 일 | 할 수 없는 일 |
|------|------|---------------|---------------|
| 서버 컴포넌트 | 주방 | 냉장고(파일, DB)와 금고(비밀 키) 사용 | 손님의 클릭에 바로 반응 |
| 클라이언트 컴포넌트 | 테이블 위 버너 | 클릭, 입력, `useState` | 금고 접근 |

손님은 주방에서 **완성된 요리**(HTML)만 받는다. 레시피(코드)는 나가지 않는다. 테이블 위 버너는 손님 앞에 있으니 도구와 재료가 모두 보인다.

## 문제 상황 (Task)

실습에서 할 일은 네 가지였다.

1. 서버 컴포넌트에서 파일과 환경 변수 읽기
2. 클라이언트 컴포넌트로 카운터 만들기
3. 둘을 섞어 쓰기
4. 규칙을 어기면 어떻게 되는지 보기

특히 주석의 경고 하나가 궁금했다. "비밀 값은 클라이언트 컴포넌트에서 절대 사용하지 않는다." 정말 새어 나갈까?

## 해결 과정 (Action)

### 1. 주방에서만 되는 일

```tsx
export default async function ServerComponentPage() {
    const file = await readFile('package.json', 'utf-8');
    const pkg: PackageJson = JSON.parse(file);
    ...
    return <p>next 버전 : {pkg.dependencies.next}</p>;
}
```

React 컴포넌트 안에서 서버의 파일을 바로 읽는다. API를 만들 필요도, `useEffect`도 없다.

이 코드가 정말 브라우저로 안 나가는지, 빌드된 브라우저용 JS 파일 전체에서 글자를 찾아봤다.

| 찾은 글자 | 브라우저 JS에 있나? |
|-----------|---------------------|
| 서버 컴포넌트의 로그 문구, `package.json` | 없음 |
| 클라이언트 컴포넌트의 로그 문구 | **있음** |

### 2. 클릭이 필요하면 'use client'

```tsx
'use client';

export default function Counter({ title, initialCount = 0 }: Props) {
    const [count, setCount] = useState<number>(initialCount);

    return (
        <div className="client">
            <h2>count : {count}</h2>
            <button onClick={() => setCount((prev) => prev - 1)}>- 1</button>
            <button onClick={() => setCount((prev) => prev + 1)}>+ 1</button>
        </div>
    );
}
```

파일 맨 위의 `'use client'`가 "여기부터는 브라우저에서도 실행된다"는 경계선이다. 카운터 두 개를 놓고 첫 번째는 `+1`을 두 번, 두 번째는 `-1`을 한 번 눌렀다.

```text
count : 2
count : 9     (10에서 시작)
```

서로의 값에 영향을 주지 않고 각자 상태를 가진다.

`'use client'`를 빼고 `useState`를 쓰면 화면이 뜨기 전에 막힌다.

```text
You're importing a module that depends on `useState` into a React Server Component module.
This API is only available in Client Components.
```

### 3. 섞어 쓰기: 작은 부분만 클라이언트로

버튼 하나 때문에 페이지 전체를 클라이언트로 바꿀 필요는 없다. 게시글은 서버에서 그리고 좋아요 버튼만 분리했다.

```tsx
<div className="server">
    <h3>{posts[0].title}</h3>
    <p>{posts[0].content}</p>
    <LikeButton initialLikes={10} />
</div>
```

숫자는 넘길 수 있지만 **함수는 못 넘긴다.** 서버의 함수를 브라우저로 보낼 방법이 없기 때문이다.

```text
Event handlers cannot be passed to Client Component props.
```

반대로 클라이언트 컴포넌트 안에 서버 컴포넌트를 넣고 싶을 때는 `children`을 쓴다.

```tsx
<Toggle title="게시글 목록">
    <PostList />
</Toggle>
```

`Toggle`은 상자이고 `PostList`는 서버에서 **미리 완성해 넣어 둔** 내용물이다. 열기 버튼을 누르자 글 5개가 나타났고, 그 순간 서버 로그에는 아무것도 찍히지 않았다. 상자를 열었을 뿐 다시 요리하지 않았다는 뜻이다.

```mermaid
flowchart TB
    P["page.tsx (서버)"] --> L["LikeButton (클라이언트)<br/>숫자만 전달"]
    P --> T["Toggle (클라이언트)"]
    P -->|"미리 렌더링한 결과"| PL["PostList (서버)"]
    PL -->|"children으로 들어감"| T
```

### 4. 비밀 키를 클라이언트에서 쓰면 (시행착오)

환경 변수는 이름으로 공개 여부가 갈린다.

- `NEXT_PUBLIC_`으로 시작하면 브라우저용 JS에 포함된다. **공개해도 되는 값**만 넣는다.
- 그 외에는 서버에서만 읽힌다.

그렇다면 클라이언트 컴포넌트에서 `process.env.SECRET_API_KEY`를 쓰면 빈 값이 나올 테니 안전하지 않을까? 복사본에서 가짜 키로 실험했다.

```tsx
// 실험 코드 (절대 따라 하지 말 것)
'use client';
export default function C() {
    return <p>secret:{process.env.SECRET_API_KEY}</p>;
}
```

| 확인한 곳 | 비밀 키 |
|-----------|---------|
| 브라우저 화면 | 안 보임 (`secret:` 뒤가 비어 있음) |
| 브라우저용 JS 파일 | 없음 |
| **페이지 소스(HTML)** | **그대로 노출** |

가장 위험한 결과다. **화면만 보면 안전해 보이는데 페이지 소스에는 키가 있다.**

이유는 클라이언트 컴포넌트도 첫 화면은 **서버에서 한 번 실행**되기 때문이다.

```mermaid
sequenceDiagram
    participant S as 서버
    participant B as 브라우저
    S->>S: 첫 HTML 생성 (비밀 키 읽힘)
    S->>B: HTML에 비밀 키 포함
    B->>B: JS 연결 (여기선 키가 빈 값)
    Note over B: 화면에서는 사라짐<br/>소스에는 이미 남아 있음
```

콘솔에는 React 418 에러도 찍혔다. 서버가 만든 HTML과 브라우저가 만든 화면이 다르다는 뜻이다. "이상한 콘솔 에러"로 넘겼다면 유출을 놓쳤을 것이다.

`'use client'`는 "브라우저에서**만** 실행"이 아니라 "브라우저에서**도** 실행"이라는 뜻이었다.

## 결과 (Result)

| 하고 싶은 일 | 선택 |
|--------------|------|
| 파일, DB, 비밀 키 사용 | 서버 컴포넌트 |
| 클릭, 입력, `useState` | 클라이언트 컴포넌트 |
| 서버 → 클라이언트로 숫자, 문자열, 객체 | props |
| 클라이언트 안에 서버 컴포넌트 | `children` |
| 서버 → 클라이언트로 이벤트 함수 | 불가 |

| 실험 | 결과 |
|------|------|
| 서버 컴포넌트에서 `useState` | 컴파일 에러 |
| 서버에서 함수 props 전달 | 500 에러 |
| 클라이언트에서 비밀 키 사용 | **에러로 막히지 않고 HTML에 노출** |
| 환경 | Next.js 16.4.6, React 19.3.1, 배포 빌드 기준 |

앞의 두 실수는 프레임워크가 막아 주지만 마지막 실수는 막아 주지 않는다. 비밀 값을 다룬 뒤에는 반드시 **페이지 소스 보기**로 확인하기로 했다.

## 더 학습하면 좋은 개념

- **하이드레이션(Hydration)** — 서버가 만든 HTML에 브라우저 JS를 연결하는 과정. 418 같은 불일치 에러를 이해하는 열쇠다.
- **`server-only` 패키지** — 비밀 값을 다루는 파일이 클라이언트에 섞이면 빌드에서 막아 준다. 이번 사고를 자동으로 예방한다.
- **RSC Payload** — 서버 컴포넌트의 결과가 브라우저로 전달되는 형식. props로 넘긴 값도 여기에 담겨 보인다.
- **번들 크기 분석** — `'use client'`를 어디에 두느냐에 따라 사용자가 내려받는 JS 양이 달라진다.

## 참고 자료

- [Next.js - Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js - use client](https://nextjs.org/docs/app/api-reference/directives/use-client)
- [Next.js - Environment Variables](https://nextjs.org/docs/app/guides/environment-variables)
- [Next.js - Data Security](https://nextjs.org/docs/app/guides/data-security)

---

**요약**
1. 서버 컴포넌트에서 파일을 직접 읽었고, 그 코드는 브라우저용 JS에 포함되지 않았다.
2. 클릭이 필요한 작은 부분만 `'use client'`로 분리하고, 서버 컴포넌트는 `children`으로 넣어 다시 렌더링되지 않게 했다.
3. 클라이언트 컴포넌트에서 쓴 비밀 키는 화면에서 사라져도 HTML 소스에 남았다. `'use client'`는 서버에서도 한 번 실행된다.
