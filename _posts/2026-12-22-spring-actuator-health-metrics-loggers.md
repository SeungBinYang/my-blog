---
layout: post
title: "서버는 켜져 있는데 결제가 안 된다 — Actuator로 만드는 서버 건강검진"
date: 2026-12-22 10:45:00 +0900
categories: [Java]
tags: [java, spring, actuator, monitoring, observability]
mermaid: true
---

## 들어가며 (Situation)

내 컴퓨터에서 개발할 때는 콘솔을 보면 된다. 하지만 서버가 멀리 있는 컴퓨터에서 돌고 있다면 어떻게 상태를 알 수 있을까?

자동차를 떠올리면 쉽다. 운전자는 보닛을 열지 않고 **계기판**으로 속도, 연료, 엔진 경고등을 본다. 서버의 계기판이 **Spring Boot Actuator**다. 이렇게 밖에서 안의 상태를 알 수 있게 만드는 일을 **관측 가능성(Observability)**이라고 한다.

이번 실습에서는 강의 사이트 서버에 계기판을 달았다. 실험은 원본 DB를 건드리지 않도록 복사본을 H2 메모리 DB에 연결해 진행했다.

## 문제 상황 (Task)

계기판에서 답을 얻고 싶은 질문은 네 가지였다.

1. 서버가 건강한가? 외부 결제 시스템이 죽은 것도 알 수 있는가?
2. 메모리, 스레드, 요청 수는 얼마인가?
3. 문제가 생겼을 때 **서버를 끄지 않고** 로그를 자세히 볼 수 있는가?
4. 이 정보를 아무나 보지 못하게 할 수 있는가?

## 해결 과정 (Action)

### 1. 계기판 달기, 그리고 문 따로 내기

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

의존성을 넣으면 `/actuator` 주소가 생긴다. 편리한 만큼 위험하다. 서버 내부 정보를 보여 주는 창이기 때문이다. 그래서 설정을 먼저 했다.

```yaml
management:
  server:
    port: 8081                # 관리용 포트를 따로 연다
  endpoints:
    web:
      exposure:
        include: health, metrics, loggers   # 이 세 개만 연다
  endpoint:
    health:
      show-details: always
```

식당으로 치면 손님은 정문(8080)으로, 직원은 뒷문(8081)으로 다니게 한 것이다. 뒷문은 사내망에서만 열어 둔다. 실제로 나뉘었는지 확인했다.

```text
정문  GET /actuator/health    → 404
뒷문  GET /actuator/health    → 200
뒷문  GET /actuator/env       → 404   (열지 않은 것)
뒷문  GET /actuator/heapdump  → 404   (열지 않은 것)
```

`heapdump`는 서버 메모리를 통째로 내려받는 기능이라 비밀번호나 개인정보가 섞여 있을 수 있다. 필요한 것만 이름을 적어 여는 방식이 안전하다. `include: "*"`로 전부 여는 예제를 그대로 따라 하면 안 되는 이유다.

### 2. health: 엔진 경고등

```text
GET /actuator/health
200 {"status":"UP", "components":{"db":{"status":"UP"}, "diskSpace":{"status":"UP"}, ...}}
```

DB와 디스크는 스프링이 알아서 검사한다. 하지만 외부 결제 시스템은 모른다. 결제가 안 되는데도 계기판은 초록불이다. 그래서 검사 항목을 직접 추가했다.

```java
@Component
@RequiredArgsConstructor
public class PaymentGatewayHealthIndicator implements HealthIndicator {

    private final PaymentGateway paymentGateway;

    @Override
    public @Nullable Health health() {
        return paymentGateway.isFailMode()
                ? Health.down().withDetail("message", "외부 결제 시스템 거부").build()
                : Health.up().build();
    }
}
```

클래스 이름 `PaymentGatewayHealthIndicator`에서 `HealthIndicator`를 뺀 `paymentGateway`가 항목 이름이 된다. 결제 시스템을 거절 모드로 바꾸고 다시 확인했다.

```text
GET /actuator/health
503 {"status":"DOWN", "components":{
      "db":{"status":"UP"},
      "paymentGateway":{"status":"DOWN","details":{"message":"외부 결제 시스템 거부"}}, ...}}
```

**항목 하나가 DOWN이면 전체가 DOWN**이고 상태 코드도 503이 된다. 모니터링 도구는 본문을 읽지 않아도 숫자만 보고 알람을 울릴 수 있다.

여기서 생각할 점이 있다. 이 503을 보고 "서버가 죽었네, 재시작하자"고 자동으로 처리하는 환경이라면 어떨까? 결제사가 고장 났을 뿐인데 멀쩡한 우리 서버만 계속 재시작된다. 외부 시스템 상태는 **사람에게 알리는 용도**로 쓰고, 재시작 판단에는 서버 자신의 상태만 보는 `liveness`를 쓰는 것이 맞다. 응답에 `liveness`와 `readiness` 그룹이 따로 있는 이유다.

```mermaid
flowchart TD
    H["/actuator/health"] --> A["db : UP"]
    H --> B["diskSpace : UP"]
    H --> C["paymentGateway : DOWN"]
    A & B & C --> R["하나라도 DOWN → 전체 DOWN, 503"]
```

### 3. metrics: 속도계와 연료계

```text
GET /actuator/metrics   → 이름 64개
```

코드를 한 줄도 쓰지 않았는데 숫자 64종류가 나온다. 이름을 골라 자세히 볼 수 있다.

