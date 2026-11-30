---
layout: post
title: "의존성 배열 하나 빠졌더니 3초에 1,546번 요청 — useEffect 안에서 fetch로 목록 불러오기"
date: 2026-11-26 10:22:00 +0900
categories: [Frontend]
tags: [react, useeffect, fetch, async-await, rerender]
mermaid: true
---

## 들어가며 (Situation)

[useEffect의 의존성 배열과 정리 함수]({% post_url 2026-11-26-react-useeffect-dependency-array-cleanup %})를 배운 직후, 수업은 "가장 많이 쓰는 패턴"으로 넘어갔다. 화면이 나타날 때 API로 데이터를 받아 와서 목록을 그리는 것이다. 테스트용 API는 회원 10명을 돌려주는 `https://jsonplaceholder.typicode.com/users`였다.

수업 파일 `06_fetch.jsx` 주석에 정리된 순서는 세 단계다.

```javascript
/*
    1. 데이터를 담을 state를 빈 값으로 만든다.      useState([])
    2. 마운트 시 한 번만 API를 호출한다.             useEffect(() => {...}, [])
    3. 응답이 오면 state에 저장한다. -> 리렌더링되며 목록이 그려진다.
*/
```

## 문제 상황 (Task)

TODO는 두 개였다.

1. 마운트 시 한 번만 회원 목록을 요청하고 `setUsers`에 저장한다.
2. `users.map`으로 `UserCard`를 출력한다.

주석에는 두 가지 경고가 함께 있었다.

- "useEffect의 콜백 자체는 async로 만들 수 없다."
- "의존성 배열을 빼면 state 변경 → 리렌더링 → effect 실행 → 다시 요청… 이 무한 반복된다."

둘 다 말로만 들었기 때문에, 코드를 완성한 뒤 직접 확인해 보기로 했다.

## 해결 과정 (Action)

### 1. 완성한 코드

```javascript
function UserList() {

    const [users, setUsers] = useState([]);

    // 빈 배열 why? 최초 1회 컴포넌트 마운드 시점에만 동작하게 하기 위해
    useEffect(() => {
        async function loadUsers() {
            // fetch("api url") : api 를 비동기 방식으로 요청
            // 해당 리턴값은 promise 객체가 된다.
            const res = await fetch("https://jsonplaceholder.typicode.com/users");
            // 문자열 json 을 진짜 json 으로 변경
            const json = await res.json();

            console.log('json', json);
            setUsers(json);
        }
        loadUsers();
    }, []);

    if (users.length === 0) return <h3>불러오는 중...</h3>;

    return (
        <div>
            {users.map( user => <UserCard key={user.id} user={user}/>)}
        </div>
    );
}
```

역할이 나뉘어 있다. `UserList`는 API를 호출해 데이터를 갖고 있고, `UserCard`는 [props]({% post_url 2026-11-25-react-props-children-destructuring %})로 한 명의 정보만 받아 그린다.

### 2. 왜 effect 안에 async 함수를 또 만드는가

처음엔 `useEffect(async () => {...}, [])`로 쓰면 더 짧지 않나 싶었다. 주석의 이유는 "정리 함수만 반환할 수 있다"였다.

[async 함수]({% post_url 2026-11-20-javascript-callback-promise-async-await %})는 항상 **Promise를 반환**한다. effect 콜백이 무언가를 return 하면 React는 그것을 정리 함수로 보관했다가 호출하려 한다. async 콜백이면 return 값이 함수가 아니라 Promise가 되어 버린다. 그래서 안쪽에 `async function loadUsers()`를 만들고 바로 호출하는 형태를 쓴다. 바깥 콜백은 동기 함수로 남아서 필요하면 정리 함수를 반환할 수 있다.

### 3. 실제로 그려지는 순서

개발 서버에서 `/fetch`로 들어가 Playwright로 확인했다.

```text
진입 직후 화면 : "불러오는 중..."
878ms 뒤     : 카드 10장, 첫 번째 이름 "Leanne Graham"
2초 더 기다린 뒤 /users 요청 수 : 1
```

```mermaid
sequenceDiagram
    participant R as React
    participant L as UserList
    participant API as jsonplaceholder
    R->>L: 1차 렌더링 (users = [])
    L-->>R: "불러오는 중..."
    R->>L: effect 실행 (마운트 1번)
    L->>API: fetch /users
    API-->>L: 응답 (Promise 해결)
    L->>L: res.json()
    L->>R: setUsers(10명)
    R->>L: 2차 렌더링 (users = 10명)
    L-->>R: UserCard x 10
    Note over R,L: 의존성 배열 []이라 effect는 다시 실행되지 않음
```

