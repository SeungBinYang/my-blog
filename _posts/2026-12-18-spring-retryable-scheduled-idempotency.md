---
layout: post
title: "응답이 없다고 결제 실패일까 — @Retryable, 멱등성, @Scheduled로 메운 결제의 빈틈"
date: 2026-12-18 11:47:00 +0900
categories: [Java]
tags: [java, spring, retry, scheduled, idempotency]
mermaid: true
---

## 들어가며 (Situation)

[비동기 결제]({% post_url 2026-12-18-spring-async-payment-202-accepted-polling %})를 만들고 나니 불안한 질문이 남았다.

- 결제 시스템이 잠깐 응답하지 않으면?
- 결과를 기다리는 중에 우리 서버가 꺼지면?

이번 실습은 이 두 구멍을 메우는 내용이다. 친구에게 돈을 보내는 상황으로 생각하면 쉽다. 송금 버튼을 눌렀는데 화면이 멈췄다. **돈이 안 간 걸까, 갔는데 화면만 멈춘 걸까?** 무작정 다시 누르면 두 번 보낼 수 있다.

## 문제 상황 (Task)

핵심은 실패를 구분하는 것이다.

| 상황 | 의미 | 다시 하면? | 해야 할 일 |
|------|------|-----------|-----------|
| 카드 한도 초과 | 결제 시스템이 **거절**함 | 결과가 같다 | 재시도하지 않는다 |
| 응답 시간 초과 | 결과를 **모름** | 성공할 수 있다 | 재시도한다 |

시간 초과는 실패가 아니라 "모름"이다. 그래서 재시도할 때는 **두 번 결제되지 않게** 해야 하고, 끝까지 모르겠으면 함부로 실패라고 적지 않아야 한다.

## 해결 과정 (Action)

### 1. 바로 다시 하기: @Retryable

```java
@Async
@Retryable(includes = GatewayTimeoutException.class, maxRetries = 3, delay = 500, multiplier = 2)
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

| 속성 | 뜻 |
|------|-----|
| `includes` | 이 예외일 때만 다시 한다 (시간 초과만) |
| `maxRetries = 3` | 첫 호출을 빼고 3번 더, 최대 4번 호출 |
| `delay = 500` | 0.5초 쉬고 다시 |
| `multiplier = 2` | 쉬는 시간을 2배씩 늘림 (0.5초 → 1초 → 2초) |

쉬는 시간을 늘리는 이유는 상대를 배려하기 위해서다. 힘들어서 응답을 못 하는 시스템에 쉬지 않고 다시 요청하면 더 힘들어진다. 이 방법을 **지수 백오프**라고 부른다.

`@Retryable`은 스프링 프레임워크 7에 들어온 기능이라 별도 라이브러리가 필요 없었다. 대신 `@EnableResilientMethods`로 스위치를 켜야 한다.

처음 2번은 시간 초과가 나도록 해 두고 결제했다.

```text
57.851 [async-1] 승인 요청 - paymentId=1
58.857 [async-1] 결제 처리 (paymentId 당 한 번만 실행된다.) - 승인=true
58.857 [async-1] 응답 시간 초과
59.371 [async-1] 승인 요청 - paymentId=1        ← 약 0.5초 뒤
00.383 [async-1] 응답 시간 초과
01.394 [async-1] 승인 요청 - paymentId=1        ← 약 1초 뒤
02.417 [async-1] [결제] 결제 완료됨 - paymentId=1
```

세 번째에 성공했다. 사용자는 이미 202를 받았으니 이 과정을 모른다.

### 2. 두 번 결제되지 않는 이유: 멱등성

위 로그에서 이상한 점이 있다. 승인 요청은 **세 번** 갔는데 "결제 처리"는 **한 번**만 찍혔다. 게다가 첫 시도에서 승인은 이미 끝났고, 응답만 못 받은 것이었다. 만약 매번 결제됐다면 돈이 세 번 빠져나갔을 것이다.

```java
boolean approved = results.computeIfAbsent(paymentId, id -> {
    log.info("[결제 시스템] 결제 처리 (paymentId 당 한 번만 실행된다.) ...");
    return !rejectMode;
});
```

`computeIfAbsent`는 "이 번호의 기록이 **없을 때만** 처리하고, 있으면 저장된 결과를 돌려준다"는 뜻이다.

이렇게 같은 요청을 여러 번 보내도 결과가 한 번과 같은 성질을 **멱등성**이라고 한다. 엘리베이터 버튼이 좋은 예다. 열 번 눌러도 한 번만 온다. 여기서는 `paymentId`가 "같은 요청"임을 알아보는 열쇠, 즉 멱등 키다.

우리 쪽 상태 변경도 같은 원칙으로 바뀌었다.

```java
public void finish(boolean approved) {
    if (status != Status.REQUESTED) {
        return;   // 이미 끝난 결제는 건드리지 않는다
    }
    this.status = approved ? Status.COMPLETED : Status.FAILED;
}
```

**재시도는 멱등성이 있을 때만 안전하다.** 둘은 항상 한 세트로 생각해야 한다.

### 3. 거절은 재시도하지 않는다

```text
02.939 [async-2] 승인 요청 - paymentId=2
03.953 [async-2] 결제 처리 - 승인=false
03.955 [async-2] [결제] 결제 실패됨 - paymentId=2
```

승인 요청이 한 번뿐이다. 거절은 예외가 아니라 `false`라는 **정상적인 답**으로 돌아오기 때문에 `@Retryable`이 반응하지 않는다.

### 4. 재시도를 다 써도 안 되면

시간 초과를 10번으로 늘렸다. 4번의 호출로는 부족하다.

```text
04.578 승인 요청 → 시간 초과
06.106 승인 요청 → 시간 초과
08.127 승인 요청 → 시간 초과
11.144 승인 요청 → 시간 초과
12.155 [결제] 재시도 모두 실패 -> REQUESTED 로 두고 스케줄러가 다시 확인한다.
```

여기서 `FAILED`로 바꾸고 싶은 유혹이 생기지만 그러면 안 된다. 로그를 보면 결제 시스템은 첫 시도에서 **이미 승인**했다. 실패로 적으면 돈은 빠져나갔는데 수강은 못 하는 고객이 생긴다. 모르면 "모름" 상태로 둔다.

```java
.exceptionally(e -> {
    // 재시도를 다 써도 응답이 없다 = 결과를 모른다. 실패로 단정하지 않는다.
    log.warn("[결제] 재시도 모두 실패 ...");
    return null;
});
```

### 5. 나중에 확인하기: @Scheduled

`@Scheduled`는 정해진 간격마다 메서드를 실행하는 알람 시계다. 5초마다 "15초 넘게 `REQUESTED`인 결제"를 찾아 결제 시스템에 결과를 **물어본다**. 다시 결제하는 게 아니라 조회만 한다.

```java
@Scheduled(fixedDelay = 5000)
@Transactional
public void recheckRequestedPayments() {
    List<Payment> payments = paymentRepository.findByStatusAndRequestedAtBefore(
            Payment.Status.REQUESTED, LocalDateTime.now().minusSeconds(15)
    );
    for (Payment payment : payments) {
        Boolean approved = paymentGateway.findResult(payment.getPaymentId());
        payment.finish(Boolean.TRUE.equals(approved));
    }
}
```

```text
23.113 [scheduling-1] [결제 재확인] paymentId=3, 결제 시스템 기록=true -> COMPLETED
```

약 18초 만에 결제가 제자리를 찾았다. 코드에서 눈여겨본 부분은 두 가지다.

- **왜 15초인가?** 재시도가 끝나는 데 약 7.6초 걸렸다. 아직 재시도 중인 결제를 건드리지 않도록 넉넉하게 잡은 것이다.
- **왜 `Boolean.TRUE.equals(approved)`인가?** 기록이 없으면 `approved`가 `null`이다. `if (approved)`로 쓰면 `null`을 꺼내다 예외가 난다. 이 방식은 `null`이면 `false`가 되어 "요청이 도착하지 않았다 = 돈이 안 나갔다 = 실패"로 처리된다.

```mermaid
flowchart TD
    A["승인 요청"] --> B{"결과"}
    B -->|승인| C["COMPLETED"]
    B -->|거절| D["FAILED<br/>재시도 안 함"]
    B -->|시간 초과| E{"재시도 3번 남았나?"}
    E -->|예| A
    E -->|아니오| F["REQUESTED로 둠"]
    F --> G["스케줄러: 15초 뒤 결과 조회"]
    G -->|기록 있음| H["기록대로 완료/실패"]
    G -->|기록 없음| D
