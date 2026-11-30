---
layout: post
title: "getFirst<T>는 빈 배열에서 undefined를 number라고 돌려줬다 — TypeScript 제네릭 함수와 타입 추론"
date: 2026-11-30 12:17:30 +0900
categories: [Frontend]
tags: [typescript, generic, type-inference, type-parameter]
mermaid: true
---

## 들어가며 (Situation)

TypeScript 첫날 마지막 단원은 제네릭이었다. Java에서 [`List<BookDTO>` 같은 제네릭]({% post_url 2026-10-07-java-generic-type-parameter-wrapper %})을 이미 써 봤기 때문에 문법은 익숙했다. 수업 주석도 "Java에서의 `List<MemberDTO>`와 같은 의미"라고 설명했다.

```typescript
/*
  Generic (제네릭)

  기본 문법
  function 함수명<T> (value : T) : T {}
  - 함수 호출 시 전달되는 값에 따라 T 가 결정이 된다.
*/
```

## 문제 상황 (Task)

[기본 타입과 any/unknown]({% post_url 2026-11-30-typescript-intro-tsconfig-basic-types %})을 배운 뒤라 이런 의문이 들었다.

- "무엇이든 받는 함수"라면 `any`로 쓰면 되지 않나? 제네릭은 무엇이 다른가?
- `test<number>(10)`처럼 타입을 적는 것과 `test('raccoon')`처럼 안 적는 것은 어떻게 다른가?
- 배열의 첫 요소를 꺼내는 `getFirst<T>`는 정말 안전한가?

## 해결 과정 (Action)

### 1. 수업 코드

```typescript
function test<T>(value : T) : T {
  return value;
}

// 타입 주석으로 타입을 명시
const num = test<number>(10);
// 타입 추론으로 전달되는 값을 통해 TS 가 타입을 추론
const str = test('raccoon');

type Member = {
  id : number,
  name : string
}

const memberList : Member[] = [
  {id : 1, name : 'raccoon'},
  {id : 2, name : 'tiger'}
];

function getFirst<T>(list : T[]) : T {
  return list[0];
}

console.log(getFirst<Member>(memberList));
```

```text
{ id: 1, name: 'raccoon' }
```

### 2. any와의 차이: 입력과 출력이 "연결"된다

`T`는 호출할 때 정해지는 **타입 변수**다. `test<T>(value: T): T`는 "들어온 타입 그대로 나간다"는 약속이다.

```mermaid
flowchart LR
    A["test('raccoon')"] --> B["T = 'raccoon' 추론"]
    B --> C["반환 타입도 같은 T"]
    D["any 버전<br/>(v: any): any"] --> E["반환은 그냥 any<br/>입력 정보 사라짐"]
```

`any`로 만들면 무엇을 넣든 결과는 `any`라서 [앞 글]({% post_url 2026-11-30-typescript-intro-tsconfig-basic-types %})처럼 검사가 꺼진다. 제네릭은 무엇이든 받으면서도 **결과의 타입을 잃지 않는다.**

그 연결이 진짜인지 틀린 호출로 확인했다.

```typescript
const num = getFirst<number>(['a']);
```

```text
error TS2322: Type 'string' is not assignable to type 'number'.
```

`T`를 `number`로 정했으니 매개변수는 `number[]`가 되고, 문자열 배열은 들어갈 수 없다.

### 3. 명시 vs 추론, 그리고 const와 let

`test('raccoon')`처럼 `<>`를 생략하면 TS가 인자를 보고 `T`를 정한다. 추론 결과를 확인하려고 `tsc --declaration`으로 타입 선언 파일(`.d.ts`)을 뽑아 봤더니, `const`로 받을 때와 `let`으로 받을 때가 달랐다.

```typescript
export declare const s = "raccoon";
export declare let s2: string;
export declare const n: number;
```

| 코드 | 변수의 타입 |
|------|-----------|
| `const s = test('raccoon')` | `"raccoon"` (리터럴 타입) |
| `let s2 = test('raccoon')` | `string` (넓혀짐) |
| `test<number>(10)` | `number` (명시) |

`const`는 다시 대입할 수 없으니 값 그 자체가 타입이 되고, `let`은 나중에 다른 문자열이 들어올 수 있으니 `string`으로 넓혀진다. 대부분은 추론에 맡기고, 추론이 원하는 것과 다를 때만 `<타입>`을 적으면 된다.

### 4. 제약 없는 T로는 아무것도 못 한다 (시행착오)

"무엇이든 받는다"면 길이도 구할 수 있을 것 같아 이렇게 써 봤다.

```typescript
function len<T>(v: T) { return v.length; }
```

```text
error TS2339: Property 'length' does not exist on type 'T'.
```

