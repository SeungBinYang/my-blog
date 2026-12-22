---
layout: post
title: "라우터 코드를 한 줄도 안 썼는데 주소가 생겼다 — Next.js 파일 기반 라우팅과 폴더 이름 규칙"
date: 2026-12-01 10:45:00 +0900
categories: [Frontend]
tags: [nextjs, app-router, routing, layout, react]
mermaid: true
---

## 들어가며 (Situation)

[TypeScript]({% post_url 2026-11-30-typescript-intro-tsconfig-basic-types %}) 다음은 Next.js였다. Next.js는 React로 웹 서비스를 만들 때 필요한 것(주소 연결, 서버 렌더링, 빌드)을 미리 갖춰 놓은 **프레임워크**다.

첫 단원은 라우팅이다. **라우팅**은 "이 주소로 들어오면 이 화면을 보여 준다"를 정하는 일이다. React 수업에서는 [react-router-dom]({% post_url 2026-11-24-react-router-outlet-navlink-css-module %})으로 이렇게 직접 등록했다.

```jsx
<Route path="/about" element={<About />} />
```

Next.js에는 이 코드가 없다. **폴더를 만들면 그게 주소가 된다.**

건물로 비유하면 이해하기 쉬웠다. react-router가 "안내 데스크에 방 목록을 적어 두는" 방식이라면, Next.js는 "방을 만들면 문패가 저절로 붙는" 방식이다.

## 문제 상황 (Task)

실습 프로젝트를 열자 폴더 이름부터 낯설었다.

```text
app/
├─ layout.tsx
├─ page.tsx
├─ not-found.tsx
├─ _components/Navbar.tsx
└─ (01_routing)/routing/
   ├─ layout.tsx
   ├─ page.tsx
   ├─ about/page.tsx
   └─ posts/
      ├─ page.tsx
      └─ [id]/page.tsx
```

확인하고 싶은 것은 세 가지였다.

- 괄호 `( )`, 밑줄 `_`, 대괄호 `[ ]`는 주소에서 각각 어떻게 되는가?
- `about` 페이지를 만들 때 정말 등록 코드가 필요 없는가?
- 화면마다 메뉴를 넣지 않았는데 왜 모든 페이지에 메뉴가 나오는가?

## 해결 과정 (Action)

### 1. about 페이지 만들기

폴더 하나와 파일 하나를 만들었다.

```tsx
// app/(01_routing)/routing/about/page.tsx
export default function AboutPage() {
  return (
    <>
        <h2>About 페이지</h2>
        <p>해당 페이지는 app/routing/about/page.tsx 파일이다.</p>
    </>
  )
}
```

이게 전부다. `/routing/about`으로 접속하자 화면이 나왔다. 지킬 규칙은 두 개뿐이다.

1. 파일 이름은 반드시 `page.tsx`
2. 컴포넌트는 `export default`로 내보내기

`page.tsx`라는 이름이 "이 폴더는 접속할 수 있는 화면입니다"라는 표시다. 그래서 폴더만 있고 `page.tsx`가 없으면 주소로 들어갈 수 없다.

### 2. 폴더 이름의 기호 세 가지

| 폴더 이름 | 부르는 이름 | 주소에서는 | 쓰는 이유 |
|-----------|-------------|-----------|-----------|
| `about` | 일반 폴더 | `/about` | 화면 만들기 |
| `(01_routing)` | 라우트 그룹 | **빠진다** | 폴더 정리용 |
| `_components` | 프라이빗 폴더 | **접속 불가** | 화면이 아닌 부품 보관 |
| `[id]` | 동적 라우트 | 아무 값이나 받음 | 게시글 1번, 2번… |

표만 보면 외워야 할 것 같아서, 실습 프로젝트를 복사해 빌드한 뒤 주소를 직접 넣어 봤다.

```text
200  /routing
200  /routing/about
404  /(01_routing)/routing
404  /01_routing/routing
404  /_components
404  /_components/Navbar
404  /routing/abc
```

`(01_routing)`은 주소에 넣는 순간 오히려 404가 났다. 탐색기에서 챕터 순서대로 보이라고 붙인 이름일 뿐, 주소에는 존재하지 않는다. `_components`에는 `Navbar.tsx`가 분명히 있지만 접속할 수 없다.

### 3. 메뉴가 모든 페이지에 나오는 이유: layout

`layout.tsx`는 같은 폴더와 **그 아래 모든 폴더**의 화면을 감싸는 액자다. `{children}` 자리에 실제 페이지가 들어간다.

```tsx
// app/layout.tsx
export default function RootLayout({ children }: { children: ReactNode }) {
    return (
        <html lang="ko">
            <body>
                <div className="layout">
                    <Navbar />
                    <main className="content">{children}</main>
                </div>
            </body>
        </html>
    );
}
```

`routing` 폴더에도 `layout.tsx`가 하나 더 있다. 그래서 액자가 두 겹이 된다.

```mermaid
flowchart TB
    subgraph A["app/layout.tsx : Navbar"]
        subgraph B["routing/layout.tsx : '01. 라우팅 시스템' 제목"]
            C["about/page.tsx : About 페이지 내용"]
        end
    end
```

