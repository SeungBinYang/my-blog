---
layout: post
title: "같은 객체 타입을 세 번 쓰지 않기 — TypeScript type 별칭, User | null 유니온, & 인터섹션"
date: 2026-11-30 12:17:00 +0900
categories: [Frontend]
tags: [typescript, type-alias, union-type, intersection-type, narrowing]
mermaid: true
---

## 들어가며 (Situation)

[TypeScript 첫 실습]({% post_url 2026-11-30-typescript-intro-tsconfig-basic-types %})에서 객체 타입을 변수 옆에 직접 적었다.

```typescript
let menu : {
  readonly id : number,
  name : string,
  email? : string,
} = {id : 1, name : 'raccoon'};
```

변수 하나라면 괜찮지만 같은 모양의 회원 객체가 여러 개면 이 블록을 매번 복사해야 한다. 다음 단원 `02_alias`의 주석이 바로 그 문제였다.

```typescript
/*
  문제사항
  - 같은 구조를 여러 곳에서 사용할 때 반복 작성
  - 구조가 변경되면 모든 곳을 찾아서 수정해야 한다.
*/
```

## 문제 상황 (Task)

이번 실습에서 다룬 질문은 세 가지였다.

1. 반복되는 객체 타입에 **이름**을 붙여 재사용하려면? → `type` 별칭
2. "로그인했으면 사용자, 아니면 없음"처럼 **둘 중 하나**인 값은? → 유니온 `|`
3. 두 타입의 속성을 **모두 가진** 타입은? → 인터섹션 `&`

수업 코드는 에러 없이 동작하는 버전이라, 일부러 틀리게 고친 코드로 각 문법이 무엇을 막는지 확인했다.

## 해결 과정 (Action)

### 1. type 별칭

```typescript
type User = {
  id : number,
  name : string,
  age : number
}

const user1 : User = {id : 1, name : 'raccoon', age : 20};
const user2 : User = {id : 2, name : 'tiger', age : 40};
```

`type 이름 = 타입`으로 선언하고, 변수에는 이름만 적는다. 구조가 바뀌면 `type User` 한 곳만 고치면 된다. Java로 치면 DTO 클래스를 하나 만들어 두고 타입으로 쓰는 것과 비슷하지만, `tsc` 결과물을 보니 차이가 있었다.

```javascript
// dist/02_alias/01_type-alias.js
const user1 = { id: 1, name: 'raccoon', age: 20 };
const user2 = { id: 2, name: 'tiger', age: 40 };
```

`type User`는 결과 JS에 **한 줄도 남지 않았다.** 클래스처럼 실행 중에 존재하는 것이 아니라, 검사할 때만 쓰는 이름표다.

### 2. 유니온: A 이거나 B

```typescript
let id : string | number | boolean;
id = 1;
id = 'user01';
id = true;
```

세 가지 대입 모두 통과했다. 그런데 유니온 값을 **쓸 때**는 제약이 생긴다. `string | number`인 변수에 `toUpperCase()`를 부르자 막혔다.

```typescript
let id: string | number = 1;
id.toUpperCase();
```

```text
error TS2339: Property 'toUpperCase' does not exist on type 'number'.
```

흥미로운 점은 메시지가 `string | number`가 아니라 `number`라고 말한다는 것이다. 바로 위에서 `1`을 대입했으니 TS가 지금 이 순간의 `id`는 `number`라고 좁혀서 본 것이다.

### 3. 가장 많이 쓰는 유니온: `User | null`

수업에서 강조한 패턴이다. 로그인 전에는 사용자가 없다.

```typescript
type User = {id : number, name : string}

function printUserName(user : User | null) : void {

  if(user === null) {
    console.log('로그인 해주세요!');
    return;
  }

  console.log(`${user.name} 님 환영합니다.`);
}

let loginUser : User | null = null;
printUserName(loginUser);
loginUser = {id : 1, name : 'raccoon'};
printUserName(loginUser);
```

```text
로그인 해주세요!
raccoon 님 환영합니다.
```

`if(user === null)` 검사를 지우고 바로 `user.name`을 쓰자 이렇게 막혔다.

```text
error TS18047: 'user' is possibly 'null'.
```

```mermaid
flowchart TD
    A["user : User | null"] --> B{"user === null ?"}
    B -->|Yes| C["user : null<br/>'로그인 해주세요!' 후 return"]
    B -->|No| D["user : User<br/>user.name 사용 가능"]
```

`return`으로 null인 경우를 먼저 빠져나가면, 아래 줄에서 `user`는 `User`로 좁혀진다. [JavaScript에서는 `typeof null`조차 `'object'`라서]({% post_url 2026-11-17-javascript-dynamic-typing-typeof %}) null을 놓치기 쉽고, null에 속성 접근을 하면 실행 중에 터진다. TS는 이 문제를 `strict`의 null 검사로 **작성 시점에** 강제로 처리하게 만든다.

