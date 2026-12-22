---
layout: post
title: "결제 3초를 기다리게 하지 않는 법 — 202 Accepted와 상태 조회로 만든 비동기 결제"
date: 2026-12-18 10:47:00 +0900
categories: [Java]
tags: [java, spring, async, completablefuture, http]
mermaid: true
---

## 들어가며 (Situation)

[앞 글]({% post_url 2026-12-18-spring-async-thread-pool-self-invocation %})에서 `@Async`로 알림을 다른 스레드에 맡겼다. 알림은 결과를 몰라도 되는 일이라 쉬웠다.

결제는 다르다. 외부 결제 시스템이 승인하는 데 3초가 걸리는데, 사용자는 **성공했는지 반드시 알아야** 한다. 기다리게 하기는 싫고, 결과는 알려 줘야 한다.

세탁소를 떠올리면 답이 보인다. 세탁소는 세탁이 끝날 때까지 손님을 세워 두지 않는다. **접수증**을 주고, 손님은 나중에 접수증 번호로 "다 됐나요?"라고 물어본다.

## 문제 상황 (Task)

만들어야 할 흐름은 이렇다.

1. 결제 요청이 오면 "접수됨" 상태로 저장하고 바로 응답한다.
2. 결제 시스템 호출은 뒤에서 한다.
3. 결과가 오면 저장된 상태를 바꾼다.
4. 사용자는 결제 번호로 상태를 확인한다.

여기서 지켜야 할 조건이 하나 있다. 뒤에서 도는 스레드가 결제를 찾을 때, **그 결제가 이미 DB에 저장돼 있어야** 한다.

## 해결 과정 (Action)

### 1. 상태를 세 개로 나누기

기다리지 않는다는 건 "아직 모름"이라는 순간이 생긴다는 뜻이다. 그래서 상태가 필요하다.

```mermaid
stateDiagram-v2
    [*] --> REQUESTED: 결제 접수
    REQUESTED --> COMPLETED: 승인됨
    REQUESTED --> FAILED: 거절됨
```

```java
public Payment(Long enrollmentId, int amount) {
    ...
    this.status = Status.REQUESTED;
}

public void finish(boolean approved) {
    this.status = approved ? Status.COMPLETED : Status.FAILED;
}
```

동기 방식에서는 성공 아니면 실패 두 가지면 충분했다. 비동기로 바꾸는 순간 **중간 상태**를 설계해야 한다.

### 2. 결제 시스템 호출은 비동기로

수업에서는 진짜 결제사 대신 3초를 기다리는 가짜 시스템을 썼다.

```java
@Async
public CompletableFuture<Boolean> approve(Long paymentId, int amount) {
    log.info("[결제 시스템] 승인 요청 - paymentId={}, amount={} (3초 소요)", paymentId, amount);
    Thread.sleep(3000);   // 예외 처리는 생략
    return CompletableFuture.completedFuture(!failMode);
}
```

### 3. 접수증을 주고 바로 돌려보내기

```java
@PostMapping
@ResponseStatus(HttpStatus.ACCEPTED)
public Payment pay(@RequestParam Long enrollmentId, @RequestParam int amount) {
    Payment payment = paymentService.start(enrollmentId, amount);      // 1. 접수 저장 (커밋까지 끝남)

    Long paymentId = payment.getPaymentId();
    paymentGateway.approve(paymentId, payment.getAmount())             // 2. 뒤에서 시작
            .thenAccept(approved -> paymentService.finish(paymentId, approved)); // 3. 끝나면 반영

    return payment;                                                    // 4. 기다리지 않고 응답
}
```

`thenAccept`는 "**결과가 오면 이걸 해 줘**"라고 예약하는 메서드다. `join()`과 비교하면 차이가 분명하다.

| 메서드 | 뜻 | 요청 스레드 |
|--------|-----|-------------|
| `join()` | 결과가 나올 때까지 여기서 기다린다 | 3초 묶임 |
| `thenAccept(할 일)` | 나오면 이 일을 해 달라고 맡기고 간다 | 바로 풀림 |

상태 코드는 **202 Accepted**다. "요청은 받았지만 아직 처리가 끝나지 않았다"는 뜻이라 접수증과 딱 맞는다. 200이나 201을 보내면 프론트엔드는 결제가 끝난 줄 안다.

### 4. 실행해서 순서 확인하기

```text
POST /payments?enrollmentId=1&amount=100000
202 {"paymentId":1, "status":"REQUESTED"}

GET /payments/1   (바로)      → REQUESTED
GET /payments/1   (3.4초 뒤)  → COMPLETED
```

```text
57.961 [exec-2 ] [결제] 결제 시작됨 - paymentId=1
57.979 [async-1] [결제 시스템] 승인 요청 - paymentId=1 (3초 소요)
00.988 [async-1] [결제 시스템] 승인 응답 - paymentId=1, 승인=true
00.991 [async-1] [결제] 결제 완료됨 - paymentId=1
```

접수는 요청 스레드(`exec-2`)가, 나머지는 `async-1`이 맡았다. 두 번째 요청으로 잰 응답 시간은 **5ms**였다. (첫 요청은 서버가 준비하는 시간이 섞여 274ms였다.)

