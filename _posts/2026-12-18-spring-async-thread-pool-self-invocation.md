---
layout: post
title: "@Async를 붙였는데 4초가 걸렸다 — 스프링 비동기, 스레드 풀, self-invocation"
date: 2026-12-18 10:14:00 +0900
categories: [Java]
tags: [java, spring, async, thread-pool, completablefuture]
mermaid: true
---

## 들어가며 (Situation)

알림 한 통을 보내는 데 2초가 걸린다고 하자. 회원가입 버튼을 누른 사용자는 알림이 다 나갈 때까지 2초를 기다려야 할까? 사용자가 궁금한 건 가입 여부이지 알림 발송 여부가 아니다.

이럴 때 쓰는 것이 **비동기**다. 카페로 비유하면 이렇다.

- **동기**: 주문받은 직원이 커피까지 직접 만든다. 뒷사람은 계속 기다린다.
- **비동기**: 주문만 받고 제조는 뒤쪽 직원에게 넘긴다. 바로 다음 주문을 받는다.

여기서 직원 한 명이 **스레드**(일꾼) 하나이고, 뒤쪽 제조 직원들의 모임이 **스레드 풀**이다.

## 문제 상황 (Task)

스프링에서는 메서드에 `@Async`를 붙이면 된다고 배웠다. 확인할 질문은 네 가지였다.

1. 정말 빨라지는가?
2. 결과가 필요한 작업은 어떻게 받는가?
3. 실패하면 어떻게 되는가?
4. 일이 한꺼번에 몰리면 어떻게 되는가?

## 해결 과정 (Action)

### 1. 스위치 켜고 붙이기

```java
@EnableAsync
@SpringBootApplication
public class Section01Application { ... }
```

```java
@Async
public void sendAsync(String to) {
    sleep(2000);
    log.info("[알림] {} 에게 발송 완료", to);
}
```

`@EnableAsync`는 기능을 켜는 스위치다. 이게 없으면 `@Async`는 아무 효과 없는 글자일 뿐이다.

```text
동기   : 응답까지 2013ms    [exec-2 ] 홍길동 에게 발송 완료
비동기 : 응답까지 3ms       [async-1] 홍길동 에게 발송 완료
```

2013ms가 3ms가 됐다. 대괄호 안의 스레드 이름도 다르다. `exec-2`는 손님을 응대하는 직원이고 `async-1`은 뒤쪽 제조 직원이다. 알림이 빨라진 게 아니라 **기다리는 사람이 바뀐 것**이다. 알림은 여전히 2초 걸린다.

### 2. 결과가 필요하면 CompletableFuture

이메일과 문자를 둘 다 보내고 결과를 모아야 한다면 진동벨을 받아 두면 된다. `CompletableFuture`가 그 진동벨이다.

```java
CompletableFuture<String> email = notificationService.send("이메일", to);
CompletableFuture<String> sms = notificationService.send("문자", to);
String result = email.join() + ", " + sms.join();   // 결과가 나올 때까지 기다린다
```

```text
이메일 발송 완료, 문자 발송 완료 : 응답까지 2008ms
```

2초짜리 두 개를 했는데 4초가 아니라 2초다. `send()`를 부르는 순간 두 일꾼이 **동시에** 시작했고, `join()`은 둘 다 끝나기를 기다렸을 뿐이다.

순서를 `send → join → send → join`으로 쓰면 하나가 끝나야 다음을 시작하므로 다시 4초가 된다. 먼저 모두 맡기고 나중에 모으는 것이 핵심이다.

### 3. 실패는 아무도 모르게 지나간다

```java
@Async
public void sendWithError(String to) {
    sleep(500);
    throw new IllegalStateException(to + " 에게 알림 발송 실패");
}
```

```text
응답: 200 요청 성공 (예외는 콘솔 로그에만 남는다.)

[async-1] Unexpected exception occurred invoking async method: ...sendWithError(...)
java.lang.IllegalStateException: 홍길동 에게 알림 발송 실패
```

사용자는 성공 응답을 받았다. 예외가 났을 때 요청은 이미 끝나 있으니 전달받을 사람이 없다. 반환 타입이 `void`인 비동기 메서드는 **실패해도 로그에만 남는다.** 실패를 알아야 하는 일이라면 `CompletableFuture`로 받거나 따로 기록해야 한다.

### 4. 붙였는데 4초가 걸렸다 (시행착오)

이번 실습에서 가장 헷갈린 부분이다. 같은 클래스 안에서 `sendAsync`를 두 번 불렀다.

```java
public void sendTwice(String to) {
    sendAsync(to);
    sendAsync(to);
}
```

`sendAsync`에는 분명히 `@Async`가 붙어 있다. 그런데 결과는 이랬다.

```text
self-invocation : 응답까지 4016ms

[exec-6] [알림] 홍길동 에게 발송 완료
[exec-6] [알림] 홍길동 에게 발송 완료
```

일꾼 이름이 `async-`가 아니라 `exec-6`이다. 비동기가 전혀 동작하지 않았다.

