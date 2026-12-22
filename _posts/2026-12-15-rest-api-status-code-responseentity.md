---
layout: post
title: "이미 팔린 좌석에 500을 보내면 거짓말이 된다 — 예매 API로 배운 REST 설계와 상태 코드"
date: 2026-12-15 12:33:00 +0900
categories: [Java]
tags: [java, spring, rest-api, http, responseentity]
mermaid: true
---

## 들어가며 (Situation)

지금까지 Spring으로 만든 것은 대부분 HTML 화면을 돌려주는 서버였다. 이번에는 화면 없이 **데이터(JSON)만 주고받는 REST API**를 만들었다. 화면은 React나 Next.js 같은 프론트엔드가 맡는다.

주제는 티켓 예매다. 저녁 8시 정각에 티켓이 열리고, 수많은 사람이 같은 좌석을 누른다. 성공하는 사람은 한 명이고 나머지는 실패한다. 이번 수업의 핵심은 **"그 실패를 프론트엔드에 어떻게 알려 줄 것인가"**였다.

## 문제 상황 (Task)

프론트엔드는 서버 안을 볼 수 없다. 응답에 붙어 오는 세 자리 숫자, **상태 코드**를 보고 어떤 화면을 띄울지 정한다. 식당의 진동벨 색깔 같은 것이다. 색을 잘못 켜면 손님은 엉뚱한 행동을 한다.

이미 팔린 A-1 좌석을 예매하려는 사람에게 보낼 수 있는 코드를 비교해 보자.

| 서버가 보낸 코드 | 프론트가 띄우는 안내 | 사실과 맞나? |
|------------------|----------------------|--------------|
| 500 서버 오류 | "서버 점검 중입니다" | ❌ 서버는 멀쩡하다 |
| 404 없음 | "없는 좌석입니다" | ❌ 좌석은 있다 |
| **409 충돌** | "이미 선택된 좌석입니다" | ✅ |

만들어야 할 기능은 목록, 상세, 예매, 좌석 변경, 취소 다섯 가지였다.

## 해결 과정 (Action)

### 1. 주소는 명사, 행동은 메서드

`/getReservation`, `/cancelReservation`처럼 주소에 동사를 넣으면 기능이 늘 때마다 주소가 늘어난다. REST에서는 **주소는 "무엇을"**, **HTTP 메서드는 "어떻게"**를 나타낸다.

| 하고 싶은 일 | 메서드 | 주소 | 성공 | 실패 |
|--------------|--------|------|------|------|
| 예매 목록 | GET | `/entity/reservations` | 200 | |
| 예매 상세 | GET | `/entity/reservations/{no}` | 200 | 404 |
| 예매하기 | POST | `/entity/reservations` | 201 + Location | 409 |
| 좌석 변경 | PUT | `/entity/reservations/{no}` | 200 | 404, 409 |
| 예매 취소 | DELETE | `/entity/reservations/{no}` | 204 | 404 |

기능은 다섯 개지만 주소는 두 개뿐이다. [GET과 POST의 차이]({% post_url 2026-10-21-http-get-vs-post-servlet %})를 배울 때는 "데이터를 어디에 싣느냐"에 집중했는데, 여기서는 메서드가 **의도**를 표현한다.

### 2. ResponseEntity: 응답을 직접 조립하는 상자

객체를 그냥 반환하면 Spring은 200을 붙여 보낸다. 상태 코드와 헤더까지 정하려면 `ResponseEntity`를 쓴다. 택배 상자라고 생각하면 된다.

- **상태 코드** — 상자 겉의 색 스티커
- **헤더** — 송장 (부가 정보)
- **바디** — 내용물

```java
return ResponseEntity
        .status(HttpStatus.NOT_FOUND)
        .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
```

`ResponseMessage`는 상태 코드, 메시지, 데이터를 담는 **공통 응답 틀**이다. 여러 명이 API를 만들어도 모양이 같으니 프론트엔드가 매번 다르게 처리하지 않아도 된다.

### 3. 없는 예매를 500이 아닌 404로

수업 주석에 있던 버그 제보가 인상적이었다.

> "없는 예매 번호(999)로 조회했더니 500이 와요. 서버가 고장 난 건가요?"

목록에서 첫 번째 값을 무조건 꺼내는 코드(`.toList().get(0)`)는 찾는 값이 없으면 예외가 터지고, 예외가 처리되지 않으면 Spring은 500을 보낸다. 그래서 "없을 수도 있음"을 표현하는 `Optional`로 받고 직접 확인했다.

```java
Optional<ReservationDTO> foundReservation = findReservation(reservationNo);

if (foundReservation.isEmpty()) {
    return ResponseEntity
            .status(HttpStatus.NOT_FOUND)
            .body(new ResponseMessage(404, reservationNo + "번 예매 내역은 존재하지 않습니다.", null));
}
```

```text
GET /entity/reservations/999
404 {"httpStatusCode":404,"message":"999번 예매 내역은 존재하지 않습니다.","data":null}
```

### 4. 예매하기: 201과 409

```java
if (isSeatTaken(newReservation.getSeat(), 0)) {
    return ResponseEntity
            .status(HttpStatus.CONFLICT)
            .body(new ResponseMessage(409, newReservation.getSeat() + " 좌석은 이미 예매되었습니다.", null));
}
...
return ResponseEntity
        .created(URI.create("/entity/reservations/" + newReservationNo))
        .build();
```

409 Conflict는 "요청은 올바르지만 **지금 서버의 상태와 부딪혀서** 처리할 수 없다"는 뜻이다. 좌석이 비어 있었다면 성공했을 요청이다.