실제로 `/routing/about` 화면의 글자를 뽑아 보니 내가 쓰지 않은 제목이 먼저 나왔다.

```text
01. 라우팅 시스템 About 페이지 해당 페이지는 app/routing/about/page.tsx 파일이다.
```

"01. 라우팅 시스템"은 바깥 액자(`routing/layout.tsx`)에서 온 글자다. React Router의 `<Outlet />`이 하던 일을 **파일 위치**가 대신한다.

### 4. 게시글 목록은 Link로

목록 페이지에서는 `posts` 배열을 반복해서 상세 주소로 가는 링크를 만들었다.

```tsx
// app/(01_routing)/routing/posts/page.tsx
{posts.map((post) => (
    <li key={post.id}>
        <Link href={`/routing/posts/${post.id}`}>{post.id}번, {post.title} , 저자 : {post.author}</Link>
    </li>
))}
```

`<a>`로도 이동은 되지만 페이지 전체를 새로 불러온다. `Link`는 바뀌는 부분만 교체하므로 액자(레이아웃)는 그대로 남는다. react-router에서는 `to`였던 속성 이름이 여기서는 `href`다.

### 5. 빌드 결과표로 한 번 더 확인

`next build`를 실행하면 만들어진 주소 목록이 나온다. 라우터 설정 파일이 없으니, 이 표가 사실상 "우리 사이트의 주소 목록"이다.

```bash
npx next build
```

```text
├ ○ /routing
├ ○ /routing/about
├ ○ /routing/posts
├ ƒ /routing/posts/[id]
├ ƒ /routing/search

○  (Static)   prerendered as static content
ƒ  (Dynamic)  server-rendered on demand
```

여기에도 `(01_routing)`과 `_components`는 없다. 앞의 기호는 화면을 **언제 만드는지**를 뜻한다.

- `○` 빌드할 때 미리 만들어 둔다. 누가 와도 내용이 같은 페이지다.
- `ƒ` 요청이 올 때마다 만든다. 주소의 값에 따라 내용이 달라지는 페이지다.

참고로 이 빌드는 처음에 실패했다. 아직 풀지 않은 데이터 페칭 단원의 `useState([])`에서 타입 에러가 났기 때문이다. Next.js 빌드는 타입 에러가 하나라도 있으면 멈춘다. 복사본에서 `useState<User[]>([])`로 바꾼 뒤 위 결과를 얻었다.

## 결과 (Result)

| 비교 | React Router | Next.js App Router |
|------|--------------|--------------------|
| 주소 등록 | `<Route>` 작성 | 폴더 + `page.tsx` |
| 공통 화면 | `<Outlet />` | `layout.tsx`의 `{children}` |
| 404 화면 | `path="*"` | `not-found.tsx` |
| 링크 속성 | `to` | `href` |
| about 추가 시 고친 기존 파일 | 라우트 설정 파일 | **0개** |

| 확인한 주소 | 결과 |
|-------------|------|
| 폴더 구조대로 만든 주소 3개(`/routing`, `/routing/about`, `/routing/posts`) | 모두 200 |
| 그룹·프라이빗 폴더를 넣은 주소 4개 | 모두 404 |
| 환경 | Next.js 16.4.6, React 19.3.1, TypeScript 7.0.2 |

폴더 이름의 기호는 외울 대상이 아니라 "**주소에 보일까, 안 보일까, 값을 받을까**"라는 질문 세 개로 정리하니 헷갈리지 않았다.

## 더 학습하면 좋은 개념

- **서버 컴포넌트와 클라이언트 컴포넌트** — 이 글의 페이지들은 기본값인 서버 컴포넌트다. `Navbar`에만 `'use client'`가 붙은 이유를 알려면 꼭 필요하다.
- **정적 렌더링과 동적 렌더링** — 빌드 표의 `○`와 `ƒ`가 갈리는 기준. 페이지 속도와 서버 비용에 직접 영향을 준다.
- **`loading.tsx`와 `error.tsx`** — 이름만 맞추면 로딩·에러 화면이 되는 또 다른 특수 파일.
- **Prefetch** — `Link`가 화면에 보이는 링크를 미리 불러오는 동작. 클릭이 빠르게 느껴지는 이유다.

## 참고 자료

- [Next.js - Project Structure](https://nextjs.org/docs/app/getting-started/project-structure)
- [Next.js - Layouts and Pages](https://nextjs.org/docs/app/getting-started/layouts-and-pages)
- [Next.js - Route Groups](https://nextjs.org/docs/app/api-reference/file-conventions/route-groups)
- [Next.js - Link Component](https://nextjs.org/docs/app/api-reference/components/link)

---

**요약**
1. Next.js에서는 폴더가 주소이고 `page.tsx`가 화면이라, 기존 파일을 고치지 않고 `/routing/about`을 추가했다.
2. `(폴더)`는 주소에서 빠지고 `_폴더`는 접속할 수 없으며 `[폴더]`는 값을 받는다는 것을 실제 요청의 200/404로 확인했다.
3. `layout.tsx`는 하위 페이지를 겹겹이 감싸는 액자라서, 페이지마다 메뉴를 넣지 않아도 공통 화면이 유지된다.