| 메트릭 | 측정값 | 읽는 법 |
|--------|--------|---------|
| `jvm.memory.used` (heap) | 약 36MB | 계속 오르기만 하면 메모리 누수 의심 |
| `process.cpu.usage` | 0.04 | 0~1 사이, 4% |
| `jvm.threads.live` | 40 | 살아 있는 스레드 수 |
| `process.uptime` | 9.6초 | 갑자기 작아지면 재시작된 것 |

메모리 값은 실험용으로 힙을 256MB로 제한한 상태라 환경마다 다르다.

강좌 목록을 3번 조회한 뒤 요청 통계를 봤다.

```text
GET /actuator/metrics/http.server.requests?tag=uri:/courses
COUNT = 3, TOTAL_TIME = 0.2573, MAX = 0.2506
```

평균은 `TOTAL_TIME ÷ COUNT`로 약 0.086초다. 그런데 `MAX`가 0.25초다. 첫 요청 하나가 거의 모든 시간을 썼고 나머지 둘은 아주 빨랐다는 뜻이다. **평균만 보면 느린 한 번을 놓친다**는 걸 숫자 세 개로 배웠다.

결제도 확인했다. 결제 직후에는 일하는 비동기 스레드가 1개였다가 3초 뒤 0개가 됐다. [비동기 결제]({% post_url 2026-12-18-spring-async-payment-202-accepted-polling %})에서 로그로 추측하던 것을 숫자로 볼 수 있다.

```text
executor.active  결제 직후 → 1
executor.active  3초 뒤    → 0
```

### 4. 정원 초과가 서버 오류로 세어진다 (시행착오)

정원이 찬 강좌를 신청해 봤다.

```text
POST /enrollments?courseId=3
500 {"message":"정원이 가득 찼습니다. capacity=2"}

GET /actuator/metrics/http.server.requests?tag=status:500
COUNT = 1, exception = [IllegalStateException]
```

정원 초과는 서버가 **올바르게 거절한** 것이다. 그런데 500으로 응답하니 계기판에도 "서버 고장 1건"으로 기록된다. 인기 강좌가 열리는 날이면 멀쩡한 서버의 오류 수가 치솟고, 진짜 장애는 그 속에 묻힌다.

[상태 코드를 배울 때]({% post_url 2026-12-15-rest-api-status-code-responseentity %})는 프론트엔드를 위한 약속이라고 생각했는데, **운영하는 사람에게도** 필요한 약속이었다. 이 문제는 [다음 글]({% post_url 2026-12-22-micrometer-custom-metrics-interceptor-aop %})에서 409로 고쳤다.

### 5. loggers: 끄지 않고 자세히 보기

운영 서버는 보통 중요한 로그만 남긴다. 문제가 생겨 자세한 로그(DEBUG)가 필요할 때 설정을 바꾸고 재시작하면, 그 사이 문제 상황도 사라질 수 있다. `loggers`를 쓰면 켜진 채로 바꾼다.

```bash
curl -X POST http://localhost:8081/actuator/loggers/com.wanted.lms.payment \
  -H "Content-Type: application/json" \
  -d '{"configuredLevel": "DEBUG"}'
```

```text
바꾸기 전 결제 → DEBUG 로그 없음
바꾼 뒤 결제   → [결제 시스템] 승인 응답 - paymentId=2, approved=true
```

`204`가 오고 바로 적용됐다. 조사가 끝나면 `{"configuredLevel": null}`을 보내 원래대로 되돌린다. DEBUG는 양이 많아서 켜 둔 채 잊으면 디스크가 가득 찰 수 있다.

## 결과 (Result)

| 질문 | 쓴 기능 | 확인한 결과 |
|------|---------|-------------|
| 건강한가? | `health` | 결제 시스템 장애 시 200 → 503 |
| 얼마나 쓰고 있나? | `metrics` | 코드 없이 64종류 |
| 자세한 로그는? | `loggers` | 재시작 0번으로 DEBUG 전환 |
| 아무나 보나? | 관리 포트 분리 | API 포트에서는 404 |

"서버가 켜져 있다"와 "서비스가 된다"는 다른 말이었다. 기본 계기판은 앞의 것만 알려 주고, 뒤의 것은 우리 서비스를 아는 개발자가 직접 달아야 한다.

## 더 학습하면 좋은 개념

- **Liveness와 Readiness** — "재시작해야 하나"와 "요청을 보내도 되나"를 나누는 기준. 쿠버네티스에서 필수다.
- **Prometheus와 Grafana** — 지금은 물어본 순간의 숫자만 보인다. 숫자를 모아 그래프로 그리면 변화가 보인다.
- **백분위수(p95, p99)** — 평균과 최댓값 사이를 채우는 지표. "사용자 100명 중 95명은 이 안에 받았다"는 뜻이다.
- **Actuator 보안** — 포트 분리에 더해 Spring Security로 접근 권한을 거는 방법.

## 참고 자료

- [Spring Boot - Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot - Metrics](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Boot - Loggers](https://docs.spring.io/spring-boot/reference/actuator/loggers.html)

---

**요약**
1. Actuator를 관리 포트 8081에만 열고 필요한 세 기능만 공개해, API 포트에서는 404가 나오게 했다.
2. 결제 시스템용 `HealthIndicator`를 추가하자 외부 장애가 503 DOWN으로 드러났고, `loggers`로 재시작 없이 DEBUG 로그를 켰다.
3. 정원 초과가 500으로 세어지는 것을 보고, 상태 코드가 운영 지표의 정확도까지 좌우한다는 것을 배웠다.
