---
layout: post
title: "useEffect 없이 데이터를 가져왔더니 HTML에 회원 10명이 들어 있었다 — Next.js 서버 fetch와 error.tsx"
date: 2026-12-22 14:03:20 +0900
categories: [Frontend]
tags: [nextjs, fetch, server-component, csr, error-handling]
mermaid: true
---

## 들어가며 (Situation)

React 수업에서 [회원 목록을 가져올 때]({% post_url 2026-11-26-react-useeffect-fetch-async-infinite-loop %})는 준비물이 많았다. 데이터를 담을 `useState`, 요청을 보낼 `useEffect`, 무한 요청을 막을 의존성 배열, 로딩 중 화면까지 직접 챙겨야 했다.

Next.js에서는 서버 컴포넌트가 데이터를 직접 가져올 수 있다. 같은 회원 목록을 두 방식으로 만들어 비교하는 것이 이번 실습이다.

가구 배송으로 비유하면 이렇다.

- **CSR** (브라우저에서 가져오기): 빈 상자와 조립 설명서가 먼저 오고, 부품은 내가 따로 주문한다.
- **서버에서 가져오기**: 조립이 끝난 가구가 온다.

## 문제 상황 (Task)

1. 서버 컴포넌트에서 회원 10명을 가져와 카드로 보여 준다.
2. 요청이 실패하면 에러 화면을 보여 준다.
3. CSR 방식과 무엇이 다른지 숫자로 확인한다.

## 해결 과정 (Action)

### 1. 서버 방식: 기다렸다가 그린다

```tsx
export default async function FetchingPage() {
    const res = await fetch('https://jsonplaceholder.typicode.com/users');
    if (!res.ok) throw new Error(`회원 목록을 가져오지 못했습니다. (${res.status})`);

    const users: User[] = await res.json();

    return (
        <div>
            {users.map((user) => (
                <UserCard key={user.id} user={user} />
            ))}
        </div>
    );
}
```

`useState`도 `useEffect`도 없다. 위에서 아래로 읽으면 끝난다. 서버 컴포넌트는 한 번 실행되고 결과만 보내므로 "다시 그리기"를 걱정할 필요가 없다. [무한 요청]({% post_url 2026-11-26-react-useeffect-fetch-async-infinite-loop %})이 생길 구조 자체가 아니다.

### 2. CSR 방식: 타입 하나만 고쳤다

비교용 페이지는 React 코드 그대로였고, TODO는 타입 지정뿐이었다.

```tsx
const [users, setUsers] = useState<User[]>([]);
```

`<User[]>`를 빼면 TypeScript가 빈 배열을 `never[]`, 즉 "아무것도 못 넣는 배열"로 보고 에러를 낸다.

```text
Argument of type 'User[]' is not assignable to parameter of type 'SetStateAction<never[]>'
```

처음부터 비어 있으니 무엇이 들어올지 추론할 단서가 없는 것이다. [제네릭]({% post_url 2026-11-30-typescript-generic-function-type-parameter %})으로 알려 줘야 한다. 이 에러 하나 때문에 프로젝트 전체 빌드가 멈춰 있었는데, 고치고 나서 통과했다.

### 3. 서버가 보낸 HTML 비교

두 페이지의 HTML을 받아 회원 카드 수를 셌다. JS를 실행하기 전, 서버가 보낸 그대로다.

| 페이지 | HTML 속 회원 카드 | 처음 보이는 내용 |
|--------|-------------------|------------------|
| `/fetching` (서버) | **10개** | 회원 목록 |
| `/fetching/csr` (브라우저) | **0개** | "불러오는 중..." |

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant N as Next.js 서버
    participant A as 회원 API
    Note over B,A: 서버 방식
    N->>A: fetch
    A-->>N: 회원 10명
    N-->>B: 완성된 HTML
    Note over B,A: CSR 방식
    N-->>B: "불러오는 중" HTML
    B->>B: JS 실행
    B->>A: fetch
    A-->>B: 회원 10명
