---
layout: post
title: "로그엔 승인됐다는데 DB는 그대로였다 — @TransactionalEventListener와 REQUIRES_NEW"
date: 2026-12-17 11:27:00 +0900
categories: [Java]
tags: [java, spring, event, transaction, requires-new]
mermaid: true
---

## 들어가며 (Situation)

[앞 글]({% post_url 2026-12-17-spring-event-publisher-eventlistener-decoupling %})에서 결제, 수강, 알림을 이벤트로 나눴다. 코드는 깔끔해졌지만 알림이 실패하면 결제까지 취소되는 문제는 남았다.

이번에는 리스너의 어노테이션을 `@TransactionalEventListener`로 바꿔 **결제가 확정된 뒤에** 나머지 일을 하도록 만들었다.

먼저 자주 나올 단어를 정리해 둔다.

| 단어 | 뜻 | 비유 |
|------|-----|------|
| 트랜잭션 | 전부 성공하거나 전부 취소되는 작업 묶음 | 장바구니 결제 한 번 |
| 커밋 | 묶음을 확정해 DB에 남김 | 계산대에서 결제 완료 |
| 롤백 | 묶음을 없던 일로 함 | 결제 취소 |

자세한 내용은 [트랜잭션과 커밋]({% post_url 2026-10-13-mysql-transaction-commit-rollback %})에서 다뤘다.

## 문제 상황 (Task)

원하는 동작은 이렇다.

- 결제가 커밋된 뒤에 수강을 승인하고 알림을 보낸다.
- 알림이 실패해도 결제와 수강 승인은 남는다.
- 결제가 롤백되면 수강 승인도 알림도 하지 않는다.

수업 코드 주석에는 이런 경고가 있었다.

> AFTER_COMMIT 리스너에서 `@Transactional(REQUIRED)` 메서드를 호출하면 변경 내용이 DB에 반영되지 않는다. 예외도 나지 않고 조용히 사라진다.

"조용히 사라진다"는 말이 정말인지 직접 보고 싶었다.

## 해결 과정 (Action)

### 1. 어노테이션 하나로 실행 시점 바꾸기

결제 서비스는 그대로 두고 리스너만 바꿨다.

```java
@TransactionalEventListener
public void notifyStudent(PaymentCompletedEvent event) {
    notificationSender.send(event.amount() + "원 결제 완료!");
}
```

`@TransactionalEventListener`는 방송을 들어도 바로 움직이지 않고 **트랜잭션의 결과를 기다린다.** 언제 움직일지는 `phase`로 고른다.

| phase | 실행 시점 | 어울리는 일 |
|-------|-----------|-------------|
| `AFTER_COMMIT` (기본값) | 커밋 성공 뒤 | 알림, 후속 처리 |
| `AFTER_ROLLBACK` | 롤백된 뒤 | 실패 기록 |
| `AFTER_COMPLETION` | 어느 쪽이든 끝난 뒤 | 자원 정리 |
| `BEFORE_COMMIT` | 커밋 직전 | 함께 확정돼야 하는 일 |

### 2. 알림 실패가 결제를 막지 않는다

알림을 고장 내고 2번 수강을 결제했다.

```text
POST /payments?enrollmentId=2&amount=100000
200 {"paymentId":2, "status":"COMPLETED"}
```

```text
[결제] 결제 완료됨 - paymentId=2
[결제] 결제하기 메서드 끝 (아직 커밋 전)
TransactionSynchronization.afterCompletion threw exception
java.lang.IllegalStateException: 알림 시스템 장애로 알림을 보내지 못했습니다.
```

지난번에는 500이었던 요청이 200이 됐다. 순서도 바뀌었다. "메서드 끝"이 먼저 찍히고 그 뒤에 리스너가 실행된다. 알림의 예외는 로그에만 남고 사용자에게는 전달되지 않았다.

### 3. 그런데 수강 승인이 안 됐다

알림 문제는 풀렸는데, 수강 상태를 조회해 보니 이상했다.

```text
1번 수강: APPLIED
2번 수강: APPLIED
```

알림이 정상이었던 1번 결제마저 수강이 승인되지 않았다. 에러 로그는 없었다. 원인을 찾아보니 허무했다. 수업 때 어노테이션만 붙이고 **메서드 안을 비워 둔 채** 남겨 뒀던 것이다.

```java
@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
@Transactional(propagation = Propagation.REQUIRES_NEW)
public void approve(PaymentCompletedEvent event) {
    // TODO 3. 수강 승인하기
}
```

이벤트 방식의 단점을 제대로 겪은 셈이다. 직접 호출이었다면 `pay()`만 읽어도 승인 호출이 빠진 걸 알았을 텐데, 이벤트에서는 결제도 성공하고 리스너도 "정상 실행"되니 어디에도 이상 신호가 없다.

복사본에서 빈 곳을 채우고, 트랜잭션 설정을 바꿔 가며 세 가지를 비교했다.

```java
// 예시 코드
enrollmentService.approve(event.enrollmentId());
```

### 4. 실험 ① REQUIRES_NEW 없이

리스너에서 `@Transactional(REQUIRES_NEW)`를 뺐다.

```text
[결제] 결제하기 메서드 끝 (아직 커밋 전)
[수강] 수강 승인됨 - enrollmentId=1, 트랜잭션=...EnrollmentService.approve
[알림] 150000원 결제 완료!
```

로그만 보면 완벽하다. 하지만 DB를 조회하면 다르다.

```text
1번 수강: APPLIED   ← 승인 안 됨
```

