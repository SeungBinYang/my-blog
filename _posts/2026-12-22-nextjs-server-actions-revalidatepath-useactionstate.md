---
layout: post
title: "저장은 됐는데 새로고침해도 안 보인다 — Next.js Server Actions와 revalidatePath"
date: 2026-12-22 14:03:50 +0900
categories: [Frontend]
tags: [nextjs, server-actions, form, revalidation, validation]
mermaid: true
---

## 들어가며 (Situation)

지금까지는 데이터를 **보여 주는** 연습이었다. 마지막 단원은 데이터를 **바꾸는** 방법, Server Actions다.

React와 Spring으로 할 일을 하나 추가하려면 단계가 많았다. 서버에 POST API를 만들고, 화면에서 입력값을 `useState`로 관리하고, `fetch`로 보내고, 응답이 오면 목록을 다시 불러온다.

Server Actions는 이 과정을 줄여 준다. 관공서로 비유하면, 예전에는 신청서를 들고 접수 창구(API)를 찾아가야 했다. Server Actions는 **신청서 자체에 담당자가 연결돼 있어서** 제출만 하면 된다.

## 문제 상황 (Task)

두 화면을 완성해야 했다.

1. **할 일 목록** — 추가와 삭제
2. **회원가입 폼** — 서버가 검증한 결과를 화면에 보여 주기

이해하고 싶었던 것은 `revalidatePath`였다. 주석에는 "호출하지 않으면 화면은 이전 상태로 남을 수 있다"고 적혀 있었다. "남을 수 있다"는 어떤 경우일까?

## 해결 과정 (Action)

### 1. 서버 함수를 폼에 바로 연결하기

```tsx
'use server';

export async function createTodo(formData: FormData) {
    const title = formData.get('title');
    if (typeof title !== 'string' || title.trim() === '') return;

    addTodo(title.trim());
    revalidatePath('/actions');
}
```

```tsx
<form action={createTodo}>
    <input name="title" placeholder="할 일을 입력하세요" required />
    <SubmitButton>추가</SubmitButton>
</form>
```

`'use server'`는 "이 파일의 함수는 서버에서 실행된다"는 표시다. 입력창의 `name="title"`이 `formData.get('title')`의 열쇠가 된다. `useState`, `onSubmit`, `fetch`, API 주소가 모두 없다.

마법처럼 보이지만 브라우저의 네트워크 기록을 보면 평범한 요청이다.

```text
POST http://localhost:13100/actions
next-action: 4065d62c…
```

Next.js가 POST 요청을 대신 만들고, `next-action` 헤더의 번호로 어떤 함수를 부를지 구분한다. 즉 **API가 없어진 게 아니라 안 보일 뿐**이다. 주소를 알면 누구나 보낼 수 있으므로 검증과 권한 확인은 함수 안에서 해야 한다.

실제로 입력창에 `required`가 있는데도 공백 세 칸(`"   "`)은 브라우저 검사를 통과해 서버까지 왔다. 서버의 `trim()` 검사 덕분에 목록은 4개 그대로였다.

### 2. 삭제: 번호를 미리 넣어 두기

삭제에는 입력창이 없다. 대신 몇 번을 지울지 알려 줘야 한다.

```tsx
<form action={deleteTodo.bind(null, todo.id)}>
    <button type="submit">삭제</button>
</form>
```

`bind(null, todo.id)`는 "첫 번째 칸에 이 번호를 미리 적어 둔 새 함수"를 만든다. 이름이 미리 인쇄된 신청서라고 생각하면 된다.

`deleteTodo(todo.id)`라고 쓰면 화면을 그리는 순간 바로 실행된다. 함수를 **부르는 것**과 **건네주는 것**의 차이다.

### 3. JS를 꺼도 동작한다

브라우저의 JavaScript를 끄고 할 일을 추가해 봤다. 정상적으로 추가됐다. 폼은 원래 JS 없이도 제출되는 HTML 기능이고, Server Actions는 그 위에 얹혀 있기 때문이다. 스크립트가 아직 다 내려받아지지 않은 느린 환경에서도 폼이 먼저 동작한다.

### 4. revalidatePath를 빼 보기 (시행착오)

복사본에 `revalidatePath`가 없는 페이지를 만들어 할 일을 추가했다.

| 시점 | 목록 개수 |
|------|-----------|
| 추가 전 | 3 |
| 추가 직후 | 3 |
| **새로고침 후** | **3** |

직후에 안 보이는 건 예상했지만 새로고침해도 안 보였다. 저장에 실패한 걸까?

이어서 원래 페이지(`/actions`)에서 할 일을 하나 더 추가하자 목록이 3개에서 **5개**가 됐다. 아까 것도 저장은 돼 있었던 것이다.

원인은 빌드 표에 있었다.

```text
├ ○ /actions      ← 미리 만들어 둔 정적 페이지
```

이 페이지는 요청마다 다른 값을 쓰지 않아서 [SSG처럼]({% post_url 2026-12-22-nextjs-rendering-strategy-ssg-ssr-isr %}) 빌드 때 만든 HTML을 재사용한다. 데이터가 바뀌어도 HTML은 그대로다. `revalidatePath('/actions')`는 "그 HTML은 낡았으니 다시 만들어라"는 신호다.