```

서버가 꺼지는 경우도 이 스케줄러가 맡는다. 상태가 메모리가 아닌 DB에 있으니, 다시 켜지면 남은 `REQUESTED`를 찾아낼 수 있다.

## 결과 (Result)

| 상황 | 승인 요청 | 실제 결제 처리 | 최종 상태 | 마무리한 곳 |
|------|-----------|----------------|-----------|-------------|
| 시간 초과 2번 | 3번 | **1번** | COMPLETED | 재시도 |
| 거절 | 1번 | 1번 | FAILED | 첫 호출 |
| 시간 초과 10번 | 4번 | **1번** | COMPLETED | 스케줄러 (약 18초 뒤) |

실험은 복사본을 H2 메모리 DB에 연결해 진행했다. (Spring Boot 4.2.0)

세 장치는 역할이 다르다. `@Retryable`은 **몇 초 안의 문제**, `@Scheduled`는 **그보다 긴 문제**를 맡고, 멱등성은 둘 다 안전하게 만드는 바탕이다.

한계도 있다. 재시도하는 동안 async 스레드 하나를 계속 붙잡으므로 장애가 길어지면 스레드가 모자랄 수 있다. 서버를 여러 대 띄우면 스케줄러도 여러 번 실행된다.

## 더 학습하면 좋은 개념

- **지터(Jitter)** — 재시도 간격을 조금씩 흩뜨려 많은 요청이 같은 순간에 몰리지 않게 한다.
- **서킷 브레이커(Circuit Breaker)** — 계속 실패하면 잠시 요청 자체를 끊는 차단기. 재시도의 부작용을 막아 준다.
- **Idempotency-Key 헤더** — 실제 결제 API들이 중복 결제를 막는 방식. 결제 연동 문서에서 바로 만나게 된다.
- **ShedLock** — 서버가 여러 대일 때 스케줄러를 한 대에서만 실행하게 하는 도구.

## 참고 자료

- [Spring Framework - Resilience Features](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Spring Framework - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [RFC 9110 - HTTP Semantics (Idempotent Methods)](https://www.rfc-editor.org/rfc/rfc9110.html)

---

**요약**
1. 시간 초과만 골라 0.5초, 1초, 2초 간격으로 재시도하게 해 일시적 장애를 사용자 모르게 넘겼다.
2. 승인 요청이 3~4번 가도 `paymentId`를 멱등 키로 써서 실제 결제는 한 번만 처리됐다.
3. 끝까지 응답이 없으면 실패로 단정하지 않고 `REQUESTED`로 두고, 스케줄러가 결과를 조회해 약 18초 뒤 `COMPLETED`로 마무리했다.
