---
layout: post
title: "10초가 지났는데 왜 옛날 화면이 나올까 — SSG, SSR, ISR을 시계로 재 보기"
date: 2026-12-22 14:03:30 +0900
categories: [Frontend]
tags: [nextjs, ssg, ssr, isr, caching]
mermaid: true
---

## 들어가며 (Situation)

[앞 글]({% post_url 2026-12-22-nextjs-server-fetch-vs-csr-error-boundary %})에서 서버가 HTML을 만들어 보낸다는 걸 확인했다. 그러면 다음 질문이 생긴다. **그 HTML은 언제 만들까?**

SSG, SSR, ISR은 이름이 비슷해서 늘 헷갈렸는데, 빵집으로 바꾸니 구분이 됐다.

| 이름 | 빵집 비유 | HTML을 만드는 때 |
|------|-----------|------------------|
| SSG (정적 생성) | 아침에 한 번 구워 하루 종일 판다 | 빌드할 때 한 번 |
| SSR (서버 렌더링) | 주문이 올 때마다 새로 굽는다 | 요청마다 |
| ISR (점진적 재생성) | 구워 둔 걸 팔다가 시간이 지나면 새로 굽는다 | 정한 시간이 지난 뒤 |

SSG는 가장 빠르지만 빵이 식고, SSR은 늘 갓 구운 빵이지만 손님이 기다린다. ISR은 그 사이다.

## 문제 상황 (Task)

세 페이지는 같은 화면을 쓴다. 만들어진 시각과 무작위 게시글 번호를 보여 준다. 두 값이 바뀌면 HTML을 새로 만든 것이고, 그대로면 재사용한 것이다.

할 일은 각 페이지에 **설정 한 줄씩** 넣고 차이를 확인하는 것이다.

## 해결 과정 (Action)

### 1. 설정은 한 줄

```tsx
// ssg/page.tsx
export const dynamic = 'force-static';

// ssr/page.tsx
export const dynamic = 'force-dynamic';

// isr/page.tsx
export const revalidate = 10;
```

페이지 파일에서 정해진 이름의 변수를 내보내면 Next.js가 읽어서 적용한다.

### 2. 개발 모드로는 확인할 수 없다

`npm run dev`에서는 코드 수정을 바로 보여 주려고 모든 페이지를 요청마다 새로 만든다. 세 페이지가 똑같이 움직이므로 반드시 배포용으로 빌드해야 한다.

```bash
npm run build
npm run start
```

빌드 표에 이미 차이가 나온다.

```text
├ ○ /fetching/strategy/isr         10s      1y
├ ○ /fetching/strategy/ssg
├ ƒ /fetching/strategy/ssr
```

`○`는 미리 만들어 둔 페이지, `ƒ`는 요청마다 만드는 페이지다. ISR 옆에는 재생성 주기 10초가 표시된다.

설정을 넣기 **전에는** SSR 페이지도 `○`였다. 이름을 `ssr`로 지었다고 SSR이 되지는 않는다. 요청마다 달라지는 값(`searchParams`, 쿠키 등)을 쓰지 않으면 Next.js는 정적으로 만든다.

### 3. 네 번 접속해 시각 비교하기

서버를 켜고 0초, 약 1초, 약 12초, 약 14초에 세 페이지를 차례로 열었다. 빌드한 시각은 2시 5분 2초다.

| 접속 | SSG | SSR | ISR |
|------|-----|-----|-----|
| 0초 | 2:05:02, 86번 글 | 2:05:09, 17번 글 | 2:05:02, 47번 글 |
| 약 1초 | 2:05:02, 86번 글 | 2:05:11, 93번 글 | 2:05:02, 47번 글 |
| 약 12초 | 2:05:02, 86번 글 | 2:05:21, 18번 글 | **2:05:02, 47번 글** |
| 약 14초 | 2:05:02, 86번 글 | 2:05:23, 59번 글 | **2:05:22, 70번 글** |

SSG는 끝까지 그대로고 SSR은 매번 바뀐다. 여기까지는 예상대로다.

### 4. ISR은 왜 한 박자 늦을까 (시행착오)

ISR의 12초 칸이 이상했다. 10초가 지났으니 새 화면이 나와야 하는데 **옛날 화면**이 나왔다. 그다음 접속에서야 바뀌었다.

