---
layout: post
title: "API 오류는 0건인데 결제는 실패하고 있었다 — 메트릭을 어디서 셀지 정하는 법"
date: 2026-12-22 12:22:00 +0900
categories: [Java]
tags: [java, spring, micrometer, metrics, aop]
mermaid: true
---

## 들어가며 (Situation)

[Actuator]({% post_url 2026-12-22-spring-actuator-health-metrics-loggers %})를 달자 숫자 64종류가 공짜로 나왔다. 그런데 정작 궁금한 질문에는 답이 없었다.

- **결제 쪽** API만 따로 보면 얼마나 느린가?
- 외부 결제 시스템은 몇 초 걸리는가?
- 오늘 결제는 몇 건 **실패**했는가?

기본 메트릭은 "요청이 몇 번 왔는가"는 알지만 "결제"가 무엇인지는 모른다. 그래서 우리 서비스에 맞는 숫자를 직접 세기로 했다. 도구는 스프링이 내부에서 쓰는 **Micrometer**다.

## 문제 상황 (Task)

가게에서 손님을 센다고 생각해 보자. 정문에서 세면 전체 손님 수를 알지만 무엇을 샀는지는 모른다. 계산대에서 세면 구매는 알지만 구경만 한 손님은 모른다. **어디서 세느냐에 따라 보이는 것이 다르다.**

수업의 질문도 같았다. "무엇을, 어디서 셀 것인가?"

먼저 쓸 도구 두 가지를 정리했다.

| 도구 | 세는 것 | 비유 |
|------|---------|------|
| `Counter` | 횟수 | 손에 든 계수기 |
| `Timer` | 횟수 + 걸린 시간 | 스톱워치 |

여기에 **태그**를 붙인다. 태그는 숫자에 붙이는 이름표다. `domain=payment`, `status=409`처럼 붙여 두면 나중에 원하는 것만 골라 볼 수 있다.

## 해결 과정 (Action)

### 0. 컨트롤러에 직접 쓰면 안 될까?

처음 떠오르는 방법은 컨트롤러마다 시간 재는 코드를 넣는 것이다. 수업에서도 그렇게 시작하려다 주석으로 남겼다.

```java
// Timer.Sample timer = Timer.start(meterRegistry);
```

API가 20개면 같은 코드를 20번 써야 하고, 새 API에 빠뜨리면 그 API만 안 보인다. 그래서 모두가 지나가는 길목을 찾았다.

```mermaid
flowchart LR
    R["요청"] --> I["① Interceptor<br/>모든 API"]
    I --> C["컨트롤러"]
    C --> S["② AOP<br/>*Service 메서드"]
    S --> D["④ 도메인 코드<br/>결제 결과"]
    C --> G["② AOP<br/>외부 시스템"]
    C -.예외.-> X["③ ControllerAdvice<br/>오류"]
```

### 1. 모든 API: Interceptor

[인터셉터]({% post_url 2026-10-29-spring-mvc-interceptor-posthandle-null-modelandview %})는 모든 웹 요청의 앞뒤에서 실행된다. 정문에 세워 둔 사람이다.

```java
@Override
public boolean preHandle(HttpServletRequest request, HttpServletResponse response, Object handler) {
    request.setAttribute(SAMPLE , Timer.start(meterRegistry));   // 스톱워치 시작
    return true;
}

@Override
public void afterCompletion(HttpServletRequest request, HttpServletResponse response, Object handler, Exception ex) {
    ...
    Timer timer = Timer.builder("lms.api")
            .tag("domain", StringUtils.unqualify(method.getBeanType().getPackageName()))
            .tag("api", request.getMethod() + " " + request.getAttribute(HandlerMapping.BEST_MATCHING_PATTERN_ATTRIBUTE))
            .tag("status", String.valueOf(response.getStatus()))
            .register(meterRegistry);
    ((Timer.Sample) request.getAttribute(SAMPLE)).stop(timer);   // 정지, 기록
}
```

도메인 이름은 컨트롤러가 있는 패키지의 마지막 단어로 정했다. `com.wanted.lms.payment`면 `payment`다.

결제 한 번과 조회 한 번 뒤의 결과다.

```text
lms.api?tag=domain:payment
COUNT = 2, api = [POST /payments, GET /payments/{paymentId}]
```

`/payments/1`이 아니라 `/payments/{paymentId}`로 기록된 점이 중요하다. 실제 번호를 태그로 쓰면 결제가 100만 건일 때 이름표도 100만 종류가 생겨 메모리를 잡아먹는다. **태그에는 종류가 정해진 값만** 넣는다. 번호나 이메일은 안 된다.

