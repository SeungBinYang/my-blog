---
layout: post
title: "1012ms가 0.1ms로, 그런데 가격이 옛날 값이다 — 스프링 캐시의 저장보다 어려운 지우기"
date: 2026-12-21 11:28:00 +0900
categories: [Java]
tags: [java, spring, cache, caffeine, ttl]
mermaid: true
---

## 들어가며 (Situation)

강의 사이트에서 가장 많이 열리는 화면은 "수강 가능 강좌 목록"이다. 하지만 강좌 정보는 하루에 몇 번 바뀌지 않는다. **자주 읽고 가끔 바뀌는** 데이터를 매번 DB에서 가져오는 건 낭비다.

이럴 때 쓰는 것이 **캐시**다. 자주 보는 책을 책상 위에 꺼내 두는 것과 같다. 도서관(DB)까지 매번 가지 않아도 된다. 대신 도서관의 책이 개정판으로 바뀌어도 책상 위의 책은 옛날 판이다.

| 단어 | 뜻 | 비유 |
|------|-----|------|
| 캐시 적중(hit) | 캐시에 있어서 바로 꺼냄 | 책상 위에 책이 있음 |
| 캐시 미스(miss) | 없어서 DB에 다녀옴 | 도서관에 다녀옴 |
| TTL | 캐시에 둘 수 있는 시간 | 책 반납 기한 |
| Evict | 캐시에서 지움 | 책을 치움 |

## 문제 상황 (Task)

실습에서는 무거운 쿼리를 흉내 내려고 조회마다 1초를 기다리게 했다. 목표는 두 가지다.

1. 반복 조회를 빠르게 만든다.
2. 강좌 가격을 바꾸면 **바로** 새 가격이 보이게 한다.

첫 번째는 쉬웠고 두 번째가 진짜 문제였다.

## 해결 과정 (Action)

### 1. 붙이면 빨라진다: @Cacheable

```java
@Transactional(readOnly = true)
@Cacheable("availableCourses")
public List<CourseDTO> findAvailableCourses() {
    log.info("[DB 조회] 수강 가능 강좌 목록");
    slowQuery();   // 1초
    return courseRepository.findAvailableCourses().stream().map(CourseDTO::from).toList();
}
```

`@Cacheable`은 메서드 앞에서 먼저 캐시를 확인한다. 값이 있으면 **메서드를 아예 실행하지 않고** 돌려준다. 없으면 실행하고 결과를 저장한다. 물론 `@EnableCaching`으로 기능을 켜 둬야 한다.

캐시를 비우고 두 번 조회해 시간을 쟀다.

```text
Milliseconds  %       Task name
1012.6054     100%    1회차 - 캐시 미스 (DB 조회)
0000.101      00%     2회차 - 캐시 적중
```

1012.6ms가 0.1ms가 됐다. 다만 1초는 일부러 넣은 지연이므로 "1만 배 빨라진다"가 아니라 **"DB에 가는 시간이 통째로 사라진다"**로 이해하는 게 맞다. 원래 5ms 걸리는 조회라면 캐시로 얻는 이득도 그만큼 작다.

강좌 상세는 강좌마다 따로 저장해야 하므로 `key`를 정한다.

```java
@Cacheable(value = "course", key = "#courseId")
public CourseDTO findCourse(Long courseId) { ... }
```

캐시에 엔티티가 아닌 `record` DTO를 넣은 이유도 있다. 캐시의 값은 여러 요청이 함께 쓴다. 누군가 꺼낸 객체를 고치면 캐시 속 값까지 바뀌는데, `record`는 바꿀 수 없는 객체라 안전하다.

### 2. 영원히 두지 않는다: TTL

```java
Caffeine.newBuilder()
        .maximumSize(100)
        .expireAfterWrite(Duration.ofSeconds(10))
        .scheduler(Scheduler.systemScheduler())
        .removalListener((key, value, cause) ->
                log.info("[캐시 삭제] key={}, cause={}", key, cause));
```

저장소로는 Caffeine이라는 라이브러리를 썼다. 저장한 지 10초가 지나면 지우고, 지울 때마다 이유를 로그로 남긴다.

```text
41:12.611  조회, 캐시에 저장
41:22.615  [캐시 삭제] key=SimpleKey [], cause=EXPIRED
```

정확히 10초 뒤에 사라졌다. TTL은 "무슨 일이 있어도 이 시간이 지나면 새 값을 본다"는 **안전망**이다. 하지만 최대 10초 동안은 옛날 값이 보일 수 있다.

### 3. 값이 바뀌면 바로 처리한다: Put과 Evict

가격을 바꾸면 캐시 두 곳에 옛날 값이 남는다. 상세 캐시와 목록 캐시다. 둘을 다르게 처리했다.

```java
@Transactional
@Caching(
        put = @CachePut(value = "course", key = "#courseId"),
        evict = @CacheEvict(value = "availableCourses", allEntries = true)
)
public CourseDTO changePrice(Long courseId, int price) { ... }
```

| 어노테이션 | 하는 일 | 여기서 쓴 곳 | 이유 |
|-----------|---------|--------------|------|
| `@CachePut` | 새 값으로 덮어쓴다 | 상세 | 반환값이 곧 새 상세 정보다 |
| `@CacheEvict` | 지운다 | 목록 | 반환값(강좌 1개)으로 목록을 만들 수 없다 |

가격을 11만 원으로 바꾸고 조회했다.

