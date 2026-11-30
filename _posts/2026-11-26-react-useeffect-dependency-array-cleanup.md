---
layout: post
title: "타이머를 숨겼는데 tick이 계속 찍혔다 — useEffect 의존성 배열 3가지와 정리 함수"
date: 2026-11-26 09:45:00 +0900
categories: [Frontend]
tags: [react, useeffect, dependency-array, cleanup, setinterval]
mermaid: true
---

## 들어가며 (Situation)

[state]({% post_url 2026-11-25-react-usestate-batching-prev-updater %})와 [반복 렌더링]({% post_url 2026-11-25-react-list-rendering-key-stray-attribute %})까지 배운 다음 주제는 `useEffect`였다. 수업 파일 `05_useEffect.jsx`의 첫 주석은 이렇게 시작한다.

```javascript
/*
    useEffect
    컴포넌트가 화면에 그려진 "이후"에 실행할 작업을 등록한다.
    (데이터 요청(Backend API 호출), 타이머 시작 등)

    useEffect(() => { 실행할 코드 }, [의존성 배열]);

    1. 의존성 배열 생략   : 렌더링 될 때마다 실행
    2. 빈 배열 []         : 처음 화면에 나타날 때(마운트) 한 번만 실행
    3. [값1, 값2]         : 마운트 + 배열 안의 값이 바뀌었을 때만 실행
*/
```

## 문제 상황 (Task)

TODO는 두 덩어리였다.

1. `EffectTest` 컴포넌트에 의존성 배열이 없는 것, `[]`, `[count]` 세 가지 effect를 만들고 버튼 클릭과 입력에 따라 콘솔을 비교한다.
2. `Timer` 컴포넌트에서 `setInterval`로 1초마다 시간을 바꾸고, **정리 함수 없이 먼저 토글해 본 뒤** 정리 함수를 추가한다.

수업 시간에는 1번을 채웠고 2번(TODO 4)은 비어 있었다. 그래서 2번은 실습 폴더를 복사해 직접 채워 넣고 비교했다.

## 해결 과정 (Action)

### 1. 세 가지 effect 작성

수업에서 작성한 코드다.

```javascript
useEffect(() => {
    console.log("백엔드에서 메뉴 전체조회 API 호출함!");
    console.log("[의존성 배열 없음.] 렌더링 이후에 시작");
})

useEffect(() => {
    console.log("[빈 배열.] 마운트 시 1번만 실행된다.");
}, [])

useEffect(() => {
    console.log("[count] 관리하는 count 가 바뀔 때만 실행된다..");
}, [count])

console.log("EffectTest 컴포넌트 렌더링!");
```

### 2. 콘솔 비교

Vite 개발 서버를 띄우고 Playwright로 페이지 진입 → `+ 1` 클릭 → 입력창에 `a` 입력 순서로 콘솔을 기록했다.

| 동작 | 렌더링 로그 | 배열 없음 | `[]` | `[count]` |
|------|:----------:|:---------:|:----:|:---------:|
| 처음 진입(마운트) | O | O | O | O |
| `+ 1` 클릭 | O | O | - | O |
| 입력창에 `a` 입력 | O | O | - | - |

두 가지가 눈에 띄었다.

- 모든 경우에 **`렌더링!` 로그가 effect 로그보다 먼저** 찍혔다. 주석의 "화면에 그려진 이후"가 그대로 확인됐다.
- 배열이 없는 effect는 입력 한 글자마다 실행됐다. 여기에 진짜 API 호출이 있었다면 **글자를 칠 때마다 메뉴 전체 조회 요청**이 나갔을 것이다.

### 3. 부모가 바뀌어도 실행된다

예상 못 한 로그도 있었다. 아래쪽 `타이머 토글` 버튼을 눌렀는데 위쪽 `EffectTest`의 `백엔드에서 메뉴 전체조회 API 호출함!`이 또 찍혔다.

```javascript
export default function Effect() {
    const [isShow, setIsShow] = useState(false);   // 토글 state는 부모에 있다
    return (
        <>
            <EffectTest/>
            <button onClick={() => setIsShow(!isShow)}>타이머 토글</button>
            {isShow && <Timer/>}
        </>
    );
}
```

토글 state는 부모 `Effect`에 있다. 부모가 리렌더링되면 자식 `EffectTest`도 다시 실행되고, 배열 없는 effect는 "렌더링될 때마다"이므로 같이 실행된다. **자기 state가 안 바뀌어도** 실행될 수 있다는 점에서 배열 생략이 더 위험해 보였다.

### 4. 정리 함수 없이 타이머 토글 (시행착오)

TODO 4 지시대로 먼저 정리 함수 없이 작성했다.

```javascript
// 예시 코드 (TODO 4를 직접 채운 버전, 정리 함수 없음)
useEffect(() => {
    setInterval(() => {
        console.log('tick');
        setTime(new Date().toLocaleTimeString());
    }, 1000);
}, []);
```

토글로 타이머를 보여 주고 3.2초 기다린 뒤 숨기고, 다시 3.2초를 기다렸다.