거절 모드를 켜고 다시 결제했다.

```text
POST /payments?enrollmentId=2&amount=100000
202 {"paymentId":2, "status":"REQUESTED"}

GET /payments/2   (3.4초 뒤)  → FAILED
```

주의할 점이 보인다. **거절될 결제도 첫 응답은 202다.** 프론트엔드가 "202니까 성공"으로 처리하면 안 된다.

```mermaid
sequenceDiagram
    participant U as 사용자
    participant C as 컨트롤러
    participant DB as DB
    participant G as 결제 시스템 (async)
    U->>C: POST /payments
    C->>DB: REQUESTED 저장, 커밋
    C->>G: approve() 맡기기
    C-->>U: 202 접수됨 (수 ms)
    U->>C: GET /payments/1
    C-->>U: REQUESTED
    Note over G: 3초
    G->>DB: COMPLETED로 변경
    U->>C: GET /payments/1
    C-->>U: COMPLETED
```

사용자가 상태를 반복해서 물어보는 이 방식을 **폴링(polling)**이라고 한다.

### 5. 왜 컨트롤러에서 나눠 부를까

처음에는 "서비스 메서드 하나에 저장과 결제 호출을 같이 넣으면 더 깔끔하지 않나?" 싶었다. 하지만 그러면 문제가 생긴다.

`start()`에는 `@Transactional`이 붙어 있고, 메서드가 **끝나야** 커밋된다. 만약 그 안에서 비동기 호출을 하면 다른 스레드가 먼저 달려가 결제를 찾을 수 있다. 아직 커밋 전이니 그 스레드 눈에는 **없는 결제**다.

지금 코드는 `start()`가 끝나 커밋된 뒤에 `approve()`를 부른다. 순서가 코드 구조로 보장된다. 결제 시스템이 3초나 걸리는 지금은 문제가 드러나지 않겠지만, 응답이 아주 빠르면 가끔만 터지는 버그가 됐을 것이다.

또 한 가지, 외부 호출 3초 동안 트랜잭션을 열어 두지 않는다는 장점도 있다. 트랜잭션은 DB 연결을 붙잡고 있으므로 짧을수록 좋다.

### 6. 남은 구멍: 서버가 꺼지면?

맡긴 일은 **메모리**에만 있다. 3초를 기다리는 사이 서버가 꺼지면 결과를 반영할 코드도 함께 사라진다. DB에는 `REQUESTED`만 남고, 사용자는 "처리 중"을 영원히 본다.

이 문제는 [다음 글의 재시도와 스케줄러]({% post_url 2026-12-18-spring-retryable-scheduled-idempotency %})로 이어진다.

## 결과 (Result)

| 비교 | 동기로 기다렸다면 | 비동기 + 상태 조회 |
|------|-------------------|--------------------|
| 응답 시간 | 3초 이상 | **5ms** (두 번째 요청 측정) |
| 첫 응답의 의미 | 결제 결과 | 접수 사실 |
| 상태 코드 | 200 / 실패 코드 | 202 |
| 필요한 상태 | 완료, 실패 | 접수, 완료, 실패 |
| 프론트가 할 일 | 없음 | 결과 다시 조회 |
| 서버가 꺼지면 | 요청이 실패함을 앎 | `REQUESTED`로 남음 |

동기 열은 결제 시스템이 3초 걸린다는 조건에서 계산한 값이다. 실험은 복사본을 H2 메모리 DB에 연결해 진행했다.

비동기는 공짜가 아니었다. 응답이 빨라진 만큼 **중간 상태, 결과 조회, 실패 보완**이라는 숙제가 생긴다. 1초 안에 끝나는 일이라면 굳이 바꿀 이유가 없다.

## 더 학습하면 좋은 개념

- **SSE와 WebSocket** — 사용자가 계속 물어보는 대신 서버가 "끝났어요"라고 먼저 알려 주는 방법. 폴링의 다음 단계다.
- **웹훅(Webhook)** — 실제 결제사는 결과를 우리 서버 주소로 보내 준다. 결제 연동에서 꼭 만난다.
- **상태 머신(State Machine)** — 어떤 상태에서 어떤 상태로 갈 수 있는지 정해 두는 설계. 완료된 결제가 실패로 바뀌는 사고를 막는다.
- **트랜잭션 범위와 외부 호출** — 외부 API 호출을 트랜잭션 밖에 두어야 하는 이유. DB 연결 부족 장애의 흔한 원인이다.

## 참고 자료

- [MDN - 202 Accepted](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/202)
- [Java 21 - CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Spring Framework - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)

---

**요약**
1. 결제를 `REQUESTED`로 저장하고 202를 먼저 보낸 뒤 3초짜리 승인은 async 스레드에 맡겨, 응답을 5ms로 줄였다.
2. `thenAccept`로 결과가 오면 상태를 바꾸게 했고, 사용자는 결제 번호로 조회해 `COMPLETED`나 `FAILED`를 확인한다.
3. 저장이 커밋된 뒤에 비동기 호출을 시작해야 하며, 서버가 꺼지면 `REQUESTED`로 남는 문제는 따로 보완해야 한다.
