---
layout: post
title: "알림이 실패했는데 왜 결제까지 취소될까 — 스프링 이벤트로 결합은 끊었지만 롤백은 남았다"
date: 2026-12-17 11:08:00 +0900
categories: [Java]
tags: [java, spring, event, transaction, decoupling]
mermaid: true
---

## 들어가며 (Situation)

온라인 강의 사이트에서 결제가 끝나면 할 일이 이어진다.

1. 결제를 저장한다.
2. 수강을 승인한다.
3. 수강생에게 알림을 보낸다.

가장 쉬운 방법은 결제 코드가 수강 코드와 알림 코드를 차례로 부르는 것이다. 이번 수업은 일부러 그렇게 만든 뒤 무엇이 불편한지 확인하고, **스프링 이벤트**로 바꿔 보는 순서였다.

실험은 원본 DB를 건드리지 않으려고, 실습 코드를 복사해 메모리에서 도는 H2 데이터베이스로 실행했다.

## 문제 상황 (Task)

직접 호출하는 코드는 이렇다.

```java
private final PaymentRepository paymentRepository;
// 다른 컨텍스트에 대한 의존성
private final EnrollmentService enrollmentService;
private final NotificationSender notificationSender;

@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));

    enrollmentService.approve(enrollmentId);                     // 수강 직접 호출
    notificationSender.send(amount + "원 결제가 완료되었습니다.");   // 알림 직접 호출
    return payment;
}
```

읽기는 쉽지만 두 가지가 걸린다.

- **결제가 남의 일을 너무 많이 안다.** 포인트 적립이나 강사 알림이 추가될 때마다 결제 코드를 고쳐야 한다. 이런 상태를 **결합도가 높다**고 한다.
- **모두 한배를 탔다.** `@Transactional`은 "전부 성공하거나 전부 취소"를 보장한다. 알림도 그 안에 들어 있다.

알림 시스템을 고장 낸 뒤 결제해 봤다.

```text
POST /payments?enrollmentId=2&amount=100000
500 Internal Server Error

2번 결제 기록: 없음
2번 수강 상태: APPLIED (신청 상태 그대로)
```

문자 한 통을 못 보냈다고 **결제가 통째로 취소**됐다.

## 해결 과정 (Action)

### 1. 이벤트는 사내 방송이다

직접 호출이 담당자에게 일일이 전화하는 방식이라면, 이벤트는 **사내 방송**이다. 결제팀은 "결제가 완료됐습니다"라고 방송만 한다. 누가 듣는지는 몰라도 된다. 수강팀과 알림팀은 방송을 듣고 각자 할 일을 한다.

| 역할 | 스프링에서 | 비유 |
|------|-----------|------|
| 이벤트 | `PaymentCompletedEvent` | 방송 내용 |
| 발행 | `ApplicationEventPublisher` | 마이크 |
| 구독 | `@EventListener` | 방송을 듣는 사람 |

```mermaid
flowchart LR
    P["결제"] -->|"결제 완료됨"| E(("이벤트"))
    E --> A["수강 승인"]
    E --> B["수강생 알림"]
    E --> C["관리자 알림<br/>15만 원 이상만"]
```

### 2. 방송 내용 만들기

```java
public record PaymentCompletedEvent(Long paymentId, Long enrollmentId, int amount) {
}
```

이름이 과거형(Completed)인 것이 중요하다. "승인해라"라는 명령이 아니라 "완료됐다"는 **사실**을 알린다. 그 사실로 무엇을 할지는 듣는 쪽이 정한다.

결제 엔티티를 통째로 넘기지 않고 필요한 값 세 개만 담았다. 엔티티를 넘기면 수강과 알림이 결제의 내부 구조에 다시 묶이기 때문이다.

### 3. 발행하기

```java
private final PaymentRepository paymentRepository;
private final ApplicationEventPublisher eventPublisher;

@Transactional
public Payment pay(Long enrollmentId, int amount) {
    Payment payment = paymentRepository.save(new Payment(enrollmentId, amount));
    eventPublisher.publishEvent(
            new PaymentCompletedEvent(payment.getPaymentId(), enrollmentId, amount)
    );
    log.info("[결제] 결제하기 메서드 끝 (아직 커밋 전)");
    return payment;
}
```

`EnrollmentService`와 `NotificationSender`가 필드에서 사라졌다. 이제 결제는 수강과 알림이 있는지조차 모른다.

### 4. 구독하기

```java
@EventListener
@Order(1)
public void approve(PaymentCompletedEvent event) {
    enrollmentService.approve(event.enrollmentId());
}
```

```java
@EventListener
@Order(2)
public void notifyStudent(PaymentCompletedEvent event) { ... }

@EventListener(condition = "#event.amount() >= 150000")
@Order(3)
public void notifyAdmin(PaymentCompletedEvent event) { ... }
```

