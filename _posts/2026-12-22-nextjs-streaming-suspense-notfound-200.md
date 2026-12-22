---
layout: post
title: "없는 포켓몬인데 상태 코드가 200이었다 — Next.js 스트리밍과 loading.tsx의 대가"
date: 2026-12-22 14:03:40 +0900
categories: [Frontend]
tags: [nextjs, streaming, suspense, not-found, http]
mermaid: true
---

## 들어가며 (Situation)

페이지 하나에 1초 걸리는 데이터와 3초 걸리는 데이터가 있다고 하자. 다 모일 때까지 기다리면 사용자는 3초 동안 빈 화면을 본다. 가장 느린 하나가 전체를 붙잡는 것이다.

중국집 코스 요리는 그렇게 나오지 않는다. 준비된 요리부터 먼저 나온다. 웹에서도 **준비된 부분부터 보내는 방식**이 있고, 이것을 **스트리밍**이라고 한다.

이번 실습은 두 가지다. 스트리밍 페이지를 만들고, React로 만들었던 [포켓몬 도감]({% post_url 2026-11-26-react-pokemon-useeffect-id-race-condition-ignore %})을 Next.js로 옮겼다. 그런데 둘이 만나는 곳에서 예상 못 한 결과가 나왔다.

## 문제 상황 (Task)

1. 느린 영역 두 개를 `Suspense`로 감싸 따로 나타나게 한다.
2. 포켓몬 도감을 `useState`와 `useEffect` 없이 만든다.
3. 없는 번호로 접속하면 404를 보여 준다.

## 해결 과정 (Action)

### 1. Suspense: 접시마다 따로 내보내기

```tsx
<p>이 문장은 바로 보인다.</p>

<Suspense fallback={<p>첫 번째 영역 불러오는 중...</p>}>
    <SlowBox label="빠른" delay={1000} />
</Suspense>
<Suspense fallback={<p>두 번째 영역 불러오는 중...</p>}>
    <SlowBox label="느린" delay={3000} />
</Suspense>
```

`Suspense`는 "안쪽이 준비될 때까지 `fallback`을 대신 보여 줘"라는 표시다.

효과를 확인하려고 같은 내용을 세 가지 방식으로 만들어, 실제 브라우저에서 글자가 보이기까지의 시간을 쟀다.

| 방식 | 첫 글자 | 제목 | 1초짜리 | 3초짜리 |
|------|---------|------|---------|---------|
| 아무것도 없음 | 3.3초 | 3.3초 | 3.3초 | 3.3초 |
| `loading.tsx`만 | **0.3초** ("불러오는 중") | 3.6초 | 3.6초 | 3.6초 |
| 영역별 `Suspense` | **0.4초** | **0.4초** | **1.6초** | 3.2초 |

전체가 끝나는 시간은 셋 다 비슷하다. 스트리밍은 서버를 빠르게 만드는 기술이 아니라 **사용자가 기다린다고 느끼는 시간**을 줄이는 기술이다.

`loading.tsx`는 페이지 전체를 `Suspense` 하나로 감싼 것과 같다. 빈 화면은 없애 주지만 제목까지 함께 기다린다. 영역별로 감싸야 준비된 순서대로 나온다.

### 2. 포켓몬 도감: 주소가 상태가 된다

```tsx
export default async function PokemonPage({ params }: Props) {
    const { id } = await params;
    // 주소 값은 사용자가 바꿀 수 있으므로 1 이상의 정수만 허용한다.
    if (!/^[1-9]\d*$/.test(id)) notFound();

    const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`);
    if (res.status === 404) notFound();
    if (!res.ok) throw new Error(`포켓몬 정보를 가져오지 못했습니다. (${res.status})`);
    const pokemon: Pokemon = await res.json();

    return (
        <>
            {pokemon.id > 1 && <Link href={`/fetching/pokemon/${pokemon.id - 1}`}>이전</Link>}
            <span> No.{pokemon.id} </span>
            <Link href={`/fetching/pokemon/${pokemon.id + 1}`}>다음</Link>
            <PokemonCard pokemon={pokemon} />
        </>
    );
}
```

번호를 `useState`가 아니라 **주소**에 뒀다. 버튼 대신 링크로 다음 주소에 간다.

| | React 버전 | Next.js 버전 |
|--|-----------|--------------|
| 현재 번호 | `useState(1)` | 주소 `/pokemon/1` |
| 데이터 요청 | `useEffect(…, [id])` | `await fetch` |
| 늦게 온 응답 처리 | `ignore` 플래그 | 직접 쓸 필요 없음 |
| 새로고침 | 1번으로 돌아감 | 보던 번호 유지 |

1번에서 "다음"을 눌러 2번(ivysaur)으로 간 뒤 새로고침해도 2번이 유지됐다.

정규식 검사를 넣은 건 [`/posts/0x1`이 1번 글로 열렸던 일]({% post_url 2026-12-01-nextjs-dynamic-route-params-searchparams-promise %}) 때문이다. 게다가 PokeAPI는 번호 대신 `pikachu` 같은 이름도 받는다. 검사하지 않으면 같은 포켓몬이 여러 주소로 열린다.

### 3. 404 화면인데 200 (시행착오)

없는 번호로 접속했다. 화면에는 "404 NOT FOUND"가 잘 나왔다. 그런데 상태 코드를 확인하니 달랐다.

```text
/routing/posts/100        → 404
/fetching/pokemon/9999    → 200
/fetching/pokemon/abc     → 200
```

둘 다 똑같이 `notFound()`를 불렀는데 게시글은 404, 포켓몬은 200이다.

차이는 폴더에 있었다. `fetching` 폴더에는 `loading.tsx`가 있고 `routing` 폴더에는 없다.

상태 코드는 편지 봉투에 적는 주소와 같다. **편지를 부치기 전에** 써야 한다. `loading.tsx`가 있으면 Next.js는 로딩 화면을 먼저 보낸다. 이때 봉투에 200을 적어 부친다. 뒤늦게 "그런 포켓몬은 없다"는 걸 알아도 이미 보낸 봉투는 고칠 수 없다.

```mermaid
sequenceDiagram
    participant B as 브라우저
    participant N as Next.js
    participant P as PokeAPI
    B->>N: /pokemon/9999
    N-->>B: 200 + 로딩 화면 먼저 전송
    N->>P: 9999번 있나요?
    P-->>N: 404
    N-->>B: 404 화면 내용 + noindex
    Note over B: 화면은 404<br/>상태 코드는 이미 200