성공하면 200이 아니라 201 Created를 보낸다. `Location` 헤더에는 **새로 만든 예매의 주소**가 들어간다. 같은 좌석을 두 번 예매해 봤다.

```text
POST /entity/reservations  (C-1)
201  Location: /entity/reservations/5

POST /entity/reservations  (C-1, 한 번 더)
409  {"httpStatusCode":409,"message":"C-1 좌석은 이미 예매되었습니다.","data":null}
```

```mermaid
sequenceDiagram
    participant F as 프론트엔드
    participant S as 서버
    F->>S: POST /reservations (C-1)
    S-->>F: 201 + Location: /reservations/5
    F->>S: GET /reservations/5
    S-->>F: 200 예매 내역
    F->>S: POST /reservations (C-1)
    S-->>F: 409 이미 예매된 좌석
    Note over F: "이미 선택된 좌석입니다" + 좌석표 새로고침
```

### 5. 취소는 204, 두 번째 취소는 404

```text
DELETE /entity/reservations/6   → 204 (바디 없음)
DELETE /entity/reservations/6   → 404 6번 예매 내역은 존재하지 않습니다.
```

204 No Content는 "성공했고 돌려줄 내용은 없다"는 뜻이다. 두 번째는 이미 지워진 뒤라 404가 맞다.

### 6. 정상 경로 밖에서 찾은 구멍 세 개 (시행착오)

다섯 기능이 모두 돌아가는 것을 확인하고, 일부러 이상한 요청을 보내 봤다.

**① PUT에 좌석만 보냈더니 이름이 사라졌다**

```text
PUT /entity/reservations/1  {"no":0, "seat":"A-9"}
200 {"no":1,"seat":"A-9","name":null,"pwd":null, ...}
```

PUT은 자원 **전체**를 보낸 값으로 바꾸는 메서드다. 안 보낸 `name`과 `pwd`는 "비워 달라"는 뜻이 됐다. 일부만 바꾸는 기능이라면 PATCH가 맞다. "좌석 변경"이라는 이름만 보고 좌석만 보내기 쉬운 API라서 더 위험하다.

**② 키 이름을 틀렸더니 좌석 없는 예매가 생겼다**

```text
POST {"no":0, "seatNo":"C-2", "name":"오타", "pwd":"1"}
201  Location: /entity/reservations/6

GET /entity/reservations/6
200 {"no":6,"seat":null,"name":"오타", ...}
```

`seat` 대신 `seatNo`로 보내자 에러 없이 `null`이 들어가 저장됐다. 받는 쪽에서 [`@Valid`와 `@NotBlank`]({% post_url 2026-11-05-spring-valid-global-exception-handler-null-modelandview %})로 막아야 한다.

**③ 응답에 비밀번호가 그대로 나온다**

```text
GET /entity/reservations
200 {"reservations":[{"no":1,"seat":"A-1","name":"김다온","pwd":"1111", ...
```

비회원 예매 확인용 비밀번호가 **전체 목록**에 노출된다. 요청용 DTO를 응답에도 그대로 썼기 때문이다. 수업용 예제라 넘어갔지만, 실제 서비스라면 응답 전용 DTO를 따로 만들어 `pwd`를 빼야 한다.

## 결과 (Result)

| 상황 | 상태 코드 | 프론트가 할 수 있는 일 |
|------|-----------|------------------------|
| 조회 성공 | 200 | 데이터 표시 |
| 예매 성공 | 201 + Location | 완료 화면으로 이동 |
| 취소 성공 | 204 | 목록에서 제거 |
| 없는 번호 | 404 | "예매 내역이 없습니다" |
| 이미 팔린 좌석 | 409 | 좌석표 새로고침 |
| 번호 자리에 문자(`/abc`) | 400 | 입력 확인 안내 |
| 없는 메서드(PATCH) | 405 | 개발자가 요청 수정 |

실패를 모두 500으로 보냈다면 프론트엔드는 네 가지 실패를 구분하지 못했을 것이다. 상태 코드는 숫자 규칙이 아니라 **프론트엔드와 나누는 대화**라는 말이 이해됐다.

## 더 학습하면 좋은 개념

- **요청 DTO와 응답 DTO 분리** — 비밀번호 노출(③)을 근본적으로 막는 설계. 받을 값과 보여 줄 값은 다르다.
- **PATCH와 부분 수정** — "안 보낸 값"과 "비우려는 값"을 구분하는 방법까지 고민해야 한다.
- **DB 잠금과 유니크 제약** — 정말 동시에 들어온 두 요청은 지금 코드의 `isSeatTaken` 검사를 둘 다 통과할 수 있다. 최종 방어선은 DB에 둔다.
- **HATEOAS** — 응답에 다음에 할 수 있는 행동의 링크를 담는 REST의 다음 단계. 201의 `Location`이 그 출발점이다.

## 참고 자료

- [Spring Framework - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html)
- [RFC 9110 - HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110.html)
- [MDN - HTTP response status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status)
- [MDN - 409 Conflict](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/409)

---

**요약**
1. 주소는 명사, 행동은 HTTP 메서드로 나눠 주소 두 개로 예매 기능 다섯 개를 만들었다.
2. 없는 예매는 404, 팔린 좌석은 409, 생성은 201과 Location으로 구분해 프론트엔드가 상황에 맞는 화면을 고를 수 있게 했다.
3. 좌석만 보낸 PUT이 이름을 지우고, 틀린 키가 `null` 좌석을 만들고, 목록에 비밀번호가 노출되는 문제를 이상한 요청으로 찾아냈다.