```text
보이는 동안 3.2초 : tick 3번
숨긴 뒤   3.2초 : tick 3번   ← 화면에 없는데 계속 돈다
다시 보여준 뒤 2초 : tick 4번   ← 1초에 2번
```

컴포넌트가 사라져도 `setInterval`은 브라우저에 등록된 타이머라서 React가 멈춰 주지 않는다. 다시 보여 주면 새 타이머가 하나 더 생겨, 이전 타이머와 합쳐 **1초에 tick 2번**이 됐다. 토글할 때마다 타이머가 쌓인다.

### 5. 정리 함수 추가

```javascript
// 예시 코드 (정리 함수 추가)
useEffect(() => {
    const timerId = setInterval(() => {
        console.log('tick');
        setTime(new Date().toLocaleTimeString());
    }, 1000);

    return () => {
        console.log('clean-up');
        clearInterval(timerId);
    };
}, []);
```

```text
보이는 동안 3.2초 : tick 3번
숨긴 뒤   3.2초 : clean-up 1번, tick 0번
```

effect가 함수를 return 하면 React는 그 함수를 보관했다가 **언마운트될 때, 또는 effect가 다시 실행되기 직전에** 부른다. 시작한 쪽(effect)과 끝내는 쪽(정리 함수)이 한 곳에 붙어 있어서, `timerId`도 클로저로 자연스럽게 공유된다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant R as React
    participant T as Timer 컴포넌트
    participant B as 브라우저 타이머
    U->>R: 토글 (보이기)
    R->>T: 렌더링 → 화면 반영
    R->>T: effect 실행
    T->>B: setInterval 등록
    B-->>T: 1초마다 tick
    U->>R: 토글 (숨기기)
    R->>T: 정리 함수 실행
    T->>B: clearInterval
    Note over B: 정리 함수가 없으면<br/>여기서도 계속 tick
```

### 6. StrictMode가 없어서 보인 것

`main.jsx`는 `<App />`을 `StrictMode` 없이 렌더링한다. 그래서 마운트 effect가 정확히 1번만 찍혔다. React 공식 문서에 따르면 개발 모드의 StrictMode는 effect를 **마운트 → 정리 → 마운트**로 한 번 더 실행해서 정리 함수 누락을 일부러 드러낸다. 이번 실험의 "숨긴 뒤에도 tick"을 StrictMode가 미리 잡아 주는 셈이다.

## 결과 (Result)

| 구분 | 실행 시점 | 측정 결과 |
|------|-----------|-----------|
| 배열 생략 | 모든 렌더링 후 | 클릭·입력·부모 토글마다 실행 |
| `[]` | 마운트 1번 | 진입 시 1번 |
| `[count]` | 마운트 + count 변경 | 클릭 시에만, 입력 시 X |
| 정리 함수 없음 | - | 숨긴 뒤 3.2초간 tick 3번, 재표시 후 1초에 2번 |
| 정리 함수 있음 | 언마운트 시 | 숨긴 뒤 tick 0번 |
| 환경 | React 19.3.1, Vite 8, Playwright Chromium | |

배운 점은 다음과 같다.

- 의존성 배열은 "언제 다시 실행할지"를 정하는 조건이다. 생략은 "항상"이라서, API 호출을 넣으면 렌더링 수만큼 요청이 나간다.
- effect가 **시작한 것은 effect가 끝내야** 한다. 타이머, 구독, 이벤트 리스너는 정리 함수와 짝으로 작성한다.

## 더 학습하면 좋은 개념

- **StrictMode의 effect 이중 실행** — 개발 모드에서 정리 함수 누락을 찾아 주는 장치. 왜 일부러 두 번 실행하는지 알면 콘솔 로그가 두 번 찍혀도 당황하지 않는다.
- **You Might Not Need an Effect** — 렌더링 중 계산으로 충분한 일을 effect로 하면 렌더링이 한 번 더 일어난다. effect를 줄이는 기준을 다룬다.
- **클로저와 stale state** — `setInterval` 안에서 `time`을 직접 읽으면 처음 값만 보인다. `prev` 함수와 클로저의 관계.
- **`useRef`로 타이머 id 보관** — 버튼으로 타이머를 멈춰야 할 때 id를 렌더링 사이에 유지하는 방법.

## 참고 자료

- [React - useEffect](https://react.dev/reference/react/useEffect)
- [React - Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)
- [React - Lifecycle of Reactive Effects](https://react.dev/learn/lifecycle-of-reactive-effects)
- [React - StrictMode](https://react.dev/reference/react/StrictMode)
- [MDN - setInterval()](https://developer.mozilla.org/en-US/docs/Web/API/Window/setInterval)

---

**요약**
1. 콘솔 비교 결과 배열 생략은 모든 렌더링(부모 리렌더링 포함), `[]`는 마운트 1번, `[count]`는 count가 바뀔 때만 effect가 실행됐고, 항상 렌더링 로그 다음에 실행됐다.
2. 정리 함수 없이 타이머를 숨기면 tick이 계속 찍혔고, 다시 보여 주면 타이머가 쌓여 1초에 2번 실행됐다.
3. effect에서 `clearInterval`을 하는 함수를 return 하자 언마운트 시 정리 함수가 실행되어 tick이 멈췄다.