이유는 스프링이 `@Async`를 처리하는 방식에 있다. 스프링은 내 객체 앞에 **비서(프록시)**를 세워 둔다. 밖에서 전화가 오면 비서가 받아 `@Async`를 확인하고 뒤쪽 직원에게 넘긴다. 하지만 사무실 안에서 내가 내 일을 직접 처리하면 비서를 거치지 않는다.

```mermaid
flowchart LR
    C["컨트롤러"] -->|"밖에서 호출"| P["프록시 (비서)"]
    P -->|"스레드 풀에 맡김"| A["async 스레드"]
    S["sendTwice()"] -->|"this.sendAsync()<br/>비서를 안 거침"| B["그냥 메서드 실행<br/>exec 스레드"]
```

이것을 **self-invocation(자기 호출) 문제**라고 한다. [AOP]({% post_url 2026-10-27-spring-aop-cross-cutting-advice %})와 `@Transactional`에서도 똑같이 생긴다. 해결은 비동기 메서드를 **다른 클래스로 옮겨** 밖에서 부르게 하는 것이다.

### 5. 한꺼번에 몰리면: 스레드 풀

뒤쪽 직원이 무한히 많을 수는 없다. 수업에서는 이렇게 정했다.

```yaml
spring:
  task:
    execution:
      thread-name-prefix: async-
      pool:
        core-size: 2         # 평소 일꾼
        queue-capacity: 10   # 대기표
        max-size: 4          # 바쁠 때 최대 일꾼
```

일이 들어왔을 때의 순서가 직관과 조금 다르다.

1. 평소 일꾼(2명)에게 준다.
2. 다 바쁘면 **대기표(10장)**를 준다.
3. 대기표까지 떨어져야 일꾼을 **4명까지** 늘린다.
4. 그래도 넘치면 **거절**한다.

처음에는 "바쁘면 바로 일꾼부터 늘리겠지"라고 생각했는데, 줄이 꽉 차기 전에는 늘리지 않는다. 숫자로 확인했다.

```text
10건 → 10건 접수, 0건 거절   (async-1, async-2 두 명만 일함)
20건 → 14건 접수, 6건 거절   (async-1 ~ async-4 네 명이 일함)
```

14는 일꾼 4명과 대기표 10장을 더한 값이다. 나머지 6건은 `TaskRejectedException`이 났다.

"거절이 싫으니 대기표를 무한히 주자"고 생각할 수 있다. 설정하지 않으면 실제로 일꾼 8명에 대기표가 무제한이다. 그러면 거절은 없지만 줄이 끝없이 길어지고, 그만큼 메모리를 쓰며, 서버가 꺼지면 대기 중이던 일이 모두 사라진다. **한계를 정해 두면 문제가 일찍 드러난다.**

## 결과 (Result)

| 실험 | 응답 시간 | 일한 스레드 |
|------|-----------|-------------|
| 동기 1건 | 2013ms | `exec` |
| `@Async` 1건 | **3ms** | `async-1` |
| `CompletableFuture` 2건 | 2008ms (순서대로면 4초) | `async-1`, `async-2` |
| 같은 클래스에서 `@Async` 2번 호출 | **4016ms** | `exec` (비동기 실패) |

| 한 번에 맡긴 일 | 접수 | 거절 |
|-----------------|------|------|
| 10건 | 10 | 0 |
| 20건 | 14 | 6 |

환경은 Spring Boot 4.2.0, Java 21이다.

비동기가 잘 됐는지는 응답 시간보다 **로그의 스레드 이름**이 정확히 알려 준다. `async-`가 안 보이면 비동기가 아니다.

## 더 학습하면 좋은 개념

- **프록시 기반 AOP** — `@Async`, `@Transactional`, `@Cacheable`이 모두 같은 원리다. 한 번 이해하면 같은 함정을 전부 피할 수 있다.
- **거절 정책(RejectedExecutionHandler)** — 넘친 일을 버릴지, 요청한 쪽이 직접 할지 정한다. 서비스 성격에 따라 답이 다르다.
- **가상 스레드(Virtual Thread)** — Java 21에 정식으로 들어온 가벼운 스레드. 기다리는 시간이 긴 작업에서 풀 크기 고민을 줄여 준다.
- **우아한 종료(Graceful Shutdown)** — 서버를 끌 때 대기 중인 작업을 마저 끝내게 하는 설정.

## 참고 자료

- [Spring Framework - Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Boot - Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Java 21 - ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Java 21 - CompletableFuture](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)

---

**요약**
1. `@Async`로 2초짜리 알림을 다른 스레드에 맡기자 응답이 2013ms에서 3ms로 줄었고, `CompletableFuture`로 두 작업을 동시에 처리했다.
2. 같은 클래스 안에서 부르면 프록시를 거치지 않아 비동기가 동작하지 않고 4016ms가 걸렸다.
3. 스레드 풀은 기본 일꾼, 대기열, 최대 일꾼 순서로 차며, 20건을 맡기자 4 + 10 = 14건만 접수되고 6건은 거절됐다.
