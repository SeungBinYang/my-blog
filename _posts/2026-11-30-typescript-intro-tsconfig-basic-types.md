---
layout: post
title: "10 + '20'이 1020이 되기 전에 막기 — TypeScript 첫 실습: tsc, tsconfig, 기본 타입과 any/unknown"
date: 2026-11-30 11:05:00 +0900
categories: [Frontend]
tags: [typescript, tsc, tsconfig, type-annotation, unknown]
mermaid: true
---

## 들어가며 (Situation)

React 다음 과정은 Next.js이고, 그 첫 단원은 TypeScript였다. 실습 폴더 `13_Next/01_typescript`에서 `npm`으로 `typescript`, `tsx`, `@types/node`를 설치하고 `tsconfig.json`을 만드는 것부터 시작했다.

[JavaScript의 동적 타입]({% post_url 2026-11-17-javascript-dynamic-typing-typeof %})을 배울 때 "변수에 아무 값이나 들어간다"는 게 편하면서도 불안했는데, 첫 파일 `hello.ts`가 바로 그 지점을 짚었다.

## 문제 상황 (Task)

```typescript
function js(a: any, b: any) {
  return a + b;
}

console.log('js 방식의 문제 :', js(10, '20'));
```

```text
js 방식의 문제 : 1020
```

숫자 덧셈을 기대했지만 `+`가 문자열 연결로 동작해 `1020`이 나왔다. 에러 없이 **틀린 값이 조용히** 나온다는 게 문제다. 이날 실습 목표는 다음이었다.

1. TS가 이런 실수를 **실행 전에** 어떻게 잡는지 확인한다.
2. 기본 타입(원시, 배열, 튜플, 객체), `any`/`unknown`, 함수 타입을 익힌다.

수업 코드에는 에러가 나는 줄이 주석 처리되어 있었다. 실습 폴더를 복사해 그 줄들을 살려 `tsc`가 실제로 어떤 메시지를 내는지 모았다.

## 해결 과정 (Action)

### 1. TS는 실행되지 않는다: tsc가 번역한다

수업 주석은 "브라우저와 node.js는 TS를 이해하지 못해서 tsc로 JS로 번역 후 사용한다"였다. `npx tsc`를 실행하자 `dist/` 아래에 `.js`가 생겼고, 내용을 보니 타입 표기만 깔끔하게 지워져 있었다.

```typescript
// hello.ts
function ts(a: number, b: number) : number {
  return a + b;
}
```

```javascript
// dist/00_intro/hello.js
function ts(a, b) {
    return a + b;
}
```

타입은 **번역 시점에만 존재하고 실행 결과에는 남지 않는다.** 그래서 타입 검사는 실행 전에 한 번 하는 것이다.

```mermaid
flowchart LR
    A[".ts 원본"] --> B{"tsc 타입 검사"}
    B -->|에러 있음| C["에러 출력<br/>(기본값: JS는 그래도 생성)"]
    B -->|통과| D[".js (타입 제거)"]
    C --> D
    D --> E["node / 브라우저 실행"]
```

### 2. tsconfig.json: 꼭 필요한 옵션만

수업용 `tsconfig.json`은 `tsc --init`이 만드는 긴 파일에서 필요한 것만 남긴 형태였다.

| 옵션 | 값 | 의미 |
|------|----|------|
| `target` | `es2022` | 변환 결과 JS 문법 버전 |
| `module` | `nodenext` | import/export 방식, Node.js 기준 |
| `moduleDetection` | `force` | 모든 파일을 독립 모듈로 취급 (파일끼리 변수명이 겹쳐도 OK) |
| `rootDir` / `outDir` | `./` / `./dist` | 원본 위치 / 결과물 위치 |
| `strict` | `true` | null 체크, 암묵적 any 금지 등 엄격 검사 |
| `types` | `["node"]` | `console`, `process` 같은 Node 타입 사용 |

`moduleDetection: force`가 왜 필요한지는 이날 실습 파일을 다 만든 뒤 이 값을 `auto`로 바꿔 보고 알았다.