```text
PATCH /courses/1/price?price=110000
[캐시 삭제] key=SimpleKey [], cause=EXPLICIT    ← 목록: 지움
[캐시 삭제] key=1, cause=REPLACED               ← 상세: 덮어씀

GET /courses/1  →  110000   (4ms, DB 조회 없음)
GET /courses    →  110000   (1009ms, 다시 DB 조회)
```

두 화면 모두 새 가격이다.

```mermaid
flowchart LR
    U["가격 변경"] --> DB[("DB: 110000")]
    U -->|"@CachePut"| D["상세 캐시<br/>110000으로 교체"]
    U -->|"@CacheEvict"| L["목록 캐시<br/>비움"]
    L -.->|"다음 조회 때"| DB
```

### 4. 목록 지우기를 빼먹으면 (시행착오)

실무에서 가장 흔할 것 같은 실수를 재현했다. 복사본에서 `evict` 한 줄을 빼고 같은 순서로 실행했다.

```text
PATCH /courses/1/price?price=110000   → 200
GET /courses/1  →  110000
GET /courses    →  100000   ← 옛날 가격
```

**상세는 11만 원, 목록은 10만 원이다.** 에러도 경고도 없다. 상세만 확인한 개발자는 잘 됐다고 생각할 것이다. 고객은 목록에서 10만 원을 보고 눌렀는데 상세에서 11만 원을 본다.

수업 주석의 말이 그제야 와닿았다. 캐시는 적용하는 것보다 **언제 갱신하고 지울지**가 더 중요하다. 데이터를 바꾸는 기능을 만들 때마다 "이 값이 들어 있는 캐시가 어디어디지?"를 물어야 한다.

### 5. 빈 캐시에 다섯 명이 동시에 오면

캐시가 비어 있을 때 요청 5개를 동시에 보냈다. 첫 요청이 캐시를 채우니 DB 조회는 한 번일 거라고 예상했다.

```text
58.837 [exec-4] [DB 조회] 수강 가능 강좌 목록
58.837 [exec-3] [DB 조회] 수강 가능 강좌 목록
58.837 [exec-2] [DB 조회] 수강 가능 강좌 목록
58.837 [exec-5] [DB 조회] 수강 가능 강좌 목록
58.837 [exec-7] [DB 조회] 수강 가능 강좌 목록
```

**DB 조회가 5번**이었다. 첫 요청이 답을 가져오는 1초 동안 나머지도 빈 캐시를 보고 각자 DB로 갔기 때문이다. 인기 있는 캐시가 만료되는 순간 요청이 수천 개라면 DB에 한꺼번에 몰린다. 이를 **캐시 스탬피드**라고 한다.

`sync = true`를 붙이면 한 명만 다녀오고 나머지는 기다린다.

```java
// 예시 코드
@Cacheable(value = "availableCourses", sync = true)
```

같은 실험을 다시 하자 DB 조회가 **1번**으로 줄었고, 다섯 요청 모두 약 1.2초에 함께 응답을 받았다.

## 결과 (Result)

| 실험 | 결과 |
|------|------|
| 캐시 미스 → 적중 | 1012.6ms → 0.1ms (1초는 인위적 지연) |
| TTL 만료 | 저장 후 10.0초에 `EXPIRED` |
| 가격 변경 후 (Put + Evict) | 상세와 목록 모두 새 가격 |
| 가격 변경 후 (Evict 누락) | 상세 110000 / 목록 **100000** |
| 빈 캐시에 동시 요청 5개 | DB 조회 5번 |
| 위와 같음 + `sync = true` | DB 조회 **1번** |

실험은 복사본을 H2 메모리 DB에 연결해 진행했다. (Spring Boot 4.2.0, Caffeine)

캐시를 넣을지는 이 질문으로 정하기로 했다. **"자주 읽는가? 가끔 바뀌는가? 잠깐 옛날 값이 보여도 괜찮은가?"** 셋 다 "예"일 때만 넣는다. 잔액이나 남은 좌석처럼 마지막 질문에 "아니오"인 데이터는 빠르더라도 캐시하지 않는다.

## 더 학습하면 좋은 개념

- **Redis와 분산 캐시** — Caffeine은 서버 한 대의 메모리에만 있다. 서버가 여러 대면 서버마다 다른 값을 보여 줄 수 있다.
- **Cache-Aside 패턴** — `@Cacheable`이 하는 일의 정식 이름. 다른 캐시 전략과 비교할 기준이 된다.
- **트랜잭션과 캐시의 순서** — DB가 롤백됐는데 캐시만 새 값이 되는 경우를 막는 방법.
- **HTTP 캐싱(Cache-Control, ETag)** — 서버까지 오지 않고 브라우저에서 끝내는 캐시. 가장 빠른 요청은 보내지 않는 요청이다.

## 참고 자료

- [Spring Framework - Declarative Annotation-based Caching](https://docs.spring.io/spring-framework/reference/integration/cache/annotations.html)
- [Spring Boot - Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Caffeine Wiki - Eviction](https://github.com/ben-manes/caffeine/wiki/Eviction)

---

**요약**
1. `@Cacheable`로 1초 걸리던 강좌 목록 조회를 두 번째부터 0.1ms로 줄이고, TTL 10초로 옛날 값이 오래 남지 않게 했다.
2. 가격 변경 시 상세는 `@CachePut`, 목록은 `@CacheEvict`로 처리했으며, 목록 삭제를 빼자 상세와 목록의 가격이 서로 달랐다.
3. 빈 캐시에 5명이 동시에 오면 DB를 5번 조회했지만 `sync = true`로 1번까지 줄였다.
