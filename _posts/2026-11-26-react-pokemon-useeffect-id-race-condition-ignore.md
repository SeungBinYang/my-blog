---
layout: post
title: "다음 버튼을 빠르게 두 번 눌렀더니 '불러오는 중...'에서 멈췄다 — 포켓몬 도감으로 본 경쟁 상태와 ignore 플래그"
date: 2026-11-26 10:46:00 +0900
categories: [Frontend]
tags: [react, useeffect, fetch, race-condition, cleanup]
mermaid: true
---

## 들어가며 (Situation)

React 마지막 실습은 종합 문제인 포켓몬 도감(`07_pokemon.jsx`)이었다. 지금까지 배운 것을 한 화면에 다 쓴다.

| 배운 것 | 도감에서 쓰는 곳 |
|---------|------------------|
| state | 현재 번호 `id`, 받아 온 데이터 `pokemon` |
| event | 이전/다음 버튼 |
| useEffect | `id`가 바뀔 때마다 다시 요청 `[id]` |
| props | 받아 온 데이터를 `PokemonCard`에 전달 |
| 반복 렌더링 | 타입 목록 |

API는 키 없이 쓸 수 있는 [PokeAPI](https://pokeapi.co)이고, `https://pokeapi.co/api/v2/pokemon/1`이 1번 포켓몬 정보다.

## 문제 상황 (Task)

TODO는 네 개였다.

1. `id`가 바뀔 때마다 포켓몬 정보를 요청한다. 의존성 배열 `[id]`.
2. 이전/다음 버튼으로 `id`를 1씩 바꾼다. (`prev` 사용)
3. `pokemon.types.map`으로 타입 이름을 출력한다.
4. `let ignore = false`를 만들고 정리 함수에서 `ignore = true`로 바꿔 **이전 요청의 결과를 무시**한다.

수업 시간에는 1, 2번까지 작성했다. 주석에 4번이 필요한 이유가 한 줄 적혀 있었다.

> 버튼을 빠르게 누르면 이전 요청의 응답이 나중에 도착해 화면을 덮어쓸 수 있다.

정말 그런지, 그리고 이미 들어 있는 `pokemon?.id === id` 조건으로 충분하지 않은지 확인하고 싶었다.

## 해결 과정 (Action)

### 1. 수업에서 작성한 코드

```javascript
export default function Pokemon() {

    const [id, setId] = useState(1);
    const [pokemon, setPokemon] = useState(null);

    // id 가 변경될 때마다 API 를 새롭게 호출해야 한다.
    // => 의존성 배열에 id 를 집어넣는다.
    useEffect(()=> {
        async function loadPokemon() {
            const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`);
            const json  = await res.json();
            setPokemon(json);
        }
        loadPokemon();
    }, [id])

    return (
        <>
            <h1>포켓몬 도감</h1>
            <button onClick={() => setId(prev => prev - 1)} disabled={id === 1}>이전</button>
            <span> No.{id} </span>
            <button onClick={() => setId(prev => prev + 1)}>다음</button>

            {pokemon?.id === id ? <PokemonCard pokemon={pokemon}/> : <h3>불러오는 중...</h3>}
        </>
    );
}
```

[fetch 실습]({% post_url 2026-11-26-react-useeffect-fetch-async-infinite-loop %})과 달라진 건 의존성 배열이 `[]`에서 `[id]`로 바뀐 것뿐이다. 버튼이 `id`를 바꾸면 리렌더링 후 effect가 새 `id`로 다시 요청한다. 1번 버튼에는 `disabled={id === 1}`로 0번 요청을 막았다.

### 2. TODO 3: 타입 목록

실습 폴더를 복사해 비어 있던 TODO 3을 채웠다.

```javascript
// 예시 코드 (TODO 3)
<p>
    타입: {pokemon.types.map(t => <span key={t.type.name}>{t.type.name} </span>)}
</p>
```

실제 API로 1번을 열자 화면은 이렇게 나왔다.

```text
bulbasaur
키: 0.7m / 몸무게: 6.9kg
타입: grass poison
```

API의 `height`, `weight`는 각각 데시미터, 헥토그램 단위라서 수업 코드처럼 10으로 나눠야 m, kg가 된다.

### 3. 응답 순서 뒤집기 실험 (시행착오)

실제 API는 응답이 빨라서 순서가 뒤집히는 상황을 손으로 재현하기 어렵다. 그래서 Playwright로 PokeAPI 요청을 가로채 **2번은 1.5초, 3번은 0.2초 뒤**에 가짜 응답을 주도록 했다. 그리고 1번 화면에서 `다음`을 빠르게 두 번 눌렀다.

```text
[ignore 없음, 수업 코드 그대로]
0.4초 뒤 : No.3 | stub-3 카드
2.4초 뒤 : No.3 | 불러오는 중...      ← 계속 이 상태
응답 도착 순서 : 1 → 3 → 2
```

예상은 "3번 화면이 2번 데이터로 덮어써진다"였는데 결과는 달랐다. **로딩 문구에서 영원히 멈췄다.**

이유는 `pokemon?.id === id` 조건이다. 늦게 온 2번 응답이 `setPokemon`으로 state를 덮었고, 화면의 `id`는 3이니 `2 === 3`이 거짓이 되어 로딩 문구가 나온다. 3번 데이터는 이미 덮여 사라졌고 `id`는 더 바뀌지 않으니 effect도 다시 안 돈다. 이 조건은 **잘못된 카드를 보여 주는 것은 막았지만, 잘못된 데이터가 state에 들어가는 것은 막지 못했다.**

```mermaid
sequenceDiagram
    participant U as 사용자
    participant E2 as effect (id=2)
    participant E3 as effect (id=3)
    participant API as PokeAPI
    participant S as pokemon state
    U->>E2: 다음 클릭 → id=2
    E2->>API: 요청 2 (느림)
    U->>E3: 다음 클릭 → id=3
    E3->>API: 요청 3 (빠름)
    API-->>S: 응답 3 → setPokemon(3) ✅
    API-->>S: 응답 2 → setPokemon(2) ❌ 덮어씀
    Note over S: id=3, pokemon.id=2<br/>→ "불러오는 중..." 고정