```text
02_alias/01_type-alias.ts(8,6): error TS2300: Duplicate identifier 'User'.
03_union-intersection/01_union.ts(14,6): error TS2300: Duplicate identifier 'User'.
04_generic/01_generic.ts(10,10): error TS2451: Cannot redeclare block-scoped variable 'test'.
```

수업 파일들은 `import`/`export`가 없어서, `auto`에서는 모두 **하나의 전역 공간을 공유하는 스크립트**로 취급된다. 그래서 파일마다 만든 `type User`, `test`가 서로 부딪혔다. `force`로 되돌리자 에러가 0개가 됐다.

### 3. 함정 하나: 파일을 지정하면 tsconfig를 안 읽는다

에러 실험용 파일 하나만 검사하려고 `npx tsc zz/e1.ts`를 실행했더니 이런 메시지가 나왔다.

```text
error TS5112: tsconfig.json is present but will not be loaded if files are specified on commandline. Use '--ignoreConfig' to skip this error.
```

`tsc`에 파일 이름을 주면 `tsconfig.json`을 무시한다. 이 프로젝트의 TypeScript는 7.0.2인데, 설정이 조용히 무시되는 대신 아예 에러로 알려 준다. 그래서 단일 파일 실험은 `--ignoreConfig --strict` 등 옵션을 직접 주고 실행했다.

```bash
npx tsc --ignoreConfig --noEmit --strict --target es2022 --module nodenext --types node zz/e1.ts
```

### 4. 주석 처리된 에러를 살려 보기

| 코드 | tsc 메시지 |
|------|-----------|
| `ts(10, '20')` | TS2345: Argument of type 'string' is not assignable to parameter of type 'number'. |
| `let age = 20; age = 'twenty';` | TS2322: Type 'string' is not assignable to type 'number'. |
| `person = [20, 'r']` (`[string, number]` 튜플) | TS2322 두 개 (위치마다 하나씩) |
| `menu.id = 2` (`readonly id`) | TS2540: Cannot assign to 'id' because it is a read-only property. |
| `menu.price = 2000` | TS2339: Property 'price' does not exist on type ... |
| `menu.email.length` (`email?`) | TS18048: 'menu.email' is possibly 'undefined'. |
| `function f(x) {...}` | TS7006: Parameter 'x' implicitly has an 'any' type. |

정리하면 다음과 같다.

- `let age = 20`은 타입을 안 적었지만 **타입 추론**으로 `number`가 됐다. 그래서 문자열 대입이 막혔다.
- 튜플은 길이와 **위치별 타입**이 고정이라 순서를 바꾸면 양쪽 다 에러다.
- 선택 속성 `email?`의 실제 타입은 `string | undefined`였다. 에러 메시지의 타입 표기에도 `email?: string | undefined`로 나온다.
- 매개변수에 타입을 빼면 `strict`가 암묵적 any를 막는다.

### 5. 같은 실수, 다른 시점

에러가 있는 파일을 그냥 실행하면 어떻게 될까. `tsx`는 타입 검사 없이 타입만 지우고 바로 실행한다.

```bash
npx tsx zz/e1.ts
```

```text
1020
...
console.log(menu.email.length);
                       ^
TypeError: ...
```

`ts(10, '20')`은 그대로 `1020`을 찍었고, `menu.email.length`는 **실행 중에** 터졌다. 같은 코드를 `tsc`로 검사하면 둘 다 실행 전에 잡힌다. 그리고 `tsc`도 기본 설정에서는 에러가 있어도 `dist/zz/e1.js`를 만들어 냈다. 타입 에러는 "알려 주는 것"이지 "막는 것"이 아니라는 점이 의외였다. (`noEmitOnError` 옵션으로 막을 수 있다.)

### 6. any vs unknown

```typescript
let test : any = 'hi';
test = 20;
// test.toUpperCase();  → 컴파일 통과, 실행 시 에러

let test2 : unknown = 'hi';
if(typeof test2 === 'string') {
  console.log(test2.toUpperCase());   // HI
}
```