### 2. 서비스와 외부 시스템: AOP

결제의 마무리(`finish`)는 웹 요청이 아니라 `@Async` 스레드에서 실행된다. 정문에 선 인터셉터에게는 보이지 않는다. 그래서 메서드 자체를 감싸는 [AOP]({% post_url 2026-10-27-spring-aop-around-order-exception %})를 썼다.

```java
@Around("within(com.wanted.lms..*Service)")
public Object command(ProceedingJoinPoint joinPoint) throws Throwable { ... }

@Around("@annotation(externalSystem)")
public Object external(ProceedingJoinPoint joinPoint, ExternalSystem externalSystem) throws Throwable { ... }
```

위쪽은 이름이 `Service`로 끝나는 클래스의 모든 메서드를 감싼다. 아래쪽은 직접 만든 이름표 `@ExternalSystem`이 붙은 메서드만 감싼다.

```java
@Async
@ExternalSystem("payment-gateway")
public CompletableFuture<Boolean> approve(Long paymentId, int amount) { ... }
```

두 메서드가 함께 쓰는 기록 코드는 이렇다.

```java
Timer.Sample sample = Timer.start(meterRegistry);
String exception = "none";
try {
    return joinPoint.proceed();          // 원래 메서드 실행
} catch (Throwable e) {
    exception = e.getClass().getSimpleName();
    throw e;                             // 다시 던진다
} finally {
    sample.stop(Timer.builder(name).tags(tags).tags("exception", exception).register(meterRegistry));
}
```

`throw e`를 빠뜨리면 측정 코드가 예외를 삼켜서 **실패가 성공으로 바뀐다.** 재는 코드는 원래 동작을 바꾸면 안 된다.

```text
lms.command?tag=domain:payment
COUNT = 2, command = [start, finish]

lms.external?tag=system:payment-gateway
COUNT = 1, TOTAL_TIME = 3.007
```

`finish`가 잡혔고, 결제 시스템이 3초 걸린다는 사실도 숫자로 나왔다. 결제 API 자체는 0.014초(2건 합계)였으니, **API만 봤다면 3초를 영영 몰랐을 것**이다.

### 3. 오류: ControllerAdvice

앞 글에서 정원 초과가 500으로 세어지던 문제를 여기서 고쳤다. 예외를 알맞은 상태 코드로 바꾸고 동시에 센다.

```java
HttpStatus status = switch (e) {
    case IllegalStateException ignored -> HttpStatus.CONFLICT;      // 409
    case NoSuchElementException ignored -> HttpStatus.NOT_FOUND;    // 404
    default -> HttpStatus.INTERNAL_SERVER_ERROR;                    // 500
};
meterRegistry.counter("lms.api.errors",
        "domain", domain,
        "status", String.valueOf(status.value()),
        "exception", e.getClass().getSimpleName()).increment();
```

```text
정원 초과        → 409 (전에는 500)
없는 수강 결제   → 404

lms.api.errors              → COUNT = 2, status = [404, 409]
lms.api.errors?tag=status:500 → 404 (그런 기록 없음)
```

마지막 줄이 처음엔 고장처럼 보였다. 카운터는 **처음 셀 때 만들어지기** 때문에, 500 오류가 한 번도 없었다면 메트릭 자체가 없다. 여기서 404는 좋은 소식이다.

한 가지 조심할 점은 `IllegalStateException`을 모두 409로 바꾼다는 것이다. 라이브러리 내부에서 난 진짜 오류까지 409로 숨을 수 있으니, 실제 서비스라면 `CapacityExceededException`처럼 전용 예외를 만드는 편이 안전하다.

### 4. 결제 실패: 아무도 못 보는 실패

결제 시스템을 거절 모드로 바꾸고 결제했다.

```text
POST /payments        → 202 (API는 성공)
3초 뒤 결제 상태       → FAILED

lms.api.errors        → COUNT = 2 (변화 없음)
```

**결제가 실패했는데 오류 수는 그대로다.** API는 "접수했습니다"라고 정상 응답했고, 거절은 예외가 아니라 `false`라는 값으로 돌아왔다. 인터셉터도, AOP도, Advice도 이걸 실패로 보지 않는다.

`false`가 "결제 실패"라는 뜻임을 아는 건 결제 코드뿐이다. 그래서 이번만큼은 도메인 코드에서 직접 센다.

```java
meterRegistry.counter("lms.payment.results", "result", approved ? "completed" : "failed")
        .increment();
```

