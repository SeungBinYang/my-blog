---
layout: post
title: "/posts/0x1로 들어갔더니 1번 글이 나왔다 — Next.js params·searchParams와 믿을 수 없는 주소 값"
date: 2026-12-01 11:31:00 +0900
categories: [Frontend]
tags: [nextjs, dynamic-route, searchparams, not-found, typescript]
mermaid: true
---

## 들어가며 (Situation)

[앞 글]({% post_url 2026-12-01-nextjs-file-based-routing-route-group-private-folder %})에서 폴더가 곧 주소가 되는 것을 봤다. 그런데 게시글이 100개라면 폴더도 100개 만들어야 할까? 그럴 수는 없으니 **주소의 일부를 값으로 받는** 방법이 필요하다.

주소로 값을 보내는 방법은 두 가지다. 택배에 비유하면 이렇다.

| 방법 | 예 | 비유 | Next.js에서 받는 이름 |
|------|-----|------|----------------------|
| 경로 값 | `/posts/3` | 받는 집 주소 (없으면 배달 불가) | `params` |
| 쿼리 스트링 | `/search?keyword=Next` | 배송 메모 (없어도 됨) | `searchParams` |

"3번 글"처럼 **대상을 가리키는** 값은 경로에, "이 단어로 걸러 줘"처럼 **조건**인 값은 쿼리 스트링에 넣는다.

## 문제 상황 (Task)

실습은 두 화면이었다.

1. `/routing/posts/[id]` — 번호에 맞는 글을 보여 주고, 없는 번호면 404 화면을 보여 준다.
2. `/routing/search?keyword=…` — 제목에 검색어가 들어간 글만 보여 준다.

주소는 사용자가 마음대로 고칠 수 있다. 그래서 정상 주소뿐 아니라 이상한 주소를 넣었을 때 어떻게 되는지도 확인하고 싶었다.

## 해결 과정 (Action)

### 1. 상세 페이지: params는 "기다려야" 나온다

폴더 이름이 `[id]`이므로 값은 `params.id`에 들어온다. 그런데 `params`는 값이 바로 들어 있는 객체가 아니라 **Promise**다. [Promise]({% post_url 2026-11-20-javascript-callback-promise-async-await %})는 "나중에 값을 주겠다는 약속"이고, `await`로 약속이 지켜질 때까지 기다려야 값이 나온다.

```tsx
type Props = {
    params : Promise< {id : string} >
}

export default async function PostDetailPage({params} : Props) {
    const {id} = await params;

    const post = getPost(Number(id));
    // 일치하는 게시글이 없으면 not-found 페이지 실행
    if(!post) notFound();

    return (
        <>
            <h2>{post.title}</h2>
            <p>작성자 : {post.author}</p>
            <p className="box">{post.content}</p>
            <Link href="/routing/posts">목록으로</Link>
        </>
    );
}
```

React에서는 컴포넌트 함수에 `async`를 붙이지 않았는데 여기서는 붙였다. Next.js의 페이지는 기본적으로 **서버에서 실행**되는 컴포넌트라서, 값을 다 기다린 뒤 완성된 화면을 보낼 수 있다.

짚어 둘 점이 두 가지 더 있다.

- **주소에서 온 값은 항상 문자열이다.** `/posts/1`의 `1`도 숫자가 아니라 `'1'`이다. 글 번호는 숫자이므로 `Number(id)`로 바꿔 비교한다.
- **`notFound()` 아래에서는 `post`가 반드시 있다.** `notFound()`가 그 자리에서 실행을 멈추기 때문에 TypeScript도 그 아래에서는 `undefined` 가능성을 지워 준다. 그래서 `post.title`에 빨간 줄이 생기지 않는다.

```mermaid
flowchart LR
    A["/posts/100"] --> B["await params<br/>id = '100'"]
    B --> C["Number('100') → 100"]
    C --> D{"글이 있나?"}
    D -->|예| E["200 글 화면"]
    D -->|아니오| F["notFound()<br/>404 화면"]
```

### 2. 이상한 번호를 넣어 보기

```text
200  /routing/posts/1      → Next.js 시작하기
404  /routing/posts/100
404  /routing/posts/abc
200  /routing/posts/1.0    → Next.js 시작하기
200  /routing/posts/0x1    → Next.js 시작하기
```

`100`과 `abc`는 예상대로 404다. `Number('abc')`는 `NaN`(숫자가 아님)이고, 어떤 글 번호와도 같지 않기 때문이다.

예상 밖이었던 것은 아래 두 개다. `1.0`도, 심지어 `0x1`도 1번 글을 보여 줬다. `Number()`는 소수점 표기와 16진수 표기까지 숫자로 읽어 주기 때문이다. `0x1`은 16진수로 1이다.

지금은 읽기만 하는 화면이라 사고는 아니다. 하지만 같은 글이 여러 주소로 열리면 검색엔진에는 중복 페이지로 보일 수 있다. 엄격하게 막고 싶다면 숫자만 허용하면 된다.

```tsx
// 예시 코드
if (!/^[1-9]\d*$/.test(id)) notFound();
```

이 실험으로 "숫자로 바꿨으니 검증했다"는 생각이 틀렸다는 걸 알았다. **변환과 검증은 다른 일이다.**

### 3. 검색 페이지: 주소가 곧 상태

React에서 검색창을 만들 때는 [입력값을 `useState`로 관리]({% post_url 2026-11-25-react-controlled-input-object-state-spread %})했다. 이번에는 `useState`가 없다.