응답 헤더 `x-nextjs-cache`를 보니 이유가 적혀 있었다.

| 접속 | ISR 헤더 | 뜻 |
|------|----------|-----|
| 0초, 1초 | `HIT` | 저장된 것을 그대로 줌 |
| 약 12초 | `STALE` | **오래됐지만 일단 줌**, 뒤에서 새로 만듦 |
| 약 14초 | `HIT` | 새로 만든 것을 줌 |

```mermaid
sequenceDiagram
    participant A as 12초 손님
    participant N as Next.js
    participant B as 14초 손님
    A->>N: 접속
    N-->>A: 옛날 화면 바로 전달 (STALE)
    N->>N: 뒤에서 새로 만들기
    B->>N: 접속
    N-->>B: 새 화면 (HIT)
```

빵집으로 치면 이렇다. 시간이 지난 뒤 온 첫 손님을 세워 두지 않고 진열된 빵을 바로 준다. 그리고 그때 새 빵을 굽기 시작한다. **아무도 기다리게 하지 않는 대신 한 명은 옛날 빵을 받는다.** 이 방식을 stale-while-revalidate라고 부른다.

그래서 `revalidate = 10`은 "10초마다 새로 만든다"가 아니라 "**10초가 지난 뒤 누가 오면** 그때 새로 만든다"는 뜻이다. 아무도 안 오면 한 시간 전 화면이 그대로 있을 수 있다.

[스프링 캐시의 TTL]({% post_url 2026-12-21-spring-cache-cacheable-ttl-evict-stampede %})과 비교하니 차이가 또렷했다.

| | 스프링 캐시 TTL 10초 | ISR 10초 |
|--|----------------------|----------|
| 시간이 지난 뒤 첫 요청 | 새 값이 나올 때까지 기다림 | 옛날 값을 바로 받음 |
| 장점 | 새 값이 보장됨 | 항상 빠름 |

## 결과 (Result)

| 전략 | 4번 접속 중 새로 만든 횟수 | 어울리는 화면 |
|------|----------------------------|---------------|
| SSG | 0번 | 회사 소개, 약관 |
| SSR | 4번 | 내 주문 현황, 검색 결과 |
| ISR | 1번 | 상품 목록, 뉴스 목록 |

환경은 Next.js 16.4.6, 배포 빌드 기준이다.

고르는 순서는 이렇게 정리했다.

1. 사람마다 다른 화면인가? → SSR
2. 거의 안 바뀌는가? → SSG
3. 가끔 바뀌고, 한 명쯤 옛날 화면을 봐도 되는가? → ISR

재고나 잔액처럼 옛날 값이 문제가 되는 화면에 ISR을 쓰면 안 된다.

## 더 학습하면 좋은 개념

- **`revalidatePath`와 `revalidateTag`** — 시간이 아니라 "데이터가 바뀐 순간"에 다시 만들게 하는 방법. ISR의 지연을 줄여 준다.
- **HTTP `stale-while-revalidate`** — ISR의 바탕이 되는 HTTP 캐시 규칙. CDN에서도 같은 개념을 쓴다.
- **CDN과 엣지 캐시** — 정적 페이지가 빠른 진짜 이유. 사용자와 가까운 곳에 저장해 둔다.
- **부분 사전 렌더링** — 한 페이지에서 바뀌지 않는 부분은 정적으로, 나머지는 동적으로 섞는 방식.

## 참고 자료

- [Next.js - Incremental Static Regeneration](https://nextjs.org/docs/app/guides/incremental-static-regeneration)
- [Next.js - Fetching Data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [MDN - HTTP Caching](https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching)

---

**요약**
1. SSG는 빌드 때 한 번, SSR은 요청마다, ISR은 정한 시간이 지난 뒤 접속이 있을 때 HTML을 새로 만든다.
2. 14초 동안 4번 접속하자 새 화면은 SSG 0번, SSR 4번, ISR 1번 나왔고 차이는 배포 빌드에서만 보인다.
3. ISR은 시간이 지난 뒤 첫 접속자에게 옛날 화면(`STALE`)을 바로 주고, 그다음 접속자부터 새 화면을 준다.