```text
lms.payment.results?tag=result:failed → COUNT = 1
```

이제 `완료 ÷ (완료 + 실패)`로 **결제 성공률**을 구할 수 있다. 서버 오류율이 0%여도 이 숫자가 떨어지면 바로 달려가야 한다.

### 5. 결제 32건을 한꺼번에 보내 보기

스레드 풀은 최대 8개, 대기열은 20개다. [스레드 풀 실습]({% post_url 2026-12-18-spring-async-thread-pool-self-invocation %})대로라면 28건까지 받는다. 32건을 동시에 보냈다.

```text
202 응답 28건, 500 응답 4건

lms.api.errors?tag=status:500
COUNT = 4, domain = [payment], exception = [TaskRejectedException]
executor.active = 8
```

계산과 정확히 맞았고, **어느 도메인에서 왜** 터졌는지도 태그로 바로 보인다.

그런데 결제 상태를 전부 조회해 보니 숨은 문제가 있었다.

```text
COMPLETED 29건, FAILED 1건, REQUESTED 4건
```

거절된 4건은 `REQUESTED`로 DB에 남아 있었다. 결제 접수를 저장한 **뒤에** 스레드 풀이 거절했기 때문이다. 이 모듈에는 [남은 결제를 정리하는 스케줄러]({% post_url 2026-12-18-spring-retryable-scheduled-idempotency %})가 없으니 계속 "처리 중"으로 남는다. 메트릭은 문제를 고쳐 주지는 않지만, 어디를 봐야 하는지는 알려 줬다.

## 결과 (Result)

| 세는 곳 | 메트릭 | 볼 수 있는 것 | 못 보는 것 |
|---------|--------|---------------|------------|
| Interceptor | `lms.api` | 모든 API의 수와 시간 | 비동기 작업 |
| AOP (Service) | `lms.command` | 비동기 포함 메서드 시간 | 결과의 의미 |
| AOP (`@ExternalSystem`) | `lms.external` | 외부 시스템 3.007초 | 거절인지 승인인지 |
| ControllerAdvice | `lms.api.errors` | 409, 404, 500 구분 | 예외가 아닌 실패 |
| 도메인 코드 | `lms.payment.results` | 결제 완료 / 실패 | - |

실험은 복사본을 H2 메모리 DB에 연결해 진행했다. (Spring Boot 4.2.0, Micrometer 1.18.0)

기준은 이렇게 정리했다. **모두에게 똑같이 필요한 숫자는 길목에서, 업무의 의미가 필요한 숫자는 도메인에서 센다.** 처음부터 전부 도메인 코드에 넣으면 지저분해지고, 전부 길목에서만 세면 가장 중요한 실패를 놓친다.

## 더 학습하면 좋은 개념

- **카디널리티(Cardinality)** — 태그 값의 종류 수. 메트릭 비용과 장애의 가장 흔한 원인이라 꼭 알아야 한다.
- **Prometheus와 PromQL** — 지금 만든 태그로 "최근 5분 결제 성공률"을 계산하고 그래프로 그리는 다음 단계.
- **히스토그램과 p95** — 설정에 넣어 둔 `percentiles-histogram`이 필요한 이유. 느린 5%를 찾아낸다.
- **SLI와 SLO** — 어떤 숫자를 서비스 품질의 기준으로 삼고 언제 알람을 울릴지 정하는 방법.

## 참고 자료

- [Micrometer - Timers](https://docs.micrometer.io/micrometer/reference/concepts/timers.html)
- [Micrometer - Counters](https://docs.micrometer.io/micrometer/reference/concepts/counters.html)
- [Micrometer - Naming Meters](https://docs.micrometer.io/micrometer/reference/concepts/naming.html)
- [Spring Boot - Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Framework - Controller Advice](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-advice.html)
- [Spring Framework - Declaring Advice (AOP)](https://docs.spring.io/spring-framework/reference/core/aop/ataspectj/advice.html)

---

**요약**
1. 모든 API는 Interceptor, 비동기와 외부 호출은 AOP, 오류는 ControllerAdvice에서 세어 컨트롤러 코드를 건드리지 않고 메트릭을 붙였다.
2. 결제 거절은 202 응답과 `false` 값으로 지나가 오류 수에 잡히지 않았기 때문에, 의미를 아는 도메인 코드에서 직접 셌다.
3. 결제 32건을 동시에 보내자 28건 접수, 4건 거절이 태그와 함께 드러났고, 거절된 4건이 `REQUESTED`로 남는 문제도 찾았다.
