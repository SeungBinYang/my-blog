---
layout: post
title: "명세서엔 안 보내도 된다던 no를 뺐더니 400이 났다 — Swagger 문서화와 Jackson 3의 int 필드"
date: 2026-12-15 12:39:00 +0900
categories: [Java]
tags: [java, spring, swagger, openapi, jackson]
mermaid: true
---

## 들어가며 (Situation)

[예매 API]({% post_url 2026-12-15-rest-api-status-code-responseentity %})를 만들고 나면 다음 문제가 생긴다. 프론트엔드 개발자는 이 API를 **어떻게 쓰는지** 어디서 볼까?

문서를 따로 쓰면 코드가 바뀔 때마다 문서도 고쳐야 하고, 언젠가는 어긋난다. 그래서 **코드에서 문서를 자동으로 만드는** 도구를 쓴다.

용어가 비슷해서 먼저 정리했다.

| 이름 | 정체 | 비유 |
|------|------|------|
| OpenAPI | API를 설명하는 표준 형식 | 메뉴판 작성 규칙 |
| springdoc | Spring 코드를 읽어 OpenAPI 문서를 만드는 라이브러리 | 메뉴판을 적어 주는 사람 |
| Swagger UI | 그 문서를 웹 화면으로 보여 주는 도구 | 벽에 걸린, 주문도 되는 메뉴판 |

## 문제 상황 (Task)

수업에서 할 일은 두 가지였다.

1. springdoc을 붙이고 각 API에 설명을 단다.
2. 기획자와 QA도 볼 수 있게 화면을 꾸민다.

그런데 글을 쓰려고 명세서대로 예매 요청을 보내 보니 실패했다. 명세서에는 분명히 이렇게 적혀 있었다.

> 좌석을 예매한다. no, reservedAt 은 서버가 채우므로 보내지 않아도 된다.

## 해결 과정 (Action)

### 1. 의존성 하나와 설정 하나

```groovy
implementation 'org.springdoc:springdoc-openapi-starter-webmvc-ui:3.2.1'
```

```java
@Bean
public OpenAPI openAPI() {
    return new OpenAPI()
            .components(new Components())
            .info(apiInfo());
}

private Info apiInfo() {
    return new Info()
            .title("예매 API 명세서")
            .description("기획자, QA, 프론트, 백엔드 개발자들이 확인하는 명세서")
            .version("v.1.0.0");
}
```

서버를 켜고 `/swagger-ui/index.html`에 들어가면 API 목록이 보이고, 버튼으로 요청까지 보낼 수 있다. 화면이 읽는 원본 데이터는 `/v3/api-docs`에 있는 JSON이다.

```mermaid
flowchart LR
    A["컨트롤러 + 어노테이션"] --> B["springdoc"]
    B --> C["/v3/api-docs<br/>OpenAPI JSON"]
    C --> D["Swagger UI 화면"]
    C --> E["프론트 코드 생성 도구 등"]
```

### 2. 설명은 어노테이션으로

| 어노테이션 | 붙이는 곳 | 역할 |
|-----------|-----------|------|
| `@Tag` | 컨트롤러 | API 묶음의 이름 |
| `@Operation` | 메서드 | 기능 한 줄 요약과 설명 |
| `@ApiResponses` | 메서드 | 나올 수 있는 상태 코드 |
| `@Schema` | DTO 필드 | 값의 뜻과 예시 |
| `@Hidden` | 숨길 컨트롤러 | 문서에서 제외 |

DTO의 `no`에는 이렇게 붙어 있다.

```java
@Schema(description = "예매 번호 (서버가 자동 부여)", example = "1", accessMode = Schema.AccessMode.READ_ONLY)
private int no;
```

`READ_ONLY`는 "응답에만 나오는 값"이라는 표시다. 즉 문서를 보는 사람은 요청에서 `no`를 뺀다.

### 3. 문서대로 보냈는데 400

```text
POST /entity/reservations
{"seat":"C-1", "name":"양독자", "pwd":"9999"}

400 {"status":400,"error":"Bad Request","path":"/entity/reservations"}
```

응답만으로는 이유를 알 수 없었다. 서버 로그에 답이 있었다.

```text
HttpMessageNotReadableException: JSON parse error:
Cannot map `null` into type `int`
(set `DeserializationFeature.FAIL_ON_NULL_FOR_PRIMITIVES` to 'false' to allow)
```

풀어 쓰면 "`int` 자리에 `null`을 넣을 수 없다"는 뜻이다. `int`는 숫자만 담을 수 있는 기본형이라 "값 없음"을 표현할 수 없다. 반면 `Integer`는 객체라서 `null`을 담을 수 있다.

그런데 이상하다. 나는 `null`을 보낸 적이 없다. **아예 안 보냈을 뿐이다.**

### 4. 작은 코드로 조건 좁히기 (시행착오)

JSON을 자바 객체로 바꾸는 일은 Jackson이라는 라이브러리가 맡는다. Spring 없이 Jackson만 두고 클래스 두 개를 비교했다.

- `OnlyNoArgs` — 빈 생성자만 있음
- `Both` — 빈 생성자와 모든 값을 받는 생성자가 둘 다 있음 (우리 DTO와 같은 모양)

```text
OnlyNoArgs {"seat":"A"}            -> no=0 seat=A
OnlyNoArgs {"no":null,"seat":"A"}  -> Cannot map `null` into type `int`
Both       {"seat":"A"}            -> Cannot map `null` into type `int`
```

차이는 첫 줄과 셋째 줄에서 났다. 같은 JSON인데 **모든 값을 받는 생성자가 있으면 실패**한다.