```tsx
type Props = {
    // ?keyword= 가 없을 수도 있으므로 선택적 속성
    searchParams: Promise<{ keyword?: string }>;
};

export default async function SearchPage({ searchParams }: Props) {
    const {keyword = ''} = await searchParams;
    const result = posts.filter(post => post.title.includes(keyword));

    return (
        <>
            <Form action="/routing/search">
                <input name="keyword" defaultValue={keyword} placeholder="제목 검색" />
                <button type="submit">검색</button>
            </Form>
            <p>검색어 : <b>{keyword || '(전체)'}</b> / 결과 {result.length}건</p>
            ...
        </>
    );
}
```

동작 순서는 이렇다.

1. 검색창에 `Next`를 쓰고 버튼을 누른다.
2. `Form`이 입력창의 `name`과 값을 붙여 `/routing/search?keyword=Next`로 이동시킨다.
3. 페이지가 주소에서 `keyword`를 꺼내 글을 거른다.

`input`의 `name="keyword"`가 주소의 `?keyword=`가 된다. `name`을 빠뜨리면 값이 아예 전송되지 않는다.

이 방식의 좋은 점은 **검색 결과 주소를 그대로 공유할 수 있다**는 것이다. `useState`에 담은 검색어는 새로고침하면 사라지지만 주소에 담은 검색어는 남는다.

### 4. 검색도 이상하게 해 보기 (시행착오)

```text
/routing/search                       → (전체) / 결과 5건
/routing/search?keyword=Next          → 결과 1건
/routing/search?keyword=next          → 결과 0건
/routing/search?keyword=서버          → 결과 1건
/routing/search?keyword=a&keyword=b   → 검색어 : ab / 결과 0건
```

여기서 두 가지를 발견했다.

**첫째, 대소문자를 구분한다.** `includes`는 글자가 완전히 같아야 하므로 `next`로는 "Next.js 시작하기"를 못 찾는다. 양쪽을 소문자로 바꿔 비교하면 해결된다.

```tsx
// 예시 코드
posts.filter(post => post.title.toLowerCase().includes(keyword.toLowerCase()));
```

**둘째, 타입이 사실과 달랐다.** 나는 `keyword?: string`이라고 적었지만, 같은 이름을 두 번 보내면 실제로는 `['a', 'b']`라는 **배열**이 들어온다. 화면에 `ab`로 이어져 나온 것이 그 흔적이다. 공식 문서도 `searchParams`의 값이 문자열, 문자열 배열(`string[]`), `undefined` 중 하나일 수 있다고 안내한다.

TypeScript는 내가 적은 타입을 믿고 검사할 뿐, 실제로 들어오는 값을 확인해 주지 않는다. [빈 배열의 `getFirst`]({% post_url 2026-11-30-typescript-generic-function-type-parameter %})에서 배운 것과 같은 교훈이다.

## 결과 (Result)

| 항목 | `params` | `searchParams` |
|------|----------|----------------|
| 주소 예 | `/posts/1` | `/search?keyword=Next` |
| 없을 때 | 그 페이지로 오지 않음 | `undefined` → 기본값 필요 |
| 꺼내는 법 | `await params` | `await searchParams` |
| 실제 타입 | 문자열 | 문자열, 배열, 없음 |
| 주의점 | 숫자 변환 ≠ 검증 | 대소문자, 중복 키 |

| 실험 | 결과 |
|------|------|
| 없는 글 `100`, `abc` | 404 |
| `1.0`, `0x1` | 200, 1번 글이 열림 |
| `useState` 사용 횟수(검색 화면) | 0번 |
| 환경 | Next.js 16.4.6, React 19.3.1 |

주소는 화면 이동 수단이면서 동시에 **사용자가 직접 입력하는 값**이다. 폼 입력을 검증하듯 주소 값도 검증해야 한다.

## 더 학습하면 좋은 개념

- **`generateStaticParams`** — `[id]` 페이지를 빌드 때 미리 만들어 두는 함수. 글이 자주 안 바뀌는 블로그라면 속도가 크게 좋아진다.
- **스키마 검증 라이브러리(Zod 등)** — 실행 중에 들어온 값이 타입과 맞는지 확인한다. TypeScript가 못 하는 부분을 채운다.
- **URL을 상태로 쓰기** — 필터, 정렬, 페이지 번호를 주소에 담는 설계. 공유와 뒤로 가기가 자연스러워진다.
- **Canonical URL** — 같은 내용이 여러 주소로 열릴 때 대표 주소를 검색엔진에 알려 주는 방법.

## 참고 자료

- [Next.js - Dynamic Routes](https://nextjs.org/docs/app/api-reference/file-conventions/dynamic-routes)
- [Next.js - page.js (params, searchParams)](https://nextjs.org/docs/app/api-reference/file-conventions/page)
- [Next.js - notFound](https://nextjs.org/docs/app/api-reference/functions/not-found)
- [Next.js - Form Component](https://nextjs.org/docs/app/api-reference/components/form)

---

**요약**
1. `[id]` 폴더의 값은 `await params`로, `?keyword=` 값은 `await searchParams`로 꺼내며 둘 다 주소에서 온 문자열이다.
2. 없는 글은 `notFound()`로 404를 보냈지만 `1.0`과 `0x1`은 `Number()`가 1로 바꿔 1번 글이 열렸다. 변환은 검증이 아니다.
3. 검색어를 주소에 담자 `useState` 없이 공유 가능한 검색 화면이 됐고, 같은 키를 두 번 보내면 배열이 들어온다는 점도 확인했다.
