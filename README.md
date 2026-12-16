# practiceSecurity7 스프링부트 인증·인가 (123~132강)

- 수업: https://www.slog.gg/p/14181
- 참고 코드: [jhs512/p-14181-2](https://github.com/jhs512/p-14181-2)
- 시작점: [practiceSecurity6](https://github.com/smj0617/practiceSecurity6)의 `008` 커밋 상태 (113~122강 결과)

## 실행 방법

```powershell
./gradlew bootRun
```

- Swagger UI: http://localhost:8080/swagger-ui/index.html
- H2 콘솔: http://localhost:8080/h2-console (JDBC URL `jdbc:h2:./db_dev`, 사용자 `sa`, 비밀번호 없음)

## 진행 방식

강의 하나를 "커밋 하나 = 개념 하나"로 나눠 구현합니다. 커밋 메시지는 `002: …`처럼 번호를 이어서 매기고, 제목 끝에 강의 번호를 적습니다.
코드가 없는 강의는 커밋하지 않고 짧은 메모만 남깁니다.
커밋마다 무엇을 했는지와 결과 화면을 남깁니다. API가 바뀌면 Swagger UI 응답 화면, 동작이 그대로이면 커밋 변경점을 캡처합니다(`docs/images/`).

## 커밋 002: 인증된 회원은 시큐리티에 저장된 정보에서 꺼내 쓴다 (123~124강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/rq/Rq.java` | `actor` 필드·`@Getter`·`@Setter`·`@RequestScope`를 지우고, `getActor()`가 `SecurityContextHolder`의 `SecurityUser`로 `Member`를 만들어 돌려주게 바꿈. import 정리 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `rq.setActor(member);`와 그 아래 빈 줄 삭제 |

124강은 코드가 없는 개념 강의라 아래에 메모로 남겼습니다.

### 왜 바꾸나 (123강)

- practiceSecurity6 커밋 008이 끝난 시점에는 인증한 회원을 **두 곳에** 저장하고 있었습니다.
  1. 시큐리티용: `SecurityContextHolder`에 `SecurityUser`(id, username, name, 권한)를 담은 `Authentication` (practiceSecurity6 커밋 002, 003)
  2. 우리 코드용: `Rq.actor` 필드 (practiceSecurity6 커밋 008)
- 같은 사실을 두 곳에 두면, 한쪽만 고치거나 한쪽만 채우는 실수가 생길 수 있습니다. 시큐리티가 인가할 때 보는 정보와 컨트롤러가 보는 정보가 달라질 수 있다는 뜻입니다.
- 그런데 `SecurityUser`에는 practiceSecurity6 커밋 003에서 일부러 `id`와 `name`을 넣어 두었습니다. 컨트롤러가 쓰는 `Member`를 만드는 데 필요한 값(id, username, name)이 이미 다 들어 있습니다.
- 그래서 저장은 시큐리티 한 곳에서만 하고, `rq.getActor()`는 그 정보로 `Member`를 **복원**해서 돌려주게 바꿉니다. 강의 제목 그대로 "인증된 사용자(Member)를 시큐리티 Principal로부터 복원"입니다.
- `Principal`은 "인증된 주체", 즉 `Authentication` 안에 들어 있는 사용자 객체입니다. 우리 프로젝트에서는 필터가 넣은 `SecurityUser`입니다.

**왜 `@RequestScope`를 다시 지울 수 있나**

- `@RequestScope`가 필요했던 이유는 `Rq`가 요청마다 달라야 하는 `actor` **필드**를 가졌기 때문입니다(practiceSecurity6 커밋 008).
- 이제 `actor` 필드가 없습니다. `Rq`가 들고 있는 필드는 `req`, `resp`뿐입니다.
  - 이 둘은 스프링이 주입하는 **프록시**라서, 싱글톤 `Rq` 하나가 들고 있어도 호출할 때마다 "지금 요청"의 요청·응답 객체로 연결됩니다(practiceSecurity2 31~32강).
- `SecurityContextHolder`도 요청(스레드)마다 따로 관리됩니다(아래 124강 메모). 그래서 `getActor()`가 불릴 때마다 "지금 요청의 인증 정보"를 읽습니다.
- 결국 `Rq`에는 요청마다 달라지는 값이 저장되지 않으므로, 요청마다 새 객체를 만들 이유가 없어졌습니다. 참고 코드 강의 설명도 "actor 변수가 이제 다시 필요없기 때문에 `@RequestScope`를 제거"입니다.

### 124강 메모: `SecurityContext`는 요청마다 따로 있다 (코드 커밋 없음)

- `SecurityContext`는 "지금 이 요청을 보낸 사람이 누구인지"를 적어 두는 공간입니다.
- 생명주기
  1. 요청이 들어오면: 아직 누구인지 모릅니다. 비어 있습니다.
  2. 인증 단계: 우리 `CustomAuthenticationFilter`가 `apiKey`·`accessToken`을 확인하고 `SecurityContextHolder.getContext().setAuthentication(...)`으로 기록합니다.
  3. 인가 단계: 시큐리티가 기록된 권한을 보고 `hasRole("ADMIN")`, `authenticated()`를 판단합니다(practiceSecurity6 커밋 005, 007).
  4. 컨트롤러 실행: 이번 커밋부터 `rq.getActor()`가 같은 기록을 읽습니다.
  5. 요청이 끝나면: 시큐리티가 비웁니다. 다음 요청은 다시 빈 상태에서 시작합니다.
- 여러 명이 동시에 요청해도 서로 섞이지 않습니다. `SecurityContextHolder`는 기본적으로 **스레드별 저장소**(`ThreadLocal`)를 쓰고, 톰캣은 요청 하나를 스레드 하나가 처리하기 때문입니다.
- 이 성질 덕분에 위의 `Rq.getActor()`가 싱글톤에서도 안전합니다. 그래서 123강과 같은 커밋 섹션에 메모를 두었습니다.

### 코드 상세 설명

> 줄 번호는 002 커밋 시점의 파일 기준입니다.

**`Rq.java`**: import

- 왜 바뀌었나: `actor` 필드와 `@RequestScope`를 지우면서 그것들이 쓰던 import가 빠지고, 새 `getActor()`가 쓰는 시큐리티 타입 import가 들어왔습니다.

전 (001):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import jakarta.servlet.http.Cookie;
 5  import jakarta.servlet.http.HttpServletRequest;
 6  import jakarta.servlet.http.HttpServletResponse;
 7  import lombok.Getter;
 8  import lombok.RequiredArgsConstructor;
 9  import lombok.Setter;
10  import org.springframework.stereotype.Component;
11  import org.springframework.web.context.annotation.RequestScope;
12
13  import java.util.Arrays;
14  import java.util.Optional;
```

후 (002):

```java
 3  import com.back.domain.member.member.entity.Member;
 4  import com.back.global.security.SecurityUser;
 5  import jakarta.servlet.http.Cookie;
 6  import jakarta.servlet.http.HttpServletRequest;
 7  import jakarta.servlet.http.HttpServletResponse;
 8  import lombok.RequiredArgsConstructor;
 9  import org.springframework.security.core.Authentication;
10  import org.springframework.security.core.context.SecurityContextHolder;
11  import org.springframework.stereotype.Component;
12
13  import java.util.Arrays;
14  import java.util.Optional;
```

- 빠진 것
  - 전의 **[7]** `lombok.Getter`, **[9]** `lombok.Setter`: `actor` 필드에 붙어 `getActor()`·`setActor()`를 만들던 애너테이션입니다. 필드가 없어졌고, `getActor()`는 이제 직접 씁니다.
  - 전의 **[11]** `RequestScope`: 위 "왜 `@RequestScope`를 다시 지울 수 있나"의 이유로 클래스에서 애너테이션을 지웠습니다.
- 들어온 것
  - **[4]** `SecurityUser`: `Principal`이 우리가 만든 `SecurityUser`인지 확인하고, 그 `id`·`name`을 꺼내기 위해 필요합니다.
  - **[9]** `Authentication`: `Authentication::getPrincipal` 메서드 참조에 씁니다.
  - **[10]** `SecurityContextHolder`: 지금 요청의 인증 정보를 꺼내는 입구입니다. 필터가 저장할 때 쓴 바로 그 클래스입니다.
- 남은 것: **[3]** `Member`는 `getActor()`의 반환 타입으로, **[14]** `Optional`은 헤더 메서드와 새 `getActor()`에서 씁니다.

**`Rq.java`**: 클래스 선언, `actor` 필드 → `getActor()` 메서드

- 왜 바뀌었나: 저장소를 시큐리티 한 곳으로 합치기 위해서입니다. `Rq`는 값을 **들고 있지** 않고, 필요할 때 시큐리티에서 **읽어 옵니다**.

전 (001):

```java
16  @RequestScope
17  @Component
18  @RequiredArgsConstructor
19  public class Rq {
20      private final HttpServletRequest req;
21      private final HttpServletResponse resp;
22
23      @Getter
24      @Setter
25      private Member actor;
```

후 (002):

```java
16  @Component
17  @RequiredArgsConstructor
18  public class Rq {
19      private final HttpServletRequest req;
20      private final HttpServletResponse resp;
21
22      public Member getActor() {
23          return Optional.ofNullable(
24                          SecurityContextHolder
25                                  .getContext()
26                                  .getAuthentication()
27                  )
28                  .map(Authentication::getPrincipal)
29                  .filter(principal -> principal instanceof SecurityUser)
30                  .map(principal -> (SecurityUser) principal)
31                  .map(securityUser -> new Member(securityUser.getId(), securityUser.getUsername(), securityUser.getName()))
32                  .orElse(null);
33      }
```

- 전의 **[16]** `@RequestScope`를 지웠습니다. 이유는 위와 같습니다. 이제 `Rq`는 다른 빈처럼 앱 전체에 하나만 생깁니다.
- 전의 **[23~25]** `actor` 필드와 `@Getter`·`@Setter`를 지웠습니다. 값을 넣던 쪽(필터의 `rq.setActor`)도 이번 커밋에서 지웠으므로 setter가 필요 없습니다.
- **[22~33]** 새로 쓴 `getActor()`입니다. 이름과 반환 타입(`Member`)이 전의 `@Getter`가 만들던 메서드와 같아서, `rq.getActor()`를 부르는 컨트롤러는 **한 줄도 고치지 않습니다**.
  - **[23~27]** `SecurityContextHolder.getContext().getAuthentication()`: 필터가 [140~142](`CustomAuthenticationFilter.java`)에서 저장한 `Authentication`을 꺼냅니다. 필터가 인증하지 않은 요청(인증 정보 없음, 공개 API)에서는 `null`이거나 시큐리티가 넣는 "익명" 인증입니다. `null`일 수 있으므로 `Optional.ofNullable`로 감싸서 아래 단계를 안전하게 이어 갑니다.
  - **[28]** `.map(Authentication::getPrincipal)`: `Authentication`에서 사용자 객체(Principal)를 꺼냅니다. 우리 필터가 넣은 경우 `SecurityUser`입니다.
  - **[29]** `.filter(principal -> principal instanceof SecurityUser)`: Principal이 `SecurityUser`일 때만 통과시킵니다.
    - 필요한 이유: 익명 요청의 Principal은 문자열 `"anonymousUser"`입니다. 이것을 그대로 `SecurityUser`로 바꾸면 `ClassCastException`이 납니다. 검사하고 걸러 내면 그런 경우 결과가 `null`이 됩니다.
  - **[30]** `.map(principal -> (SecurityUser) principal)`: [29]에서 확인했으니 안전하게 형변환합니다. `getPrincipal()`의 반환 타입이 `Object`라서 `getId()` 같은 메서드를 부르려면 형변환이 필요합니다.
  - **[31]** `new Member(id, username, name)`: `SecurityUser`의 값으로 `Member`를 만듭니다.
    - DB를 조회하지 않습니다. 필터가 토큰으로 인증할 때 쓰던 생성자(`new Member(id, username, name)`)와 같아서, 컨트롤러가 받는 `Member`의 모양도 전과 같습니다.
    - 컨트롤러는 이 `Member`의 id로 작성자 비교·글 작성을 합니다. 더 많은 정보가 필요한 곳(`/members/me`)은 이미 `memberService`로 다시 조회하고 있습니다.
  - **[32]** `.orElse(null)`: 인증되지 않은 요청이면 `null`을 돌려줍니다. 전의 `actor` 필드도 그런 요청에서는 `null`이었으므로 동작이 같습니다.
    - 로그인이 필요한 API는 시큐리티가 컨트롤러 전에 401로 막으므로(practiceSecurity6 커밋 007), 컨트롤러에서 `null`을 받을 일은 없습니다.

**`CustomAuthenticationFilter.java`**: `rq.setActor(member)` 삭제

- 왜 빠졌나: `Rq`에 `actor` 필드와 setter가 없어졌습니다. 회원 정보는 아래쪽(전 [142~144], 후 [140~142])에서 `SecurityContextHolder`에 저장하는 것 하나로 충분합니다. 그 저장소를 `Rq.getActor()`가 읽습니다.

전 (001):

```java
121          }
122
123          rq.setActor(member);
124
125          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
```

후 (002):

```java
121          }
122
123          Collection<? extends GrantedAuthority> authorities = member.isAdmin() ?
```

- 전의 **[123]** `rq.setActor(member);`와 **[124]** 빈 줄을 지웠습니다. 그래서 아래 줄이 모두 2줄씩 올라갑니다(`SecurityContextHolder`에 저장하는 코드는 전의 [142~144] → 후의 [140~142]).
- 필터의 다른 `rq` 사용(`rq.getHeader`, `rq.getCookieValue`, `rq.setCookie`, `rq.setHeader`)은 그대로이므로 `rq` 필드는 계속 필요합니다.

**테스트 결과**: `./gradlew test` 전체 통과 (39개, 개수 그대로). 컨트롤러가 받는 `Member`의 id·username·name이 전과 같아서 응답이 바뀌지 않습니다.

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` + `Bearer user1` | 200, user1(id 3) |
| `GET /api/v1/members/me` + `Bearer user1 wrong` | 200, user1. `Set-Cookie: accessToken` 1번(재발급) |
| `GET /api/v1/members/me` + `Bearer user2 {accessToken}` | 200, user2(id 4). 앞 요청의 user1이 섞이지 않음 |
| `POST /api/v1/posts` + `Bearer user1` | 201, 4번 글 작성 |
| `GET /api/v1/adm/members` + `Bearer admin` | 200 |
| `GET /api/v1/adm/members` + `Bearer user1` | 403-1 |
| `GET /api/v1/members/me` (인증 정보 없음) | 401-1 |
| `GET /api/v1/posts/1` (인증 정보 없음) | 200 |

- 셋째 줄이 `@RequestScope`를 지워도 요청끼리 섞이지 않는다는 확인입니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![커밋 002 변경점](docs/images/002-diff.png)

### 확인 질문과 답

- Q. `Rq`가 싱글톤이 됐는데, user1과 user2가 동시에 요청하면 `getActor()`가 섞이지 않나요?
  - A. 섞이지 않습니다. `Rq`에는 요청마다 다른 값이 저장되지 않습니다. `getActor()`는 부를 때마다 `SecurityContextHolder`에서 읽는데, 이 저장소는 요청을 처리하는 스레드마다 따로 있습니다. 그래서 user1을 처리하는 스레드는 user1의 인증 정보만 봅니다.
- Q. [29]의 `instanceof SecurityUser` 검사를 빼면 어떻게 되나요?
  - A. 인증 정보 없이 온 요청에서 Principal이 `"anonymousUser"` 문자열이라 [30]의 형변환에서 `ClassCastException`이 납니다. 공개 API의 컨트롤러가 `getActor()`를 부르는 순간 500 오류가 됩니다.
- Q. 매번 `new Member(...)`를 만드는데 DB를 조회하는 건가요?
  - A. 아닙니다. 생성자로 객체만 만듭니다. 값은 필터가 이미 `SecurityUser`에 담아 둔 것이라서 DB에 다시 가지 않습니다.
- Q. 그럼 practiceSecurity6 커밋 008에서 `actor` 필드를 만든 건 쓸모없었나요?
  - A. 그 단계의 목적은 "인증을 필터에서 한 번만 하기"였고, 그것은 이번에도 그대로 유지됩니다. 이번 커밋은 그 결과를 **어디에 저장하느냐**만 시큐리티 한 곳으로 정리한 것입니다.