```mermaid
flowchart LR
    A["할 일 추가"] --> D["데이터: 4개"]
    A --> Q{"revalidatePath?"}
    Q -->|호출함| N["HTML 다시 만듦<br/>4개 보임"]
    Q -->|안 함| O["저장된 HTML 그대로<br/>새로고침해도 3개"]
```

개발 모드에서는 매번 새로 그리기 때문에 새로고침하면 보인다. **개발할 때는 멀쩡하고 배포하면 안 보이는** 종류의 버그라 더 조심해야 한다. [스프링 캐시에서 목록 삭제를 빼먹었던 실험]({% post_url 2026-12-21-spring-cache-cacheable-ttl-evict-stampede %})과 같은 문제다.

### 5. 회원가입: 서버의 답을 화면에 보여 주기

이번에는 "이름이 너무 짧습니다" 같은 결과를 보여 줘야 한다. `useActionState`를 쓴다.

```tsx
const [state, formAction, isPending] = useActionState(signup, initialState);
```

| 값 | 뜻 |
|----|-----|
| `state` | 서버 함수가 돌려준 결과 |
| `formAction` | `<form action>`에 연결할 함수 |
| `isPending` | 처리 중이면 `true` |

```tsx
export async function signup(prevState: SignupState, formData: FormData): Promise<SignupState> {
    ...
    if (username.length < 2) return { success: false, message: '이름은 2글자 이상 입력해주세요.' };
    if (!email.includes('@')) return { success: false, message: '이메일 형식이 올바르지 않습니다.' };
    return { success: true, message: `${username}님, 가입을 환영합니다!` };
}
```

```text
("양", "a@b.c")      → 이름은 2글자 이상 입력해주세요.
("양독자", "abc")    → 이메일 형식이 올바르지 않습니다.
("양독자", "a@b.c")  → 양독자님, 가입을 환영합니다!
```

처리하는 1초 동안 버튼은 "처리 중..."으로 바뀌고 눌리지 않아 중복 제출도 막힌다.

### 6. 실패했는데 입력한 내용이 사라졌다

테스트하다 불편한 점을 발견했다. 이메일만 틀렸는데 **이름까지 지워졌다.**

React 19는 폼의 action이 끝나면 입력창을 비운다. 할 일 추가에서는 편했지만 회원가입 실패에서는 처음부터 다시 써야 한다. 실패할 때 입력값을 함께 돌려주고 기본값으로 넣으면 해결할 수 있다.

```tsx
// 예시 코드
return { success: false, message: '이메일 형식이 올바르지 않습니다.', values: { username, email } };

<input name="username" defaultValue={state.values?.username} />
```

이 부분은 실습 범위를 넘어서 실습 코드에는 넣지 않았다.

## 결과 (Result)

| 비교 | React + API | Server Actions |
|------|-------------|----------------|
| API 주소 만들기 | 필요 | Next.js가 처리 |
| 입력값 `useState` | 필요 | 0개 |
| 목록 갱신 | 다시 fetch | `revalidatePath` |
| JS가 꺼져 있을 때 | 동작 안 함 | 동작함 |
| 서버 검증 | 필요 | **똑같이 필요** |

| 실험 | 결과 |
|------|------|
| 공백만 입력 | 서버까지 도착, 검증에서 차단 |
| `revalidatePath` 없음 | 저장됐지만 새로고침해도 안 보임 |
| 검증 실패 후 입력창 | 비워짐 |
| 환경 | Next.js 16.4.6, React 19.3.1, 배포 빌드 |

코드가 짧아진 만큼 요청과 캐시가 눈에 안 보이게 됐다. 편리한 기능일수록 **안에서 무엇이 오가는지** 한 번은 열어 봐야 한다.

## 더 학습하면 좋은 개념

- **`useOptimistic`** — 서버 응답을 기다리지 않고 화면을 먼저 바꾸는 훅. 할 일 추가가 즉시 반영되는 느낌을 준다.
- **`revalidateTag`** — 주소가 아니라 데이터 이름표로 여러 화면을 한꺼번에 갱신한다.
- **CSRF와 권한 확인** — Server Action도 공개된 POST 요청이다. 로그인한 사용자만 삭제할 수 있게 막는 방법이 필요하다.
- **점진적 향상(Progressive Enhancement)** — 기본 HTML로 먼저 동작하게 하고 JS로 편의를 더하는 설계 원칙.

## 참고 자료

- [Next.js - Forms](https://nextjs.org/docs/app/guides/forms)
- [Next.js - use server](https://nextjs.org/docs/app/api-reference/directives/use-server)
- [Next.js - revalidatePath](https://nextjs.org/docs/app/api-reference/functions/revalidatePath)
- [React - useActionState](https://react.dev/reference/react/useActionState)
- [React - form](https://react.dev/reference/react-dom/components/form)

---

**요약**
1. `'use server'` 함수를 `<form action>`에 연결해 API 주소와 `useState` 없이 할 일 추가와 삭제를 만들었고, JS를 꺼도 추가가 동작했다.
2. `revalidatePath`를 빼면 데이터는 저장되지만 정적 페이지가 그대로라 새로고침해도 보이지 않았다.
3. Server Action도 결국 공개된 POST 요청이므로 서버 검증이 필요하고, 실패 시 입력창이 비워지는 점도 처리해야 한다.