이유는 객체를 만드는 순서에 있다.

- 빈 생성자만 있으면: 빈 객체를 먼저 만들고, JSON에 있는 값만 채운다. `no`는 손대지 않으니 기본값 0이다.
- 전체 생성자를 쓰면: 생성자를 부르려면 **모든 칸을 채워야** 한다. JSON에 없는 `no` 칸에는 `null`을 넣으려 하고, `int`라서 거부된다.

우리 DTO에는 Lombok의 `@AllArgsConstructor`가 붙어 있었다. 여기에 Jackson 3부터 이 검사가 **기본으로 켜졌다**. 공식 마이그레이션 문서에도 `int` 같은 값이 빠지면 생성자를 쓰는 경우 실패할 수 있다고 적혀 있다. 이 프로젝트는 Spring Boot 4.2.0이고 Jackson 3.1.8이 들어 있다.

### 5. 해결 방법 비교

| 방법 | 문서대로 보낸 요청 | 평가 |
|------|-------------------|------|
| 요청에 `"no": 0`을 넣기 | 201 | 문서와 어긋난 채로 남는다 |
| `fail-on-null-for-primitives=false` 설정 | 201 | 앱 전체의 검사가 꺼진다 |
| `int` → `Integer`로 변경 | 201 | "없을 수 있음"이 타입에 드러난다 |
| 요청 전용 DTO에서 `no` 제거 | (실험 안 함) | 구조상 가장 깔끔하다 |

위의 세 방법은 복사본에서 실행해 201을 확인했다. 지금 코드에서 가장 작은 수정은 `Integer`다.

```java
// 예시 코드
private Integer no;   // 요청에는 없고, 서버가 채운다
```

`Integer`로 바꾸면 `getNo() == reservationNo`처럼 비교하는 곳도 살펴봐야 한다. 이 코드는 한쪽이 `int`라 괜찮지만, 양쪽이 모두 `Integer`면 `==`는 값이 아니라 객체를 비교한다.

장기적으로는 `seat`, `name`, `pwd`만 있는 요청 전용 DTO가 낫다. 그러면 문서에 "이 값은 보내지 마세요"라고 적을 필요도 없다.

### 6. Swagger 화면 꾸미기

Swagger UI는 기본 CSS 다음에 `index.css`를 불러온다. 이 주소를 컨트롤러가 가로채 직접 만든 CSS를 내려 줬다.

```java
@Hidden // API 명세서에는 노출하지 않는다.
@RestController
public class SwaggerThemeController {

    private static final Resource THEME = new ClassPathResource("static/swagger-theme.css");

    @GetMapping(value = "/swagger-ui/index.css", produces = "text/css")
    public ResponseEntity<Resource> theme() {
        return ResponseEntity.ok()
                .cacheControl(CacheControl.noCache())
                .contentType(MediaType.valueOf("text/css;charset=UTF-8"))
                .body(THEME);
    }
}
```

라이브러리 파일을 고치지 않았으니 버전을 올려도 테마가 유지된다. `@Hidden` 덕분에 이 주소는 `/v3/api-docs`에 나오지 않았다.

서버를 켤 때 경고도 하나 나온다. 명세서 주소가 **기본으로 열려 있으니** 운영에서는 끄라는 내용이다.

```yaml
# 예시 코드 (운영 환경 설정)
springdoc:
  api-docs:
    enabled: false
  swagger-ui:
    enabled: false
```

## 결과 (Result)

| 항목 | 결과 |
|------|------|
| 문서화된 API | 주소 2개, 기능 5개 |
| 문서대로 보낸 예매 요청 (수정 전) | 400 |
| `Integer`로 바꾼 뒤 같은 요청 | 201 + `Location: /entity/reservations/5` |
| 환경 | Spring Boot 4.2.0, springdoc 3.2.1, Jackson 3.1.8 |

Swagger는 코드에서 **구조**를 읽어 오지만, `description`에 쓴 문장이 사실인지는 검사하지 않는다. 자동 문서도 결국 한 번은 그대로 따라 해 봐야 한다.

## 더 학습하면 좋은 개념

- **기본형과 래퍼 클래스** — `int`와 `Integer`의 차이. DTO에서는 "값이 없을 수 있는가"를 표현하는 도구가 된다.
- **Bean Validation과 springdoc 연동** — `@NotBlank`, `@Size`를 붙이면 검증과 문서가 함께 만들어져 어긋날 일이 줄어든다.
- **OpenAPI 코드 생성** — `/v3/api-docs` JSON으로 프론트엔드용 TypeScript 타입과 호출 코드를 만드는 방법.
- **계약 테스트(Contract Test)** — 문서와 실제 동작이 같은지 자동으로 확인하는 테스트. 이번 문제를 사람이 아닌 CI가 잡게 한다.

## 참고 자료

- [springdoc-openapi 공식 문서](https://springdoc.org/)
- [Jackson 3 Migration Guide](https://github.com/FasterXML/jackson/blob/main/jackson3/MIGRATING_TO_JACKSON_3.md)
- [Spring Framework - ResponseEntity](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-controller/ann-methods/responseentity.html)

---

**요약**
1. springdoc 의존성과 어노테이션으로 예매 API 5개의 명세서를 만들고, CSS 주소를 가로채 Swagger 화면을 꾸몄다.
2. 문서에는 `no`를 안 보내도 된다고 썼지만, 전체 생성자와 `int` 필드의 조합 때문에 Jackson 3이 400으로 거부했다.
3. `Integer`로 바꾸자 같은 요청이 201로 성공했다. 자동 문서의 설명 문장도 직접 실행해 확인해야 한다.