`T`에 `number`가 올 수도 있으니 TS는 `length`를 허용하지 않는다. "무엇이든"이라서 오히려 **확실히 아는 것이 없다.** 이럴 때 쓰는 것이 `<T extends { length: number }>` 같은 제약이고, [Java의 bounded type]({% post_url 2026-10-07-java-generic-bounded-type-wildcard %})과 같은 개념이다.

### 5. getFirst의 빈틈: 빈 배열

`getFirst`의 반환 타입은 `T`다. 그런데 빈 배열이면 `list[0]`은 `undefined`다.

```typescript
function getFirst<T>(list: T[]): T { return list[0]; }
const n = getFirst<number>([]);
console.log(n.toFixed());
```

```bash
npx tsc --ignoreConfig --noEmit --strict --types node zz/g.ts
npx tsx zz/g.ts
```

```text
tsc : 에러 없음
tsx : TypeError: Cannot read properties of undefined (reading 'toFixed')
```

`strict`를 켜도 **통과했고, 실행하자 터졌다.** TS는 기본 설정에서 배열 인덱스 접근 결과를 요소 타입(`T`)으로 본다. 매번 `undefined`를 검사하게 하면 너무 번거롭기 때문이다. `noUncheckedIndexedAccess` 옵션을 추가하자 바로 잡혔다.

```bash
npx tsc --ignoreConfig --noEmit --strict --noUncheckedIndexedAccess --types node zz/g.ts
```

```text
error TS2322: Type 'T | undefined' is not assignable to type 'T'.
```

이 옵션을 켜면 `list[0]`의 타입이 `T | undefined`가 되어, 반환 타입을 `T | undefined`로 바꾸거나 빈 배열을 따로 처리해야 한다. 타입을 붙였다고 모든 실행 오류가 사라지는 건 아니고, **어디까지 검사할지도 설정**이라는 걸 알게 됐다.

### 6. 결과 JS에서 T는 사라진다

```javascript
// dist/04_generic/01_generic.js
function test(value) {
    return value;
}
const num = test(10);
const str = test('raccoon');
...
function getFirst(list) {
    return list[0];
}
```

`<T>`, `<number>`, `<Member>`, `type Member` 모두 지워졌다. 실행 중에 "T가 무엇인지" 알 방법은 없다는 점은 Java의 타입 소거(type erasure)와 비슷하다.

## 결과 (Result)

| 실험 | tsc | 실행 |
|------|-----|------|
| `getFirst<Member>(memberList)` | 통과 | `{ id: 1, name: 'raccoon' }` |
| `getFirst<number>(['a'])` | TS2322 | - |
| 제약 없는 `v.length` | TS2339 | - |
| `getFirst<number>([]).toFixed()` (기본 strict) | **통과** | TypeError |
| 같은 코드 + `noUncheckedIndexedAccess` | TS2322 (<code>T &#124; undefined</code>) | - |
| 환경 | TypeScript 7.0.2, tsx 4.23.15, Node 24 | |

배운 점은 다음과 같다.

- 제네릭은 "아무거나"가 아니라 **"호출할 때 정해지는 하나의 타입"**이다. 그래서 입력과 출력이 연결되고, `any`와 달리 검사가 유지된다.
- 타입 검사는 설정 범위 안에서만 동작한다. 배열 인덱스처럼 기본값이 느슨한 곳은 옵션으로 조일 수 있다.

## 더 학습하면 좋은 개념

- **제네릭 제약(`extends`)과 `keyof`** — `getProp<T, K extends keyof T>(obj: T, key: K)`처럼 객체의 키를 안전하게 다루는 패턴.
- **유틸리티 타입(`Partial`, `Pick`, `Omit`, `Record`)** — 제네릭으로 만든 내장 타입. DTO 변형을 짧게 표현한다.
- **`useState<T>`와 React 제네릭** — `useState<User | null>(null)`처럼 Next.js/React에서 바로 쓰게 될 형태.
- **`noUncheckedIndexedAccess`** — 배열·객체 인덱스 접근에 `undefined`를 포함시키는 옵션. 켜야 하는 프로젝트와 아닌 프로젝트의 기준.

## 참고 자료

- [TypeScript Handbook - Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [TypeScript Handbook - Everyday Types (Literal Types)](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html#literal-types)
- [TSConfig Reference - noUncheckedIndexedAccess](https://www.typescriptlang.org/tsconfig/#noUncheckedIndexedAccess)

---

**요약**
1. 제네릭 함수 `test<T>`, `getFirst<T>`는 호출 시점에 T가 정해져 입력과 출력의 타입이 연결되었고, 틀린 타입 배열을 넣자 TS2322로 막혔다.
2. 제약 없는 T에서는 `length` 같은 속성도 쓸 수 없었고, 결과 JS에서는 `<T>`와 타입 별칭이 모두 지워졌다.
3. `getFirst<number>([])`는 strict에서도 통과한 뒤 실행 중 TypeError가 났고, `noUncheckedIndexedAccess`를 켜자 `T | undefined` 에러로 미리 잡혔다.