```

검색엔진이나 링크 미리보기처럼 JS를 실행하지 않는 상대에게 CSR 페이지는 "불러오는 중..."뿐이다. 블로그나 상품 페이지라면 큰 차이다.

그렇다고 CSR이 나쁜 방식은 아니다. 로그인한 사람만 보는 관리자 화면처럼 검색 노출이 필요 없고 자주 바뀌는 화면에는 잘 맞는다.

### 4. fetch는 404를 실패로 여기지 않는다

[fetch 수업]({% post_url 2026-11-20-javascript-fetch-response-ok-404 %})에서 배운 함정은 서버에서도 똑같다. `fetch`는 서버에 닿기만 하면 404나 500이 와도 예외를 던지지 않는다. 그래서 `res.ok`를 직접 확인하고 던져야 한다.

던진 에러는 같은 폴더의 `error.tsx`가 받는다. 집의 누전 차단기와 비슷하다. 문제가 생긴 구역만 내려가고 메뉴와 다른 영역은 그대로 남는다.

주소를 일부러 `userss`로 틀리게 한 페이지를 만들어 확인했다.

### 5. 개발과 배포에서 메시지가 다르다 (시행착오)

| 환경 | 화면에 나온 메시지 |
|------|--------------------|
| 개발 (`next dev`) | 회원 목록을 가져오지 못했습니다. (404) |
| 배포 (`next build` + `next start`) | Minified React error #441; visit https://react.dev/errors/441 … |

내가 정성껏 쓴 한국어 메시지가 배포 환경에서는 **나오지 않는다.** 고장이 아니라 보안을 위한 동작이다. 서버 에러 메시지에는 DB 주소나 내부 정보가 섞일 수 있으므로 브라우저에는 일반적인 메시지만 보낸다.

원래 메시지는 서버 로그에 `digest`라는 번호와 함께 남는다.

```text
⨯ Error: 회원 목록을 가져오지 못했습니다. (404)
  digest: '3539512329'
```

그래서 `error.tsx`에서 `error.message`를 그대로 보여 주는 건 좋지 않다. 사용자에게는 직접 쓴 안내 문구를, 문의용으로는 `digest`를 보여 주는 편이 낫다.

```tsx
// 예시 코드
<h3>회원 목록을 불러오지 못했어요. 잠시 후 다시 시도해 주세요.</h3>
{error.digest && <p>문의 번호: {error.digest}</p>}
```

공식 문서를 확인하다가 하나 더 알게 됐다. 실습의 "다시 시도" 버튼은 `reset()`을 쓰는데, 이 함수는 데이터를 **다시 가져오지 않고** 화면만 다시 그린다. 서버 요청 실패를 다시 시도하려면 문서가 권하는 `retry()` 쪽이 맞다.

## 결과 (Result)

| 비교 | CSR (React 방식) | 서버 컴포넌트 |
|------|------------------|----------------|
| `useState` / `useEffect` | 1개 / 1개 | 0개 / 0개 |
| HTML 속 데이터 | 0명 | 10명 |
| 요청을 보내는 곳 | 사용자의 브라우저 | 서버 |
| 로딩 화면 | `if`로 직접 | `loading.tsx` 파일 |
| 에러 화면 | 직접 | `error.tsx` 파일 |

환경은 Next.js 16.4.6, React 19.3.1이다.

한 가지 더 눈에 띈 점이 있다. 빌드 표에서 `/fetching`은 `○`(정적)이었다. 회원 목록을 **빌드할 때 한 번** 가져와 계속 재사용한다는 뜻이다. "서버에서 가져온다"가 "매번 새로 가져온다"는 뜻은 아니었다. 이 차이는 [렌더링 전략 글]({% post_url 2026-12-22-nextjs-rendering-strategy-ssg-ssr-isr %})에서 확인했다.

## 더 학습하면 좋은 개념

- **병렬 요청(`Promise.all`)** — `await`를 줄줄이 쓰면 요청이 차례로 실행된다. 서로 상관없는 데이터는 동시에 가져온다.
- **React `cache`와 요청 중복 제거** — 여러 컴포넌트가 같은 데이터를 요청해도 한 번만 가져오게 하는 방법.
- **에러 경계(Error Boundary)** — `error.tsx`의 바탕이 되는 React 기능. 어디까지 화면을 살려 둘지 설계할 수 있다.
- **TanStack Query** — CSR이 필요한 화면에서 로딩, 재시도, 캐시를 맡아 준다.

## 참고 자료

- [Next.js - Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js - error.js](https://nextjs.org/docs/app/api-reference/file-conventions/error)
- [Next.js - loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)

---

**요약**
1. 서버 컴포넌트에서 `await fetch`만으로 회원 목록을 만들자 HTML에 카드 10개가 담겼고, CSR 페이지의 HTML에는 0개였다.
2. `fetch`는 404에도 예외를 던지지 않으므로 `res.ok`를 확인해 직접 던졌고, `error.tsx`가 그 영역만 에러 화면으로 바꿨다.
3. 배포 환경에서는 서버 에러 메시지가 숨겨지므로, 사용자용 문구를 따로 쓰고 원인은 `digest`로 서버 로그에서 찾아야 한다.