```

### 4. TODO 4: 정리 함수로 ignore 켜기

```javascript
// 예시 코드 (TODO 4)
useEffect(()=> {
    let ignore = false;
    async function loadPokemon() {
        const res = await fetch(`https://pokeapi.co/api/v2/pokemon/${id}`);
        const json  = await res.json();
        if (!ignore) setPokemon(json);
    }
    loadPokemon();
    return () => { ignore = true; };
}, [id])
```

`id`가 2에서 3으로 바뀌면, React는 새 effect를 실행하기 **직전에 이전 effect(id=2)의 정리 함수**를 부른다. 그 정리 함수가 바꾸는 `ignore`는 id=2 effect만의 지역 변수다. 늦게 도착한 2번 응답은 자기 클로저의 `ignore`가 `true`인 걸 보고 state를 건드리지 않는다.

```text
[ignore 있음]
0.4초 뒤 : No.3 | stub-3 카드
2.4초 뒤 : No.3 | stub-3 카드   ← 유지
콘솔     : arrived 1 ignore false / arrived 3 ignore false / arrived 2 ignore true
```

2번 응답은 똑같이 도착했지만 `ignore true`라서 버려졌다. 요청 자체를 취소하는 게 아니라 **결과를 무시**하는 방식이다.

## 결과 (Result)

| 조건 | 응답 순서 | 2.4초 뒤 화면 |
|------|-----------|---------------|
| 수업 코드 (`pokemon?.id === id`만) | 1 → 3 → 2 | "불러오는 중..." 고정 |
| + ignore 플래그 | 1 → 3 → 2 | stub-3 카드 유지 |
| 실제 API 1번 | - | bulbasaur, grass poison |
| 환경 | React 19.3.1, Vite 8, Playwright Chromium (요청 지연은 가짜 응답으로 재현) | |

배운 점은 다음과 같다.

- 비동기 요청은 **보낸 순서대로 돌아온다는 보장이 없다.** 의존성 배열에 값이 있는 effect에서 fetch 하면 늦게 온 이전 응답을 걸러 내야 한다.
- 정리 함수는 언마운트뿐 아니라 **effect가 다시 실행되기 직전**에도 불린다. 그 덕분에 "이 effect는 이제 낡았다"는 신호를 보낼 수 있다.

## 더 학습하면 좋은 개념

- **경쟁 상태(Race Condition)** — 여러 비동기 작업의 완료 순서에 따라 결과가 달라지는 문제. 검색창 자동완성에서도 똑같이 생긴다.
- **AbortController** — ignore가 결과만 버린다면, 이건 진행 중인 요청 자체를 취소한다. 네트워크 낭비까지 줄인다.
- **디바운스(Debounce)** — 버튼 연타나 입력마다 요청하지 않고, 멈춘 뒤 한 번만 요청하는 기법.
- **TanStack Query의 queryKey** — `['pokemon', id]`처럼 키 단위로 캐시하고, 오래된 응답 문제를 라이브러리가 처리한다.

## 참고 자료

- [React - useEffect (Fetching data with Effects)](https://react.dev/reference/react/useEffect#fetching-data-with-effects)
- [React - You Might Not Need an Effect (Fetching data)](https://react.dev/learn/you-might-not-need-an-effect#fetching-data)
- [PokeAPI Documentation](https://pokeapi.co/docs/v2)
- [MDN - AbortController](https://developer.mozilla.org/en-US/docs/Web/API/AbortController)

---

**요약**
1. 의존성 배열을 `[id]`로 두자 이전/다음 버튼으로 `id`가 바뀔 때마다 PokeAPI를 다시 요청해 도감이 동작했다.
2. 응답 순서를 1 → 3 → 2로 뒤집자 늦게 온 2번이 state를 덮어써서, 화면이 No.3에서 "불러오는 중..."으로 고정됐다.
3. 정리 함수에서 `ignore = true`로 바꾸자 이전 effect의 늦은 응답이 무시되어 3번 카드가 유지됐다.