`any`에 숫자를 넣고 `toUpperCase()`를 부르는 코드는 `tsc`를 통과했지만, 실행하자 `TypeError: a.toUpperCase is not a function`이 났다. `unknown`은 `typeof` 확인 없이 쓰면 `TS18046: 'test2' is of type 'unknown'.`으로 막혔고, `if` 안에서는 `string`으로 좁혀져 `HI`가 출력됐다.

| | any | unknown |
|---|-----|---------|
| 아무 값 대입 | O | O |
| 확인 없이 사용 | O (검사 포기) | X (컴파일 에러) |
| 쓰는 곳 | 가능하면 쓰지 않음 | `res.json()` 결과처럼 모양을 모르는 값 |

### 7. 함수 타입

```typescript
function add(a: number, b: number) : string {
  return "a + b 의 결과 : " + (a + b);
}

const multiply = (a: number, b: number) : void => console.log(a * b);
```

반환 타입은 괄호 뒤 `: 타입`이다. `void`로 선언한 `multiply`의 결과를 `const r: number = multiply(1, 2)`로 받자 `TS2322: Type 'void' is not assignable to type 'number'.`가 나왔다. Java의 `void` 메서드 결과를 변수에 못 받는 것과 같은 느낌이었다.

## 결과 (Result)

| 항목 | JS / tsx 실행 | tsc 검사 |
|------|--------------|----------|
| `ts(10, '20')` | `1020` 출력 | TS2345 |
| `menu.email.length` | 실행 중 TypeError | TS18048 |
| `any.toUpperCase()` | 실행 중 TypeError | 통과 (검사 포기) |
| 수업 원본 전체 | 정상 실행 | 에러 0개 |
| 환경 | TypeScript 7.0.2, tsx 4.23.15, Node 24 | |

배운 점은 다음과 같다.

- TS의 가치는 **실행 전에** 실수를 보여 주는 데 있고, 타입은 번역 후 사라진다. 실행 도구(tsx)는 검사를 대신해 주지 않는다.
- `any`는 그 가치를 끄는 스위치다. 모르는 값은 `unknown`으로 받고 확인 후 쓴다.

## 더 학습하면 좋은 개념

- **타입 좁히기(Narrowing)** — `typeof`, `===`, `in` 등으로 union/unknown을 구체적 타입으로 좁히는 규칙.
- **`noEmitOnError`와 빌드 파이프라인** — 타입 에러가 있으면 결과물을 만들지 않게 하는 설정. Next.js 빌드가 타입 에러에서 멈추는 이유와 연결된다.
- **구조적 타이핑(Structural Typing)** — Java는 클래스 이름으로, TS는 모양(속성)으로 타입을 비교한다.
- **`strict`에 묶인 개별 옵션** — `strictNullChecks`, `noImplicitAny` 등이 각각 무엇을 잡는지.

## 참고 자료

- [TypeScript Handbook - The Basics](https://www.typescriptlang.org/docs/handbook/2/basic-types.html)
- [TypeScript Handbook - Everyday Types](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html)
- [TypeScript - TSConfig Reference](https://www.typescriptlang.org/tsconfig/)
- [TypeScript Handbook - Object Types (readonly, optional)](https://www.typescriptlang.org/docs/handbook/2/objects.html)
- [tsx 공식 문서](https://tsx.is/)

---

**요약**
1. `js(10, '20')`은 에러 없이 `1020`을 냈지만, 타입을 붙인 `ts(10, '20')`은 tsc에서 TS2345로 실행 전에 잡혔고, tsc 결과 JS에는 타입이 모두 지워져 있었다.
2. 추론된 타입, 튜플, readonly, 선택 속성, 암묵적 any를 깨뜨리는 줄을 살리자 각각 TS2322/TS2540/TS2339/TS18048/TS7006으로 막혔다.
3. `any`는 컴파일을 통과하고 실행 중 TypeError가 났고, `unknown`은 `typeof` 확인 전에는 사용 자체가 막혔다.