### 4. 인터섹션: A 이면서 B

```typescript
type Person = {
  name : string,
  age : number
}

type Student = {
  school : string,
  salary : number
}

type StudentPerson = Person & Student;

// 예시 값은 블로그용으로 바꿨다
const sp : StudentPerson =
  {name : 'raccoon', age: 20, school : 'OO대', salary : 300000};
```

`&`로 합친 타입은 두 타입의 속성을 **전부** 가져야 한다. `salary`를 빼 보았다.

```text
error TS2322: Type '{ name: string; age: number; school: string; }' is not assignable to type 'Person & Student'.
  Property 'salary' is missing in type '{ name: string; age: number; school: string; }' but required in type 'Student'.
```

메시지가 `Student`에 필요한 속성이 빠졌다고 정확히 짚어 준다.

### 5. 이름이 헷갈렸던 지점 (시행착오)

처음엔 `|`가 "합치기"라는 수업 주석 때문에 `|`가 속성을 합치는 줄 알았다. 그런데 결과는 반대처럼 보였다.

| | 허용하는 **값** | 쓸 수 있는 **속성** |
|---|----------------|--------------------|
| <code>A &#124; B</code> | A 값도, B 값도 OK (범위 넓어짐) | 둘 다 가진 것만 (좁아짐) |
| `A & B` | A이면서 B인 값만 (범위 좁아짐) | A의 것 + B의 것 (넓어짐) |

"값의 집합"으로 보면 `|`는 합집합, `&`는 교집합이다. 속성 수는 그 반대로 움직인다. 이 차이를 더 확인하려고 같은 속성 이름이 **다른 타입**인 두 객체를 `&`로 합쳐 봤다.

```typescript
type A = { v: string };
type B = { v: number };
const x: A & B = { v: 'a' };
```

```text
error TS2322: Type 'string' is not assignable to type 'never'.
```

`v`가 string이면서 동시에 number인 값은 존재하지 않으니, TS는 그 타입을 `never`(가능한 값이 없음)로 만들었다. 교집합이 공집합이 된 것이다.

## 결과 (Result)

| 문법 | 확인한 것 | 막힌 실수 |
|------|-----------|-----------|
| `type User = {...}` | 결과 JS에 흔적 없음 | 구조 반복 작성 |
| <code>string &#124; number</code> | 대입은 자유, 사용은 좁혀진 타입 기준 | TS2339 |
| <code>User &#124; null</code> | null 검사 후 `User`로 좁혀짐 | TS18047 |
| `Person & Student` | 모든 속성 필수 | TS2322 (salary 누락) |
| 충돌하는 `&` | 속성 타입이 `never` | TS2322 |
| 환경 | TypeScript 7.0.2, tsx 4.23.15 | |

배운 점은 다음과 같다.

- `type`은 실행 코드가 아니라 **검사용 이름표**다. 그래서 공짜로 재사용할 수 있다.
- `| null`은 "값이 없을 수 있음"을 타입에 드러내는 방법이고, 쓰기 전에 검사를 강제한다.

## 더 학습하면 좋은 개념

- **interface vs type** — 객체 모양을 정의하는 또 다른 방법. 선언 병합, `extends` 등 차이가 있다.
- **판별 유니온(Discriminated Union)** — `{ status: 'success', data } | { status: 'error', message }`처럼 공통 필드로 분기. API 응답 상태를 다룰 때 쓴다.
- **옵셔널 체이닝 `?.`과 널 병합 `??`** — `User | null`을 짧게 다루는 JS 문법. [포켓몬 도감]({% post_url 2026-11-26-react-pokemon-useeffect-id-race-condition-ignore %})의 `pokemon?.id`가 그 예다.
- **`never` 타입** — 도달할 수 없는 분기를 표현하고, 모든 경우를 처리했는지 검사하는 데 쓴다.

## 참고 자료

- [TypeScript Handbook - Everyday Types (Type Aliases, Union Types)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook - Object Types (Intersection Types)](https://www.typescriptlang.org/docs/handbook/2/objects.html#intersection-types)

---

**요약**
1. `type User = {...}`로 객체 구조에 이름을 붙여 재사용했고, tsc 결과 JS에는 별칭이 전혀 남지 않았다.
2. `User | null`은 null 검사를 지우면 TS18047로 막혔고, `if (user === null) return` 이후에는 `User`로 좁혀져 `user.name`을 쓸 수 있었다.
3. `Person & Student`는 모든 속성이 필수라 `salary`를 빼면 에러가 났고, 같은 속성이 다른 타입이면 그 속성은 `never`가 됐다.