- 스프링은 **매개변수 타입**을 보고 어떤 방송을 듣는 메서드인지 안다.
- `@Order`는 실행 순서다. 숫자가 작을수록 먼저다.
- `condition`은 조건이 맞을 때만 실행한다. 15만 원 이상이면 관리자에게도 알린다.

15만 원을 결제한 로그다.

```text
[exec-2] PaymentService     : [결제] 결제 완료됨 - paymentId=1
[exec-2] EnrollmentService  : [수강] 수강 승인됨 - 트랜잭션=...PaymentService.pay
[exec-2] NotificationSender : [알림] 150000원 결제가 정상 완료 되었습니다~!
[exec-2] NotificationSender : [알림] [관리자] 고액 결제 - 결제 ID : 1 특별 관리
[exec-2] PaymentService     : [결제] 결제하기 메서드 끝 (아직 커밋 전)
```

관리자 알림을 추가하면서 결제 코드는 한 글자도 고치지 않았다. 첫 번째 문제인 결합은 풀렸다.

### 5. 그런데 롤백은 그대로였다 (시행착오)

이벤트로 나눴으니 알림이 실패해도 결제는 남을 거라고 기대했다. 다시 알림을 고장 내고 결제했다.

```text
POST /payments?enrollmentId=2&amount=100000
500 Internal Server Error

2번 결제 기록: 없음
2번 수강 상태: APPLIED
```

**직접 호출할 때와 결과가 완전히 같다.** 이유는 위 로그에 이미 있었다.

- 스레드가 모두 `exec-2`로 같다. 결제가 방송을 하면 **듣는 사람들이 일을 마칠 때까지 결제가 기다린다.**
- 수강 승인의 트랜잭션 이름이 `PaymentService.pay`다. 리스너가 결제의 트랜잭션 **안에서** 돌고 있다.
- "메서드 끝" 로그가 알림보다 뒤에 찍혔다.

이벤트라는 단어 때문에 "따로따로 나중에 실행된다"고 생각했는데, `@EventListener`는 기본적으로 **동기**다. 리스너의 예외는 `publishEvent()`를 부른 결제 메서드로 그대로 올라오고 전체가 롤백된다.

```mermaid
sequenceDiagram
    participant P as pay() 트랜잭션
    participant E as 수강 리스너
    participant N as 알림 리스너
    P->>P: 결제 저장
    P->>E: 이벤트
    E-->>P: 승인 완료
    P->>N: 이벤트
    N--xP: 예외!
    Note over P: 전부 롤백
```

## 결과 (Result)

| 비교 | 직접 호출 | `@EventListener` |
|------|-----------|------------------|
| 결제가 아는 다른 도메인 | 2개 (수강, 알림) | **0개** |
| 할 일 추가 시 결제 코드 수정 | 필요 | 불필요 |
| 실행 스레드 | 요청 스레드 | 요청 스레드 (같음) |
| 알림 실패 시 응답 | 500 | 500 (같음) |
| 알림 실패 시 결제 | 롤백 | 롤백 (같음) |

배운 점은 **코드의 결합과 실행의 결합은 다르다**는 것이다. 이벤트는 "누가 누구를 아는가"를 끊어 주지만 "함께 실패하는가"까지 바꿔 주지는 않는다. 그 문제는 [다음 글의 `@TransactionalEventListener`]({% post_url 2026-12-17-spring-transactionaleventlistener-after-commit-requires-new %})로 풀었다.

## 더 학습하면 좋은 개념

- **옵저버 패턴** — 스프링 이벤트의 바탕이 되는 디자인 패턴. 발행자와 구독자를 나누는 생각의 원형이다.
- **도메인 이벤트와 이벤트 스토밍** — "결제 완료됨"처럼 업무에서 일어난 사실을 먼저 찾고 시스템을 나누는 설계 방법.
- **바운디드 컨텍스트** — 결제, 수강, 알림을 서로 다른 영역으로 보는 기준. 무엇을 이벤트로 연결할지 판단하게 해 준다.
- **메시지 브로커(Kafka, RabbitMQ)** — 스프링 이벤트는 한 서버 안에서만 들린다. 서버가 여러 대로 나뉘면 필요한 다음 단계다.

## 참고 자료

- [Spring Framework - Standard and Custom Events](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html)
- [Spring Framework - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)

---

**요약**
1. 결제가 수강과 알림을 직접 부르던 코드를 이벤트 발행으로 바꿔, 결제가 아는 다른 도메인을 2개에서 0개로 줄였다.
2. `@Order`로 순서를, `condition`으로 조건을 정해 결제 코드 수정 없이 고액 결제 알림을 추가했다.
3. 그러나 `@EventListener`는 같은 스레드와 같은 트랜잭션에서 돌기 때문에, 알림이 실패하면 결제도 여전히 롤백됐다.