```

공식 문서에도 같은 설명이 있다. 스트리밍이 시작된 뒤에는 상태 코드가 200으로 남고, 대신 `noindex` 태그를 넣는다. `noindex`는 검색엔진에 "이 페이지는 등록하지 마세요"라고 알리는 표시다. 응답을 열어 보니 9999번에는 있고 1번에는 없었다.

처음에는 `abc`가 정규식에서 걸리니 404일 거라고 생각했다. PokeAPI에 묻기도 전에 막히기 때문이다. 하지만 이것도 200이었다. 이 검사도 `loading.tsx`가 감싼 페이지 **안에서** 실행되기 때문이다.

### 4. 그럼 고쳐야 할까?

| 상황 | 판단 |
|------|------|
| 사람이 보는 화면 | 404 화면이 나오므로 문제없다 |
| 검색엔진 | `noindex`가 있어 등록되지 않는다 |
| 상태 코드로 판단하는 모니터링, 외부 프로그램 | 정상으로 오해한다 |

도감은 그대로 두기로 했다. 정확한 404가 꼭 필요한 페이지라면 `loading.tsx`를 두지 않고, 존재 여부를 먼저 확인한 뒤 느린 부분만 `Suspense`로 감싸면 된다.

## 결과 (Result)

| 항목 | 결과 |
|------|------|
| 제목이 보이기까지 | 3.3초 → 0.4초 (`Suspense` 적용) |
| 모든 내용이 보이기까지 | 3.3초 → 3.2초 (거의 같음) |
| 포켓몬 도감의 `useState` / `useEffect` | 0개 / 0개 |
| 없는 번호의 상태 코드 | 200 + `noindex` |
| 환경 | Next.js 16.4.6, 배포 빌드, Chrome |

시간은 한 번씩 측정한 값이고 1초와 3초는 일부러 넣은 지연이다.

빠르게 보여 주는 것과 정확한 상태 코드는 서로 바꾸는 관계였다. 먼저 보내면 나중에 고칠 수 없다. 화면만 봤다면 끝까지 몰랐을 차이라, 앞으로는 에러 화면을 만들 때 **상태 코드도 함께** 확인하려 한다.

## 더 학습하면 좋은 개념

- **HTTP 응답 구조** — 상태 줄과 헤더가 본문보다 먼저 전송된다는 사실. 이번 문제의 근본 원인이다.
- **스켈레톤 UI와 CLS** — `fallback`의 크기가 실제 내용과 다르면 화면이 덜컹거린다. 로딩 화면 설계의 핵심이다.
- **소프트 404(Soft 404)** — 내용은 404인데 상태 코드가 200인 페이지를 검색엔진이 부르는 말.
- **TTFB와 LCP** — "첫 응답"과 "주요 내용이 보인 시점"을 재는 지표. 스트리밍의 효과를 숫자로 말할 수 있다.

## 참고 자료

- [Next.js - loading.js](https://nextjs.org/docs/app/api-reference/file-conventions/loading)
- [Next.js - not-found.js](https://nextjs.org/docs/app/api-reference/file-conventions/not-found)
- [React - Suspense](https://react.dev/reference/react/Suspense)

---

**요약**
1. 느린 영역을 각각 `Suspense`로 감싸자 전체 시간은 같아도 제목이 3.3초 대신 0.4초에 보였다.
2. 포켓몬 번호를 주소에 담아 `useState`, `useEffect`, `ignore` 플래그 없이 도감을 만들었고 새로고침해도 번호가 유지됐다.
3. `loading.tsx`가 있으면 200을 먼저 보내므로, 뒤에서 `notFound()`를 불러도 화면만 404이고 상태 코드는 200으로 남는다.