**"승인됨" 로그가 찍혔는데 DB는 그대로다.** 주석의 경고가 사실이었다.

왜 그럴까? 계산대로 비유하면 이해가 된다. 이미 결제가 끝난 장바구니에 상품을 하나 더 넣은 것과 같다. 넣는 동작은 됐지만 그 장바구니로는 다시 계산하지 않는다.

- 결제 트랜잭션은 커밋됐지만, 쓰던 DB 연결은 아직 정리되기 전이다.
- `EnrollmentService.approve()`의 `@Transactional`은 기본값이 `REQUIRED`, 즉 "이미 있으면 거기에 참여"다.
- 그래서 **커밋이 이미 끝난** 트랜잭션에 참여한다. 다시 커밋해 줄 사람이 없으니 변경이 반영되지 않는다.

### 5. 실험 ② REQUIRES_NEW 붙이기

`REQUIRES_NEW`는 "있든 없든 **새 장바구니**를 꺼내라"는 뜻이다.

```text
[수강] 수강 승인됨 - enrollmentId=1, 트랜잭션=...EnrollmentEventListener.approve
```

```text
1번 수강: APPROVED
2번 수강: APPROVED   ← 알림이 실패했는데도 승인됨
```

로그의 트랜잭션 이름도 리스너 것으로 바뀌었다. 새 트랜잭션이 열리고 따로 커밋됐다는 증거다.

```mermaid
sequenceDiagram
    participant P as 결제 트랜잭션
    participant E as 수강 리스너
    participant N as 알림 리스너
    P->>P: 결제 저장, 이벤트 발행
    P->>P: 커밋 ✅
    P->>E: AFTER_COMMIT
    Note over E: 새 트랜잭션(REQUIRES_NEW)
    E->>E: 승인, 커밋 ✅
    P->>N: AFTER_COMMIT
    N--xN: 예외 → 로그만 남음
    Note over P,E: 이미 확정된 결제와 승인은 그대로
```

### 6. 실험 ③ 그냥 @Transactional만 붙이면?

`REQUIRES_NEW`를 빼고 `@Transactional`만 붙이자 **서버가 켜지지 않았다.**

```text
@TransactionalEventListener method must not be annotated with @Transactional
unless when declared as REQUIRES_NEW or NOT_SUPPORTED
```

스프링이 이 실수를 알고 시작할 때 막아 준다. 다만 실험 ①처럼 리스너에 아무것도 안 붙이고 안쪽 서비스에만 `@Transactional`이 있으면 막아 주지 못한다. 가장 조용한 실수가 그대로 통과한다.

## 결과 (Result)

알림이 고장 난 상태에서 결제한 결과를 비교했다.

| 방식 | 응답 | 결제 | 수강 승인 |
|------|------|------|-----------|
| 직접 호출 | 500 | 롤백 | 롤백 |
| `@EventListener` | 500 | 롤백 | 롤백 |
| `AFTER_COMMIT`만 | 200 | 저장 | **로그만 찍히고 저장 안 됨** |
| `AFTER_COMMIT` + `REQUIRES_NEW` | 200 | 저장 | **저장** |
| `AFTER_COMMIT` + `@Transactional` 기본값 | 서버 시작 실패 | - | - |

실험은 실습 코드 복사본을 H2 메모리 DB에 연결해 진행했다. (Spring Boot 4.2.0)

배운 점은 두 가지다.

- **로그는 "실행했다"는 증거이지 "저장됐다"는 증거가 아니다.** 결과는 DB를 조회해 확인해야 한다.
- 결제와 승인을 나눈 대가도 있다. 결제가 커밋된 직후 서버가 꺼지면 승인은 영영 실행되지 않는다. 결제만 있고 승인이 없는 데이터를 찾아 보완하는 장치가 따로 필요하다.

## 더 학습하면 좋은 개념

- **트랜잭션 전파(Propagation)** — `REQUIRED`, `REQUIRES_NEW`, `NOT_SUPPORTED`의 차이. 트랜잭션이 겹칠 때의 동작을 예측할 수 있게 된다.
- **커넥션 풀과 REQUIRES_NEW** — 새 트랜잭션은 DB 연결을 하나 더 쓴다. 요청이 몰리면 연결이 부족해질 수 있다.
- **아웃박스 패턴(Outbox)** — 이벤트를 DB에 함께 저장해 서버가 꺼져도 잃어버리지 않게 하는 방법.
- **최종적 일관성(Eventual Consistency)** — 결제와 승인이 잠깐 어긋나는 시간을 허용하는 설계. 무엇을 허용할지 정하는 기준이 된다.

## 참고 자료

- [Spring Framework - Transaction-bound Events](https://docs.spring.io/spring-framework/reference/data-access/transaction/event.html)
- [Spring Framework - Transaction Propagation](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative/tx-propagation.html)
- [Spring Javadoc - TransactionSynchronization](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/transaction/support/TransactionSynchronization.html)

---

**요약**
1. `@TransactionalEventListener`로 바꾸자 결제가 커밋된 뒤 리스너가 실행되어, 알림이 실패해도 결제는 200으로 남았다.
2. `REQUIRES_NEW` 없이 승인하면 "승인됨" 로그는 찍히지만 DB는 `APPLIED` 그대로였고, 붙이자 `APPROVED`로 저장됐다.
3. 이벤트는 빠진 처리가 에러 없이 숨어 버릴 수 있으므로, 로그가 아니라 DB 상태로 결과를 확인해야 한다.