화면을 먼저 띄우고 응답이 오면 데이터를 끼워 넣는다. 그사이를 채우는 게 `users.length === 0`일 때의 로딩 문구다.

### 4. 의존성 배열을 빼 보기 (시행착오)

주석의 "무한 반복"을 확인하려고 실습 폴더를 복사해 `[]`만 지웠다. 실제 무료 API에 요청을 쏟아붓지 않도록, Playwright에서 `/users` 요청을 가로채 가짜 응답(1명)을 돌려주게 했다.

```javascript
// 실험용 변경: [] 삭제
useEffect(() => {
    async function loadUsers() { ... setUsers(json); }
    loadUsers();
});
```

```text
[] 있음   : 2초 동안 요청 1번
[] 없음   : 3초 동안 요청 1,546번
```

`setUsers(json)`은 매번 **새 배열**을 넣는다. 내용이 같아도 참조가 다르니 React는 바뀌었다고 보고 리렌더링한다. 배열 없는 effect는 렌더링마다 실행되므로 다시 요청하고, 다시 `setUsers` 하고… 순환이 끝나지 않는다.

```mermaid
flowchart LR
    A[렌더링] --> B[effect 실행]
    B --> C[fetch 요청]
    C --> D["setUsers(새 배열)"]
    D --> A
```

실제 서버였다면 화면 하나가 초당 500번 넘게 요청을 보낸 것이다. 브라우저 탭 하나로 생기는 트래픽이라 서버 입장에선 장애로 보일 수 있는 수준이다.

### 5. 남겨 둔 빈틈: 404일 때

[fetch 글]({% post_url 2026-11-20-javascript-fetch-response-ok-404 %})에서 확인했듯 `fetch`는 404여도 reject 하지 않는다. 지금 코드는 `res.ok`를 검사하지 않으므로, 주소가 틀리면 에러 응답 본문을 `setUsers`에 넣거나 `users.map`에서 깨질 수 있다. 수업 범위 밖이라 코드는 그대로 두고, 다음에 에러 state를 추가할 지점으로 메모했다.

## 결과 (Result)

| 항목 | 결과 |
|------|------|
| 첫 화면 | "불러오는 중..." |
| 카드 표시까지 | 878ms, 10장 |
| `[]` 있을 때 요청 수 | 1번 |
| `[]` 없을 때 요청 수 | 3초에 1,546번 (가짜 응답으로 측정) |
| 환경 | React 19.3.1, Vite 8, Playwright Chromium |

배운 점은 다음과 같다.

- "빈 state로 먼저 그리고 → 마운트 effect에서 요청 → 응답을 state에 저장"이 데이터 요청의 기본 형태다.
- effect 안에서 state를 바꾸면 리렌더링이 일어나므로, 의존성 배열이 없으면 스스로 다시 실행되는 고리가 생긴다.

## 더 학습하면 좋은 개념

- **`res.ok` 검사와 에러 state** — 로딩/성공/실패 세 상태를 나눠 화면을 그리는 방법.
- **AbortController** — 컴포넌트가 사라질 때 진행 중인 fetch를 취소하는 정리 함수.
- **TanStack Query(React Query)** — 캐싱, 중복 요청 제거, 로딩·에러 상태를 대신 관리해 주는 서버 상태 라이브러리. effect로 직접 fetch 하는 코드가 줄어든다.
- **axios** — 주석에 나온 대안. 응답 본문이 `res.data`에 바로 들어 있고, 4xx/5xx에서 reject 된다.

## 참고 자료

- [React - useEffect (Fetching data with Effects)](https://react.dev/reference/react/useEffect#fetching-data-with-effects)
- [React - Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [MDN - Using the Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [MDN - async function](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function)
- [JSONPlaceholder](https://jsonplaceholder.typicode.com/)

---

**요약**
1. 빈 배열 state로 "불러오는 중..."을 먼저 그리고, 마운트 effect 안의 async 함수에서 fetch 한 결과를 `setUsers`에 넣자 878ms 뒤 카드 10장이 그려졌다.
2. async 함수는 Promise를 반환하므로 effect 콜백 자체가 아니라 안쪽에 async 함수를 만들어 호출해야 정리 함수 자리를 지킬 수 있다.
3. 의존성 배열을 빼자 렌더링 → 요청 → setState → 렌더링이 반복되어 3초에 1,546번 요청이 나갔다.
