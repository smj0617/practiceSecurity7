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

## 커밋 003: 필터의 오류 응답 JSON은 손으로 쓰지 않고 잭슨이 만든다 (125강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `ObjectMapper` import·필드 추가. 오류 응답을 문자열 템플릿 대신 `objectMapper.writeValueAsString(rsData)`로 만듦 |
| `src/test/java/com/back/domain/member/member/controller/ApiV1MemberControllerTest.java` | `t8` 추가: `Authorization` 헤더가 `Bearer` 형식이 아니면 401-2 |

125강은 테스트만 추가하는 커밋과 필터를 고치는 커밋으로 나뉘어 있습니다. 테스트만 바뀌는 커밋은 관련 커밋에 합치는 규칙에 따라 둘을 이 커밋 하나로 묶었습니다. 같은 강의의 `SecurityConfig` 정리는 커밋 004에서 합니다.

### 왜 바꾸나 (125강)

- 강의 설명: "수동 JSON화 작업을 잭슨(`objectMapper`)을 이용해서 처리, `objectMapper` 주입받기".
- 001 시점의 필터는 `ServiceException`을 잡으면 응답 본문을 **문자열 템플릿**으로 직접 만들었습니다. `"resultCode": "%s"` 자리에 값을 끼워 넣는 방식입니다.
- 이 방식의 문제
  1. **값이 JSON으로 이스케이프되지 않습니다.** 메시지에 `"`나 줄바꿈이 들어가면 깨진 JSON이 나갑니다. 지금 메시지들은 우연히 그런 문자가 없어서 동작했을 뿐입니다.
  2. **응답 모양이 두 군데에서 따로 정해집니다.** 컨트롤러와 `GlobalExceptionHandler`가 돌려주는 `RsData`는 스프링이 잭슨으로 JSON을 만듭니다. 필터만 손으로 쓰면, 나중에 `RsData`에 필드가 늘거나 이름이 바뀌어도 필터의 응답은 따라가지 않습니다.
- 잭슨에 `RsData` 객체를 그대로 넘기면 두 문제가 사라집니다. 이스케이프는 잭슨이 하고, 응답 모양은 `RsData` 레코드 한 곳이 정합니다.

**이 프로젝트의 잭슨은 `tools.jackson`이다**

- 이 프로젝트는 Spring Boot 4.2.0입니다(`build.gradle.kts` 3줄). Spring Boot 4는 **Jackson 3**을 쓰고, Jackson 3의 `ObjectMapper`는 패키지가 `com.fasterxml.jackson.databind`에서 `tools.jackson.databind`로 바뀌었습니다. 그래서 import를 `tools.jackson.databind.ObjectMapper`로 씁니다.
- 반면 애너테이션 패키지(`com.fasterxml.jackson.annotation`)는 Jackson 3에서도 그대로입니다. 그래서 `RsData`의 `@JsonIgnore`(`com.fasterxml.jackson.annotation.JsonIgnore`)가 Jackson 3 `ObjectMapper`에서도 적용되고, `statusCode`는 JSON에 나가지 않습니다. 아래 실제 서버 응답에서 확인했습니다.

**응답이 조금 달라진다: `"data": null`이 붙는다**

- 손으로 쓴 JSON에는 `resultCode`와 `msg`만 있었습니다. 잭슨은 `RsData`의 필드를 다 쓰므로 값이 없는 `data`도 `"data": null`로 나갑니다(`statusCode`만 `@JsonIgnore`로 빠짐).
- 이것은 컨트롤러 쪽 오류 응답과 **같은 모양**입니다. 예를 들어 로그인 실패(`t7`)의 응답 본문은 원래부터 `{"resultCode":"401-2","msg":"비밀번호가 일치하지 않습니다.","data":null}`였습니다. 이제 필터의 401-2, 401-3도 같은 모양이 되었습니다.
- 줄바꿈·들여쓰기도 없어져 한 줄 JSON이 됩니다. JSON으로 읽는 쪽(테스트의 `jsonPath`, 프런트)에는 차이가 없습니다.

### 코드 상세 설명

> 줄 번호는 003 커밋 시점의 파일 기준입니다.

**`CustomAuthenticationFilter.java`**: import

- 왜 추가했나: 필드 타입으로 `ObjectMapper`를 쓰기 위해서입니다.

전 (002):

```java
19  import org.springframework.stereotype.Component;
20  import org.springframework.web.filter.OncePerRequestFilter;
21
22  import java.io.IOException;
```

후 (003):

```java
19  import org.springframework.stereotype.Component;
20  import org.springframework.web.filter.OncePerRequestFilter;
21  import tools.jackson.databind.ObjectMapper;
22
23  import java.io.IOException;
```

- **[21]** `tools.jackson.databind.ObjectMapper`: 위 "이 프로젝트의 잭슨은 `tools.jackson`이다"의 이유로 Jackson 3 패키지입니다.
  - `com.fasterxml.jackson.databind.ObjectMapper`(Jackson 2)를 쓰면 안 되는 이유: Spring Boot 4가 빈으로 등록하는 것은 Jackson 3의 `JsonMapper`(`tools.jackson.databind.ObjectMapper`의 하위 클래스)입니다. Jackson 2 타입을 주입받으려 하면 맞는 빈이 없어 앱이 뜨지 않거나, 따로 만든 매퍼가 스프링 설정을 따르지 않게 됩니다.
- 이 한 줄 때문에 아래 줄이 모두 1줄씩 내려갑니다.

**`CustomAuthenticationFilter.java`**: `objectMapper` 필드

- 왜 추가했나: 필터가 직접 `new ObjectMapper()`를 만들지 않고, 스프링이 이미 만들어 둔 매퍼 빈을 **주입받아** 쓰기 위해서입니다. 강의 설명의 "objectMapper 주입받기"입니다.

전 (002):

```java
27  @Component
28  @RequiredArgsConstructor
29  public class CustomAuthenticationFilter extends OncePerRequestFilter {
30      private final MemberService memberService;
31      private final Rq rq;
32
```

후 (003):

```java
28  @Component
29  @RequiredArgsConstructor
30  public class CustomAuthenticationFilter extends OncePerRequestFilter {
31      private final MemberService memberService;
32      private final Rq rq;
33      private final ObjectMapper objectMapper;
34
```

- **[33]** `private final ObjectMapper objectMapper;`
  - `final` 필드라서 [29]의 `@RequiredArgsConstructor`가 만드는 생성자에 인자로 들어갑니다. `memberService`, `rq`와 같은 방식의 생성자 주입입니다. 필터가 `@Component` 빈이라서 스프링이 생성할 때 매퍼 빈을 넣어 줍니다.
  - 주입받는 이유: 스프링 빈 매퍼는 앱 전체의 잭슨 설정(날짜 형식, 모듈 등)을 이미 반영하고 있습니다. 컨트롤러 응답을 만드는 것과 같은 매퍼라서, 필터 응답도 컨트롤러 응답과 같은 규칙으로 직렬화됩니다. `new ObjectMapper()`로 따로 만들면 이 설정이 빠질 수 있고, 매번 만들면 비용도 듭니다.
- 이 한 줄 때문에 아래 줄이 모두 1줄 더(합쳐서 2줄) 내려갑니다.

**`CustomAuthenticationFilter.java`**: 오류 응답 본문 만들기

- 왜 바꿨나: 위 "왜 바꾸나"의 두 문제(이스케이프 안 됨, 응답 모양이 두 군데) 때문입니다.

전 (002):

```java
39          } catch (ServiceException e) {
40              RsData<Void> rsData = e.getRsData();
41              response.setContentType("application/json;charset=UTF-8");
42              response.setStatus(rsData.statusCode());
43              response.getWriter().write("""
44                      {
45                          "resultCode": "%s",
46                          "msg": "%s"
47                      }
48                      """.formatted(rsData.resultCode(), rsData.msg()));
49          }
50      }
```

후 (003):

```java
41          } catch (ServiceException e) {
42              RsData<Void> rsData = e.getRsData();
43              response.setContentType("application/json;charset=UTF-8");
44              response.setStatus(rsData.statusCode());
45              response.getWriter().write(
46                      objectMapper.writeValueAsString(rsData)
47              );
48          }
49      }
```

- 전의 **[43~48]** 텍스트 블록 + `.formatted(...)`를 지웠습니다.
  - 필드 이름(`resultCode`, `msg`)을 문자열로 직접 적고, 값을 `%s`에 그대로 끼워 넣던 코드입니다. 값 안의 `"`·`\`·줄바꿈을 이스케이프하지 않습니다.
- **[45~47]** `response.getWriter().write(objectMapper.writeValueAsString(rsData))`로 바꿨습니다.
  - `writeValueAsString(rsData)`: `RsData` 레코드를 JSON 문자열로 바꿉니다. 레코드의 컴포넌트 `resultCode`, `statusCode`, `msg`, `data` 가운데 `@JsonIgnore`가 붙은 `statusCode`를 뺀 셋이 나갑니다.
  - `rsData`는 [42]에서 꺼낸 것을 그대로 씁니다. 손으로 `resultCode()`, `msg()`를 꺼내 넘길 필요가 없어졌습니다.
  - Jackson 3의 `writeValueAsString`은 검사 예외(`JsonProcessingException`)를 던지지 않습니다(Jackson 3의 예외는 `RuntimeException` 계열). 그래서 `try`나 `throws`를 더 붙이지 않아도 컴파일됩니다.
  - `response.getWriter()`에 바로 쓰는 이유: 필터는 컨트롤러 밖이라 `@RestController`처럼 스프링이 반환값을 JSON으로 바꿔 주지 않습니다. 그래서 문자열을 만들어 응답에 직접 씁니다. 바뀐 것은 "문자열을 누가 만드느냐"뿐입니다.
- **[43]** `setContentType`, **[44]** `setStatus(rsData.statusCode())`는 그대로입니다(줄 번호만 2줄씩 내려감). HTTP 상태 코드는 여기서 따로 정하므로, JSON 본문에 `statusCode`가 없어도 됩니다.
- 6줄이 3줄이 되어(3줄 줄어듦), 위에서 늘어난 2줄과 합치면 그 아래 줄은 002 대비 1줄씩 올라갑니다(`work` 메서드 전 [52] → 후 [51], `SecurityContextHolder` 저장 전 [140~142] → 후 [139~141]).

**`ApiV1MemberControllerTest.java`**: `t8` 추가

- 왜 추가했나: 필터가 던지는 오류(401-2)가 실제로 **JSON 형식**으로, 맞는 상태 코드·`resultCode`·`msg`로 나가는지 지키는 테스트가 없었습니다. 응답을 만드는 코드를 바꾸기 전에 이 테스트를 두어야, 바꾼 뒤에도 같은 값이 나가는지 확인할 수 있습니다.

전 (002):

```java
255                  .andExpect(jsonPath("$.resultCode").value("401-2"))
256                  .andExpect(jsonPath("$.msg").value("비밀번호가 일치하지 않습니다."));
257      }
258  }
```

후 (003):

```java
255                  .andExpect(jsonPath("$.resultCode").value("401-2"))
256                  .andExpect(jsonPath("$.msg").value("비밀번호가 일치하지 않습니다."));
257      }
258
259      @Test
260      @DisplayName("Authorization 헤더가 Bearer 형식이 아닐 때 오류")
261      void t8() throws Exception {
262          ResultActions resultActions = mvc
263                  .perform(
264                          get("/api/v1/members/me")
265                                  .header("Authorization", "key")
266                  )
267                  .andDo(print());
268
269          resultActions
270                  .andExpect(status().isUnauthorized())
271                  .andExpect(jsonPath("$.resultCode").value("401-2"))
272                  .andExpect(jsonPath("$.msg").value("Authorization 헤더가 Bearer 형식이 아닙니다."));
273      }
274  }
```

- **[258]** 빈 줄: `t7`과 `t8`을 나눕니다.
- **[259~261]** 새 테스트 메서드입니다. 이름은 앞 테스트에 이어 `t8`, `@DisplayName`은 확인하려는 상황을 그대로 적었습니다.
- **[264]** `/api/v1/members/me`: 로그인이 필요한 API라 필터가 인증 헤더를 검사하는 경로입니다. `login`·`logout`·`join`처럼 필터가 그냥 통과시키는 경로를 쓰면 401-2가 나오지 않습니다.
- **[265]** `.header("Authorization", "key")`: 값이 비어 있지 않지만 `Bearer `로 시작하지 않습니다. 필터 [69~71]의 `if (!headerAuthorization.startsWith("Bearer "))`에 걸려 `ServiceException("401-2", ...)`이 납니다.
- **[267]** `.andDo(print())`: 다른 테스트와 같이 요청·응답을 로그로 남깁니다. 응답 본문이 어떻게 바뀌었는지 이 로그로 확인했습니다(아래 테스트 결과).
- **[270]** `status().isUnauthorized()`: 필터 [44]의 `setStatus(rsData.statusCode())`가 401을 넣는지 확인합니다.
- **[271~272]** `jsonPath`로 `resultCode`와 `msg`를 확인합니다. 본문이 올바른 JSON이 아니면 `jsonPath`가 파싱에 실패하므로, JSON 형식인지도 함께 확인됩니다.
  - `handler()` 검사가 없는 이유: 필터에서 막혀 컨트롤러까지 가지 않기 때문입니다. 실행된 핸들러가 없습니다.
  - `$.data`를 검사하지 않는 이유: 필터를 고치기 전(`data` 없음)과 후(`"data": null`) 모두 통과해야 하는 테스트이기 때문입니다.

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 39개에서 `t8` 1개 추가, 실패 0).

- **필터를 고치기 전에도 `t8`은 통과했습니다**(테스트만 먼저 넣고 돌림, 40개 통과). 손으로 쓴 JSON도 지금 메시지에서는 올바른 JSON이었기 때문입니다. 즉 `t8`은 "구현 전에는 실패하는" 테스트가 아니라, 응답 코드를 바꿀 때 결과가 그대로인지 지키는 안전망입니다.
- `t8`의 `print()` 로그에 찍힌 응답 본문
  - 전: `{ "resultCode": "401-2", "msg": "Authorization 헤더가 Bearer 형식이 아닙니다." }` (여러 줄, `data` 없음)
  - 후: `{"resultCode":"401-2","msg":"Authorization 헤더가 Bearer 형식이 아닙니다.","data":null}`

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` + `Authorization: key` (002 코드 서버) | 401, `{"resultCode": "401-2", "msg": "..."}` 여러 줄, `data` 없음 |
| `GET /api/v1/members/me` + `Authorization: key` (003 코드 서버) | 401, `{"resultCode":"401-2","msg":"Authorization 헤더가 Bearer 형식이 아닙니다.","data":null}` |
| `GET /api/v1/members/me` + `Bearer wrong-api-key` | 401, `{"resultCode":"401-3","msg":"API 키가 유효하지 않습니다.","data":null}` |
| `GET /api/v1/members/me` + `Bearer user1` | 200, user1(id 3) |
| `GET /api/v1/members/me` (인증 정보 없음) | 401-1. `SecurityConfig`가 손으로 쓴 JSON이라 아직 여러 줄, `data` 없음(커밋 004에서 정리) |

- 둘째·셋째 줄에 `statusCode`가 없습니다. Jackson 3에서도 `@JsonIgnore`가 적용된다는 확인입니다.

**결과 화면**: Swagger의 Authorize는 `Bearer`를 붙여 보내므로 `Authorization: key`를 재현할 수 없어, diff를 캡처했습니다.

![커밋 003 변경점](docs/images/003-diff.png)

### 확인 질문과 답

- Q. 손으로 쓴 JSON도 잘 동작했는데 왜 바꾸나요?
  - A. 지금 메시지들에 `"`나 줄바꿈이 없어서 우연히 동작했을 뿐입니다. 예를 들어 메시지가 `"key" 형식이 아닙니다`였다면 `"msg": ""key" 형식이 아닙니다"`가 되어 JSON이 깨집니다. 잭슨은 이것을 `\"key\"`로 이스케이프합니다. 또 `RsData`가 바뀌면 필터 응답도 자동으로 따라갑니다.
- Q. `statusCode`도 `RsData`의 필드인데 왜 JSON에 안 나오나요?
  - A. `RsData`에서 `statusCode`에 `@JsonIgnore`가 붙어 있기 때문입니다. 상태 코드는 HTTP 응답의 상태 줄(`setStatus`)로 이미 전달되므로 본문에 또 넣지 않습니다. Jackson 3도 `com.fasterxml.jackson.annotation` 애너테이션을 그대로 읽습니다.
- Q. `new ObjectMapper()`로 만들어 쓰면 안 되나요?
  - A. 동작은 하지만, 스프링이 설정한 매퍼와 규칙이 달라질 수 있습니다. 주입받으면 컨트롤러 응답을 만드는 것과 같은 매퍼를 쓰게 되어 응답 모양이 한 가지로 맞춰집니다.
- Q. `"data": null`이 새로 붙었는데 프런트가 깨지지 않나요?
  - A. 필드가 하나 늘었을 뿐이고 `resultCode`·`msg`는 그대로입니다. 그리고 컨트롤러 쪽 오류 응답(예: 로그인 실패)은 원래부터 `"data": null`을 포함했으므로, 오히려 모든 오류 응답의 모양이 같아졌습니다.

## 커밋 004: 시큐리티의 401·403 응답 JSON도 잭슨이 만든다 (125강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `RsData`·`ObjectMapper` import, `objectMapper` 필드 추가. `authenticationEntryPoint`(401-1)와 `accessDeniedHandler`(403-1)의 응답 본문을 텍스트 블록 대신 `objectMapper.writeValueAsString(new RsData<Void>(...))`로 만듦 |

커밋 003에서 필터(`CustomAuthenticationFilter`)의 오류 응답을 잭슨으로 바꿨고, 이 커밋은 같은 125강의 남은 부분인 `SecurityConfig`를 같은 방식으로 정리합니다. 테스트는 바뀌지 않았습니다(401-1, 403-1을 확인하는 테스트가 이미 있음).

### 왜 바꾸나 (125강)

- 강의 설명: 커밋 003과 같은 "수동 JSON화 작업을 잭슨(`objectMapper`)을 이용해서 처리"를 `SecurityConfig`에도 적용합니다.
- 커밋 003까지 `SecurityConfig`에는 손으로 쓴 JSON이 두 군데 남아 있었습니다.
  - `authenticationEntryPoint`: 인증이 안 된 사용자가 로그인이 필요한 API를 부르면 시큐리티가 부르는 곳입니다. 401-1을 텍스트 블록으로 썼습니다.
  - `accessDeniedHandler`: 로그인은 했지만 권한이 모자랄 때(예: 일반 회원이 `/api/*/adm/**`) 부르는 곳입니다. 403-1을 텍스트 블록으로 썼습니다.
- 그대로 두면 생기는 문제는 커밋 003과 같습니다.
  1. **응답 모양이 다른 오류와 달라집니다.** 커밋 003 이후 필터의 401-2·401-3과 컨트롤러 쪽 오류는 모두 `{"resultCode":…,"msg":…,"data":null}`입니다. 401-1·403-1만 `data`가 없고 여러 줄인 JSON으로 남습니다. 프런트 입장에서는 같은 "오류 응답"인데 모양이 두 가지가 됩니다.
  2. **`RsData`가 바뀌어도 따라가지 않습니다.** 응답 모양을 정하는 곳이 `RsData` 레코드와 이 텍스트 블록 두 곳이 됩니다.
  3. 지금 메시지는 고정 문자열이라 이스케이프 문제는 당장 없지만, 메시지를 바꾸다가 `"`를 넣으면 바로 깨진 JSON이 됩니다.
- 이 커밋으로 프로젝트 안에서 오류 응답 JSON을 **손으로 쓰는 곳이 모두 없어집니다.** 모든 오류 응답이 `RsData` → 잭슨 한 경로로 만들어집니다.

**응답이 달라지는 것**

- 401-1: `{ "resultCode": "401-1", "msg": "로그인 후 이용해주세요." }`(여러 줄) → `{"resultCode":"401-1","msg":"로그인 후 이용해주세요.","data":null}`
- 403-1: `{ "resultCode": "403-1", "msg": "권한이 없습니다." }`(여러 줄) → `{"resultCode":"403-1","msg":"권한이 없습니다.","data":null}`
- `"data": null`이 붙는 이유와 `statusCode`가 빠지는 이유(`@JsonIgnore`)는 커밋 003과 같습니다.

### 코드 상세 설명

> 줄 번호는 004 커밋 시점의 파일 기준입니다.

**`SecurityConfig.java`**: import 두 줄

- 왜 추가했나: 응답 본문을 `RsData` 객체로 만들고, 그것을 `ObjectMapper`로 JSON 문자열로 바꾸기 위해 두 타입이 필요해졌습니다.

전 (003):

```java
 1  package com.back.global.security;
 2
 3  import lombok.RequiredArgsConstructor;
 4  import org.springframework.context.annotation.Bean;
 ...
10  import org.springframework.security.web.SecurityFilterChain;
11  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
12
13  @Configuration
```

후 (004):

```java
 1  package com.back.global.security;
 2
 3  import com.back.global.rsData.RsData;
 4  import lombok.RequiredArgsConstructor;
 5  import org.springframework.context.annotation.Bean;
 ...
11  import org.springframework.security.web.SecurityFilterChain;
12  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
13  import tools.jackson.databind.ObjectMapper;
14
15  @Configuration
```

- **[3]** `import com.back.global.rsData.RsData;`: 응답 본문의 모양을 정하는 레코드입니다. 컨트롤러·`GlobalExceptionHandler`·필터가 이미 이 타입으로 응답하므로, 시큐리티 오류도 같은 타입을 써야 모양이 하나로 맞습니다. 알파벳 순서상 `com.back…`이 `lombok…`보다 앞이라 맨 위에 들어갔습니다.
  - 이 줄 때문에 아래 줄이 모두 1줄씩 내려갑니다(전 [3~11] → 후 [4~12]).
- **[13]** `import tools.jackson.databind.ObjectMapper;`: 커밋 003의 필터와 같은 Jackson 3 패키지입니다. Spring Boot 4가 빈으로 등록하는 매퍼가 이 타입(의 하위 클래스 `JsonMapper`)이라서 `com.fasterxml.jackson.databind.ObjectMapper`(Jackson 2)로는 주입받을 수 없습니다. `tools…`가 `org…`보다 뒤라서 import 목록 맨 끝에 들어갔습니다.
  - 이 줄까지 합쳐 아래 줄이 2줄씩 내려갑니다(전 [13] `@Configuration` → 후 [15]).

**`SecurityConfig.java`**: `objectMapper` 필드

- 왜 추가했나: 람다 안에서 쓸 매퍼를 스프링 빈에서 **주입받기** 위해서입니다.

전 (003):

```java
13  @Configuration
14  @RequiredArgsConstructor
15  public class SecurityConfig {
16      private final CustomAuthenticationFilter customAuthenticationFilter;
17
18      @Bean
```

후 (004):

```java
15  @Configuration
16  @RequiredArgsConstructor
17  public class SecurityConfig {
18      private final CustomAuthenticationFilter customAuthenticationFilter;
19      private final ObjectMapper objectMapper;
20
21      @Bean
```

- **[19]** `private final ObjectMapper objectMapper;`
  - `final`이라서 [16]의 `@RequiredArgsConstructor`가 만드는 생성자 인자에 들어갑니다. 바로 위 `customAuthenticationFilter`와 같은 생성자 주입입니다. `SecurityConfig`도 `@Configuration` 빈이라 스프링이 만들 때 매퍼 빈을 넣어 줍니다.
  - `filterChain(HttpSecurity http)` 메서드의 인자로 받지 않고 필드로 둔 이유: 강의 코드와 같고, 커밋 003의 필터와도 같은 방식입니다. `@Bean` 메서드 인자로 받아도 동작은 하지만, 클래스 안 두 람다가 함께 쓰는 의존성이므로 필드가 자연스럽습니다.
  - `new ObjectMapper()`를 쓰지 않는 이유: 커밋 003과 같습니다. 컨트롤러 응답을 만드는 것과 같은 매퍼(같은 설정)를 써야 응답 규칙이 한 가지로 맞습니다.
  - 이 한 줄로 아래 줄이 1줄 더(합쳐서 3줄) 내려갑니다(전 [18] `@Bean` → 후 [21]).

**`SecurityConfig.java`**: `authenticationEntryPoint`의 401-1 본문

- 왜 바꿨나: 위 "왜 바꾸나"의 이유로, 손으로 쓴 JSON을 `RsData` + 잭슨으로 바꿉니다.

전 (003):

```java
52                                  .authenticationEntryPoint(
53                                          (request, response, authException) -> {
54                                              response.setContentType("application/json;charset=UTF-8");
55
56                                              response.setStatus(401);
57                                              response.getWriter().write(
58                                                      """
59                                                              {
60                                                                   "resultCode": "401-1",
61                                                                   "msg": "로그인 후 이용해주세요."
62                                                              }
63                                                              """
64                                              );
65                                          }
66                                  )
```

후 (004):

```java
55                                  .authenticationEntryPoint(
56                                          (request, response, authException) -> {
57                                              response.setContentType("application/json;charset=UTF-8");
58
59                                              response.setStatus(401);
60                                              response.getWriter().write(
61                                                      objectMapper.writeValueAsString(
62                                                              new RsData<Void>(
63                                                                      "401-1",
64                                                                      "로그인 후 이용해주세요."
65                                                              )
66                                                      )
67                                              );
68                                          }
69                                  )
```

- 전의 **[58~63]** 텍스트 블록 6줄을 지웠습니다. 필드 이름(`resultCode`, `msg`)과 JSON 문법(`{`, `"`, `,`)을 직접 적던 코드입니다.
- **[61~66]** 같은 6줄 자리에 잭슨 호출을 넣었습니다. 줄 수가 같아서 이 블록 아래 줄 번호는 더 밀리지 않습니다(앞의 import·필드로 생긴 3줄만 밀림).
  - **[61]** `objectMapper.writeValueAsString(...)`: [19]에서 주입받은 매퍼로 객체를 JSON 문자열로 바꿉니다. Jackson 3에서는 검사 예외를 던지지 않으므로 람다 안에 `try`를 넣지 않아도 됩니다. 이 람다는 원래 `IOException`(`getWriter()`)을 던질 수 있는 `AuthenticationEntryPoint.commence`라서, 어차피 예외 선언 문제는 없습니다.
  - **[62]** `new RsData<Void>(...)`: 본문 데이터가 없는 오류 응답이라 타입 인자를 `Void`로 줬습니다. 필터가 다루는 `ServiceException`의 `RsData<Void>`와 같은 타입입니다.
    - `new RsData<>(...)`(다이아몬드)로 쓰지 않은 이유: `writeValueAsString`의 인자 타입이 `Object`라서 다이아몬드가 추론할 대상이 없어 `RsData<Object>`가 됩니다. 결과 JSON은 같지만, "데이터 없음"이라는 뜻을 타입으로 드러내려고 `Void`를 직접 적었습니다.
  - **[63~64]** 인자 두 개짜리 생성자 `RsData(String resultCode, String msg)`를 씁니다. 이 생성자는 `data`를 `null`로 채우고, `statusCode`는 `resultCode`의 앞부분 `"401"`을 숫자로 바꿔 채웁니다. 그래서 JSON에는 `"data":null`이 붙고, `statusCode`는 `@JsonIgnore`라서 나가지 않습니다.
- **[57]** `setContentType`, **[59]** `setStatus(401)`은 그대로입니다(줄 번호만 3줄 내려감).
  - `setStatus(401)`를 `RsData`의 `statusCode()`로 바꾸지 않은 이유: 강의 코드가 그대로 두었고, 여기서는 401-1이 고정이라 값이 어긋날 일이 없습니다. 객체를 변수로 꺼내 `setStatus(rsData.statusCode())`로 쓰면 숫자를 한 곳에서만 정할 수 있지만, 이 커밋의 목표(JSON을 손으로 쓰지 않기)와는 별개라 바꾸지 않았습니다.

**`SecurityConfig.java`**: `accessDeniedHandler`의 403-1 본문

- 왜 바꿨나: 바로 위 401-1과 같은 이유입니다. 두 곳 중 하나만 바꾸면 401과 403의 응답 모양이 서로 달라집니다.

전 (003):

```java
67                                  .accessDeniedHandler(
68                                          (request, response, accessDeniedException) -> {
69                                              response.setContentType("application/json;charset=UTF-8");
70
71                                              response.setStatus(403);
72                                              response.getWriter().write(
73                                                      """
74                                                              {
75                                                                   "resultCode": "403-1",
76                                                                   "msg": "권한이 없습니다."
77                                                              }
78                                                              """
79                                              );
80                                          }
81                                  )
```

후 (004):

```java
70                                  .accessDeniedHandler(
71                                          (request, response, accessDeniedException) -> {
72                                              response.setContentType("application/json;charset=UTF-8");
73
74                                              response.setStatus(403);
75                                              response.getWriter().write(
76                                                      objectMapper.writeValueAsString(
77                                                              new RsData<Void>(
78                                                                      "403-1",
79                                                                      "권한이 없습니다."
80                                                              )
81                                                      )
82                                              );
83                                          }
84                                  )
```

- 전의 **[73~78]** 텍스트 블록 6줄을 지웠습니다.
- **[76~81]** 401-1과 같은 모양의 6줄로 바꿨습니다.
  - **[77]** `new RsData<Void>(...)`: `Void`인 이유는 401-1과 같습니다.
  - **[78~79]** `"403-1"`, `"권한이 없습니다."`: 값은 전과 같습니다. 생성자가 `resultCode`에서 `statusCode` 403을 계산합니다.
- **[72]** `setContentType`, **[74]** `setStatus(403)`은 그대로입니다(줄 번호만 3줄 내려감).
- 파일 끝은 전 [86] `}` → 후 [89] `}`로, 전체 86줄이 89줄이 되었습니다(import 2줄 + 필드 1줄).

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 실패 0). 테스트 코드는 바꾸지 않았습니다.

- 이 커밋의 변경을 지키는 기존 테스트
  - 401-1: `ApiV1PostControllerTest`의 로그인 없이 글 쓰기 테스트(241줄 `jsonPath("$.resultCode").value("401-1")`)
  - 403-1: `ApiV1AdmMemberControllerTest`(79줄, 128줄), `ApiV1AdmPostControllerTest`(69줄), `ApiV1PostControllerTest`(326줄), `ApiV1PostCommentControllerTest`(208줄)
- 이 테스트들은 `jsonPath`로 `resultCode`·`msg`만 보므로, 고치기 전(여러 줄, `data` 없음)과 후(한 줄, `"data":null`) 모두 통과합니다. 즉 "구현 전에 실패하는" 테스트는 없고, 값이 그대로인지 지키는 안전망입니다.

**실제 서버에서 확인한 것**

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` (인증 정보 없음, 003 코드 서버) | 401, `{ "resultCode": "401-1", "msg": "로그인 후 이용해주세요." }` 여러 줄, `data` 없음 |
| `GET /api/v1/adm/members` + user1 로그인 (003 코드 서버) | 403, `{ "resultCode": "403-1", "msg": "권한이 없습니다." }` 여러 줄, `data` 없음 |
| `GET /api/v1/members/me` (인증 정보 없음, 004 코드 서버) | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요.","data":null}` |
| `GET /api/v1/adm/members` + user1 로그인 (004 코드 서버) | 403, `{"resultCode":"403-1","msg":"권한이 없습니다.","data":null}` |
| `GET /api/v1/adm/members` + admin 로그인 (004 코드 서버) | 200, 회원 목록 |

- 셋째·넷째 줄이 커밋 003의 401-2·401-3과 같은 모양입니다. 이제 모든 오류 응답이 `resultCode`·`msg`·`data` 세 필드의 한 줄 JSON입니다.

**결과 화면**

전 (003): 401-1, 손으로 쓴 JSON(여러 줄, `data` 없음)

![커밋 004 전 401-1](docs/images/004-me-before.png)

후 (004): 401-1, 잭슨이 만든 JSON(`"data": null` 포함)

![커밋 004 후 401-1](docs/images/004-me.png)

전 (003): user1의 관리자 API 호출, 403-1

![커밋 004 전 403-1](docs/images/004-adm-user1-before.png)

후 (004): user1의 관리자 API 호출, 403-1

![커밋 004 후 403-1](docs/images/004-adm-user1.png)

### 확인 질문과 답

- Q. 커밋 003에서 필터를 고쳤는데 왜 `SecurityConfig`도 따로 고치나요?
  - A. 401-1·403-1은 필터가 아니라 시큐리티가 만드는 응답입니다. 필터는 "헤더가 잘못됐다"(401-2), "키가 틀렸다"(401-3)처럼 **인증을 시도하다 실패**한 경우를 처리합니다. 반면 인증 정보가 아예 없어서 로그인이 필요한 API에 못 들어갈 때(401-1)와 권한이 모자랄 때(403-1)는 필터 다음 단계에서 시큐리티가 `authenticationEntryPoint`·`accessDeniedHandler`를 부릅니다. 응답을 만드는 곳이 달라서 따로 고쳐야 합니다.
- Q. `new RsData<Void>("401-1", "로그인 후 이용해주세요.")`에서 상태 코드 401은 어디서 정해지나요?
  - A. 두 군데입니다. HTTP 상태 줄은 [59] `response.setStatus(401)`이 정하고, `RsData` 객체 안의 `statusCode`는 생성자가 `"401-1"`의 앞부분을 잘라 계산합니다. 후자는 `@JsonIgnore`라서 JSON 본문에는 나가지 않습니다.
- Q. `SecurityConfig`가 `ObjectMapper`를 주입받는데, 순환 참조 같은 문제는 없나요?
  - A. 없습니다. `ObjectMapper` 빈은 스프링 부트의 잭슨 자동 설정이 만드는 것이고 시큐리티 설정에 의존하지 않습니다. 실제로 서버가 정상 기동했고 테스트 40개가 통과했습니다.
- Q. 이제 오류 JSON을 손으로 쓰는 곳이 남아 있나요?
  - A. 없습니다. 필터(커밋 003), 시큐리티 설정(이 커밋), 컨트롤러·`GlobalExceptionHandler`(원래부터 스프링이 잭슨으로 직렬화) 모두 `RsData`를 잭슨이 JSON으로 만듭니다.

**IntelliJ에서 열 파일**

- `src/main/java/com/back/global/security/SecurityConfig.java`

## 커밋 005: JSON 만들기를 `Ut.json.toString`으로 모은다 (126강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/standard/util/Ut.java` | `ObjectMapper` import 추가. 중첩 클래스 `Ut.json`(정적 `ObjectMapper` 하나 + `toString(Object)`, `toString(Object, String)`) 추가 |
| `src/main/java/com/back/global/security/CustomAuthenticationFilter.java` | `Ut` import 추가, `ObjectMapper` import·필드 삭제. 오류 응답을 `Ut.json.toString(rsData)`로 만듦 |
| `src/main/java/com/back/global/security/SecurityConfig.java` | `Ut` import 추가, `ObjectMapper` import·필드 삭제. 401-1·403-1 응답을 `Ut.json.toString(new RsData<Void>(...))`로 만듦 |

테스트는 바뀌지 않았습니다. API 응답도 커밋 004와 글자 하나 다르지 않습니다(아래 "실제 서버에서 확인한 것").

### 왜 바꾸나 (126강)

- 커밋 003·004에서 오류 응답 JSON을 잭슨이 만들게 했는데, 그러려고 **JSON이 필요한 클래스마다 `ObjectMapper`를 필드로 주입**받았습니다. `CustomAuthenticationFilter`와 `SecurityConfig` 두 곳입니다.
- 이 방식의 불편한 점
  1. **JSON 한 줄이 필요할 때마다 그 클래스가 빈이어야 하고, 필드·import를 늘려야 합니다.** 정적 메서드, 엔티티, DTO, 테스트 도우미처럼 주입을 받을 수 없는 곳에서는 쓸 수도 없습니다.
  2. **`writeValueAsString`을 부르는 코드가 흩어집니다.** 실패했을 때 어떻게 할지(예외를 던질지, 기본값을 줄지)를 정하는 곳이 호출하는 곳마다 따로 생깁니다.
- 그래서 이 프로젝트에 이미 있는 유틸리티 클래스 `Ut`에 `jwt`와 나란히 `json`을 두고, "객체 → JSON 문자열"을 **어디서나 `Ut.json.toString(객체)` 한 줄로** 부르게 했습니다. `Ut.jwt.toString(...)`이 "값 → JWT 문자열"인 것과 이름 규칙도 같습니다.
- 이 커밋으로 `CustomAuthenticationFilter`와 `SecurityConfig`는 잭슨을 직접 알 필요가 없어졌습니다. 잭슨 타입을 import하는 곳은 `Ut.java` 하나뿐입니다.

**커밋 003에서 "주입받는 게 낫다"고 했는데 왜 `new ObjectMapper()`인가**

- 커밋 003의 확인 질문에서 "`new ObjectMapper()`로 만들면 스프링이 설정한 매퍼와 규칙이 달라질 수 있다"고 적었습니다. 이 커밋의 `Ut.json`은 바로 그 `new ObjectMapper()`를 씁니다. 정적 유틸리티 클래스는 스프링 빈이 아니라서 생성자 주입을 받을 수 없기 때문입니다.
- 지금 당장은 차이가 없습니다. 이 프로젝트는 잭슨 설정(`spring.jackson.*`, 커스텀 모듈)을 따로 두지 않았고, 오류 응답의 `RsData`는 문자열과 `null`만 담습니다. 그래서 스프링의 매퍼로 만들든 새 매퍼로 만들든 같은 JSON이 나옵니다(아래 표에서 004와 같은 응답 확인).
- 다만 날짜(`LocalDateTime`) 같은 값을 `Ut.json`으로 바꿀 일이 생기면 규칙이 갈라질 수 있습니다. 다음 강의(127강)에서 `Ut.json`이 스프링의 매퍼를 꺼내 쓰도록 바꿉니다. 이 커밋은 "호출하는 곳을 한 줄로 모으기"까지이고, "어떤 매퍼를 쓰느냐"는 `Ut.java` 한 곳만 고치면 되도록 만들어 둔 것입니다.

### 코드 상세 설명

> 줄 번호는 005 커밋 시점의 파일 기준입니다.

**`Ut.java`**: import

- 왜 추가했나: 아래 `json` 클래스가 `ObjectMapper` 필드를 갖기 때문입니다.

전 (004):

```java
 3  import io.jsonwebtoken.Claims;
 4  import io.jsonwebtoken.ClaimsBuilder;
 5  import io.jsonwebtoken.Jwts;
 6  import io.jsonwebtoken.security.Keys;
 7
 8  import javax.crypto.SecretKey;
```

후 (005):

```java
 3  import io.jsonwebtoken.Claims;
 4  import io.jsonwebtoken.ClaimsBuilder;
 5  import io.jsonwebtoken.Jwts;
 6  import io.jsonwebtoken.security.Keys;
 7  import tools.jackson.databind.ObjectMapper;
 8
 9  import javax.crypto.SecretKey;
```

- **[7]** `import tools.jackson.databind.ObjectMapper;`: 커밋 003·004와 같은 Jackson 3 패키지입니다. Spring Boot 4가 가져오는 잭슨이 Jackson 3이라서, 의존성을 따로 추가하지 않아도 이 타입이 있습니다. Jackson 2의 `com.fasterxml.jackson.databind.ObjectMapper`를 쓰면 스프링이 쓰는 잭슨과 버전이 갈라집니다.
  - `io…` 다음, `javax…` 앞에 들어간 이유: 일반 import(`io`, `tools`)를 먼저 알파벳 순으로 두고, `javax`·`java` 묶음을 빈 줄 뒤에 두는 IntelliJ 기본 정렬을 따랐습니다.
- 이 한 줄 때문에 아래 줄이 모두 1줄씩 내려갑니다(전 [14] `public class Ut {` → 후 [15], `jwt` 클래스 끝 전 [70] → 후 [71]).

**`Ut.java`**: `json` 클래스 추가

- 왜 추가했나: 위 "왜 바꾸나"의 두 불편(주입이 필요함, 호출 코드가 흩어짐)을 없애려고, JSON 만들기를 정적 메서드 하나로 모았습니다.

전 (004):

```java
66              } catch (Exception e) {
67                  return null;
68              }
69          }
70      }
71  }
```

후 (005):

```java
67              } catch (Exception e) {
68                  return null;
69              }
70          }
71      }
72
73      public static class json {
74          private static final ObjectMapper objectMapper = new ObjectMapper();
75
76          public static String toString(Object object) {
77              return toString(object, null);
78          }
79
80          public static String toString(Object object, String defaultValue) {
81              try {
82                  return objectMapper.writeValueAsString(object);
83              } catch (Exception e) {
84                  return defaultValue;
85              }
86          }
87      }
88  }
```

- **[71]** `jwt` 클래스의 닫는 괄호입니다(1줄 내려감). **[72]** 빈 줄로 `jwt`와 `json`을 나눕니다.
- **[73]** `public static class json`
  - `static` 중첩 클래스라서 `Ut` 객체 없이 `Ut.json.toString(...)`으로 부릅니다. `jwt`와 같은 모양입니다.
  - 이름이 소문자 `json`인 이유: 클래스 이름 관례(대문자 시작)를 일부러 어기고, 부르는 쪽에서 `Ut.json.toString`이 "Ut의 json 기능"처럼 읽히게 한 것입니다. 바로 위 `jwt`도 같은 이유로 소문자입니다.
  - 새 파일(`JsonUtil` 등)로 따로 만들지 않은 이유: JWT와 JSON 모두 "값을 문자열로 바꾸는 작은 도구"라서 한 곳(`Ut`)에 모아 두면 찾기 쉽습니다.
- **[74]** `private static final ObjectMapper objectMapper = new ObjectMapper();`
  - `static`: 정적 메서드에서 쓰려면 필드도 정적이어야 합니다. 클래스가 처음 쓰일 때 한 번만 만들어집니다.
  - `final`: 한 번 만든 매퍼를 바꿔 끼우지 않습니다. `ObjectMapper`는 설정을 마친 뒤에는 여러 스레드가 동시에 써도 안전하므로, 요청마다 새로 만들지 않고 하나를 같이 씁니다. 만드는 비용이 커서 매번 `new`하면 느려집니다.
  - `private`: 바깥에서 이 매퍼를 직접 꺼내 설정을 바꾸지 못하게 합니다. 바깥은 `toString`만 씁니다.
  - 스프링 빈 매퍼를 주입받지 않은 이유: 위 "왜 `new ObjectMapper()`인가"에 적었습니다(127강에서 바뀜).
- **[76~78]** `toString(Object object)`
  - 가장 흔한 쓰임("그냥 JSON으로 바꿔 줘")을 위한 짧은 형태입니다. 실패하면 `null`을 돌려주도록 아래 두 인자 메서드에 `null`을 넘깁니다.
  - 메서드를 두 개로 나눈 이유: 기본값이 필요 없는 곳(필터·시큐리티 설정)에서는 인자를 하나만 쓰고, 필요한 곳에서만 두 번째 인자를 쓰게 하려는 것입니다. 자바에는 기본 인자가 없어서 오버로딩으로 만듭니다.
- **[80~86]** `toString(Object object, String defaultValue)`
  - **[82]** `objectMapper.writeValueAsString(object)`: 커밋 003·004에서 필터·시큐리티 설정이 직접 부르던 그 메서드입니다. 이제 프로젝트에서 이 메서드를 부르는 곳은 여기 하나입니다.
  - **[83~85]** `catch (Exception e) { return defaultValue; }`: 직렬화에 실패하면 예외를 밖으로 던지지 않고 기본값을 돌려줍니다.
    - 왜 예외 대신 기본값인가: 이 메서드는 주로 "응답 본문을 쓰는 중"에 불립니다. 오류 응답을 만들다가 또 예외가 나면 처리할 곳이 없습니다. 부르는 쪽이 실패를 직접 다루고 싶으면 두 번째 인자로 대체 문자열을 줄 수 있습니다.
    - `Exception`으로 넓게 잡는 이유: Jackson 3의 예외(`JacksonException`)는 `RuntimeException` 계열이라 컴파일러가 잡으라고 강요하지 않습니다. 그래서 일부러 잡아야 하고, 어떤 이유로 실패하든 같은 처리를 하려고 가장 넓은 타입을 썼습니다. 바로 위 `jwt.isValid`·`jwt.payload`가 실패 시 `false`·`null`을 돌려주는 것과 같은 방식입니다.
- **[88]** `Ut` 클래스의 닫는 괄호입니다. 파일이 71줄에서 88줄이 되었습니다(import 1줄 + 빈 줄 1줄 + `json` 클래스 15줄).

**`CustomAuthenticationFilter.java`**: import

- 왜 바꿨나: 필터가 더는 `ObjectMapper`를 직접 쓰지 않고 `Ut.json`을 쓰기 때문입니다.

전 (004):

```java
 7  import com.back.global.rsData.RsData;
 8  import jakarta.servlet.FilterChain;
 ...
19  import org.springframework.stereotype.Component;
20  import org.springframework.web.filter.OncePerRequestFilter;
21  import tools.jackson.databind.ObjectMapper;
22
23  import java.io.IOException;
```

후 (005):

```java
 7  import com.back.global.rsData.RsData;
 8  import com.back.standard.util.Ut;
 9  import jakarta.servlet.FilterChain;
 ...
20  import org.springframework.stereotype.Component;
21  import org.springframework.web.filter.OncePerRequestFilter;
22
23  import java.io.IOException;
```

- **[8]** `import com.back.standard.util.Ut;` 추가: 아래 [45]에서 `Ut.json.toString`을 부르기 위해서입니다. `com.back.global…` 다음, `jakarta…` 앞이 알파벳 순서 자리입니다. 이 줄 때문에 [9~21]이 1줄씩 내려갑니다.
- 전 **[21]** `import tools.jackson.databind.ObjectMapper;` 삭제: 아래 필드를 지우면서 이 파일에서 `ObjectMapper`를 쓰는 곳이 없어졌습니다. 쓰지 않는 import를 남기면 IntelliJ가 회색으로 경고하고, 읽는 사람이 "잭슨을 직접 쓰나?" 하고 오해합니다.
- 한 줄 추가, 한 줄 삭제라서 [23] `import java.io.IOException;`부터는 줄 번호가 004와 같습니다.

**`CustomAuthenticationFilter.java`**: `objectMapper` 필드 삭제

- 왜 지웠나: 커밋 003에서 오류 응답을 만들려고 주입받았던 필드입니다. 그 역할을 이제 `Ut.json`이 하므로 필요 없습니다.

전 (004):

```java
28  @Component
29  @RequiredArgsConstructor
30  public class CustomAuthenticationFilter extends OncePerRequestFilter {
31      private final MemberService memberService;
32      private final Rq rq;
33      private final ObjectMapper objectMapper;
34
```

후 (005):

```java
28  @Component
29  @RequiredArgsConstructor
30  public class CustomAuthenticationFilter extends OncePerRequestFilter {
31      private final MemberService memberService;
32      private final Rq rq;
33
```

- 전 **[33]** `private final ObjectMapper objectMapper;` 삭제
  - `@RequiredArgsConstructor`가 만드는 생성자에서 `ObjectMapper` 인자도 함께 빠집니다. 필터가 스프링에게 받아야 하는 의존성이 `MemberService`, `Rq` 둘로 줄었습니다.
  - 이 한 줄 때문에 아래 줄이 모두 1줄씩 올라갑니다(전 [35] `doFilterInternal` → 후 [34]).

**`CustomAuthenticationFilter.java`**: 오류 응답 본문 만들기

- 왜 바꿨나: 같은 일을 `Ut.json.toString`으로 합니다. 응답 내용은 그대로입니다.

전 (004):

```java
41          } catch (ServiceException e) {
42              RsData<Void> rsData = e.getRsData();
43              response.setContentType("application/json;charset=UTF-8");
44              response.setStatus(rsData.statusCode());
45              response.getWriter().write(
46                      objectMapper.writeValueAsString(rsData)
47              );
48          }
```

후 (005):

```java
40          } catch (ServiceException e) {
41              RsData<Void> rsData = e.getRsData();
42              response.setContentType("application/json;charset=UTF-8");
43              response.setStatus(rsData.statusCode());
44              response.getWriter().write(
45                      Ut.json.toString(rsData)
46              );
47          }
```

- **[45]** `objectMapper.writeValueAsString(rsData)` → `Ut.json.toString(rsData)`
  - 넘기는 값(`rsData`)과 나오는 JSON은 같습니다. 바뀐 것은 "누가 `writeValueAsString`을 부르느냐"뿐입니다.
  - 인자 하나짜리를 쓴 이유: `RsData`는 문자열·`null`만 담은 레코드라 직렬화가 실패할 일이 사실상 없습니다. 기본값을 따로 줄 필요가 없습니다.
- [40~44], [46~47]은 내용이 그대로이고 줄 번호만 1줄씩 올라갔습니다. 파일이 145줄에서 144줄이 되었습니다(import +1, -1, 필드 -1).

**`SecurityConfig.java`**: import

- 왜 바꿨나: 필터와 같은 이유입니다. `ObjectMapper` 대신 `Ut`를 씁니다.

전 (004):

```java
 3  import com.back.global.rsData.RsData;
 4  import lombok.RequiredArgsConstructor;
 ...
12  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
13  import tools.jackson.databind.ObjectMapper;
14
15  @Configuration
```

후 (005):

```java
 3  import com.back.global.rsData.RsData;
 4  import com.back.standard.util.Ut;
 5  import lombok.RequiredArgsConstructor;
 ...
13  import org.springframework.security.web.authentication.UsernamePasswordAuthenticationFilter;
14
15  @Configuration
```

- **[4]** `import com.back.standard.util.Ut;` 추가: 아래 [60], [75]에서 쓰기 위해서입니다. `com.back.global…` 다음, `lombok…` 앞이 알파벳 순서 자리입니다. 이 줄 때문에 [5~13]이 1줄씩 내려갑니다.
- 전 **[13]** `import tools.jackson.databind.ObjectMapper;` 삭제: 커밋 004에서 넣은 import입니다. 아래 필드를 지우면서 쓰는 곳이 없어졌습니다.
- `RsData` import([3])는 그대로 둡니다. 응답 본문을 여전히 `new RsData<Void>(...)`로 만들기 때문입니다.
- 한 줄 추가, 한 줄 삭제라서 [15] `@Configuration`은 004와 같은 줄입니다.

**`SecurityConfig.java`**: `objectMapper` 필드 삭제

- 왜 지웠나: 커밋 004에서 401-1·403-1 응답을 만들려고 주입받았던 필드입니다. 이제 `Ut.json`이 대신합니다.

전 (004):

```java
15  @Configuration
16  @RequiredArgsConstructor
17  public class SecurityConfig {
18      private final CustomAuthenticationFilter customAuthenticationFilter;
19      private final ObjectMapper objectMapper;
20
21      @Bean
```

후 (005):

```java
15  @Configuration
16  @RequiredArgsConstructor
17  public class SecurityConfig {
18      private final CustomAuthenticationFilter customAuthenticationFilter;
19
20      @Bean
```

- 전 **[19]** `private final ObjectMapper objectMapper;` 삭제: `@RequiredArgsConstructor` 생성자의 인자도 `customAuthenticationFilter` 하나로 줄어듭니다.
  - `@RequiredArgsConstructor`는 지우지 않습니다. `customAuthenticationFilter`를 주입받는 데 여전히 필요합니다.
- 이 한 줄 때문에 아래 줄이 모두 1줄씩 올라갑니다(전 [21] `@Bean` → 후 [20]).

**`SecurityConfig.java`**: 401-1·403-1 응답 본문 만들기

- 왜 바꿨나: 필터와 같습니다. `new RsData<Void>(...)`를 넘기는 부분은 그대로이고, 그것을 JSON으로 바꾸는 호출만 `Ut.json.toString`으로 바꿨습니다.

전 (004):

```java
59                                              response.setStatus(401);
60                                              response.getWriter().write(
61                                                      objectMapper.writeValueAsString(
62                                                              new RsData<Void>(
63                                                                      "401-1",
64                                                                      "로그인 후 이용해주세요."
65                                                              )
66                                                      )
67                                              );
 ...
74                                              response.setStatus(403);
75                                              response.getWriter().write(
76                                                      objectMapper.writeValueAsString(
77                                                              new RsData<Void>(
78                                                                      "403-1",
79                                                                      "권한이 없습니다."
80                                                              )
81                                                      )
82                                              );
```

후 (005):

```java
58                                              response.setStatus(401);
59                                              response.getWriter().write(
60                                                      Ut.json.toString(
61                                                              new RsData<Void>(
62                                                                      "401-1",
63                                                                      "로그인 후 이용해주세요."
64                                                              )
65                                                      )
66                                              );
 ...
73                                              response.setStatus(403);
74                                              response.getWriter().write(
75                                                      Ut.json.toString(
76                                                              new RsData<Void>(
77                                                                      "403-1",
78                                                                      "권한이 없습니다."
79                                                              )
80                                                      )
81                                              );
```

- **[60]** `objectMapper.writeValueAsString(` → `Ut.json.toString(`: `authenticationEntryPoint`(401-1)의 본문입니다.
- **[75]** `objectMapper.writeValueAsString(` → `Ut.json.toString(`: `accessDeniedHandler`(403-1)의 본문입니다.
- 괄호를 여는 위치와 안쪽 `new RsData<Void>(...)` 줄은 그대로라서, 바뀐 줄은 각각 한 줄씩입니다. 나머지 줄은 내용이 같고 번호만 1줄씩 올라갔습니다.
- 파일 끝은 전 [89] `}` → 후 [88] `}`로, 89줄이 88줄이 되었습니다(import +1, -1, 필드 -1).

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 실패 0). 테스트 코드는 바꾸지 않았습니다.

- 401-1·401-2·403-1을 확인하는 기존 테스트(커밋 003의 `t8`, 커밋 004에 적은 401-1·403-1 테스트들)가 그대로 통과합니다. 응답 모양을 지키는 안전망이고, 이 커밋은 응답을 바꾸지 않으므로 "구현 전에 실패하는" 테스트는 없습니다.

**실제 서버에서 확인한 것** (005 코드 서버)

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` (인증 정보 없음) | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요.","data":null}` |
| `GET /api/v1/members/me` + `Authorization: key` | 401, `{"resultCode":"401-2","msg":"Authorization 헤더가 Bearer 형식이 아닙니다.","data":null}` |
| `GET /api/v1/members/me` + `Bearer wrong-api-key` | 401, `{"resultCode":"401-3","msg":"API 키가 유효하지 않습니다.","data":null}` |
| `GET /api/v1/adm/members` + user1 로그인 | 403, `{"resultCode":"403-1","msg":"권한이 없습니다.","data":null}` |
| `GET /api/v1/members/me` + user1 로그인 | 200, user1(id 3) |

- 넷 다 커밋 003·004에서 확인한 응답과 같습니다. `new ObjectMapper()`로 만든 매퍼도 `"data": null`을 쓰고, `@JsonIgnore`가 붙은 `statusCode`는 빼는 것을 확인했습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![커밋 005 변경점](docs/images/005-diff.png)

### 확인 질문과 답

- Q. 커밋 003·004에서는 주입받은 매퍼를 썼는데, 이제 `new ObjectMapper()`면 퇴보 아닌가요?
  - A. 지금은 결과가 같습니다. 이 프로젝트에 잭슨 설정이 따로 없어서 스프링의 매퍼와 새 매퍼가 같은 JSON을 만듭니다(위 표). 대신 JSON 만들기가 `Ut.json` 한 곳으로 모였으므로, 스프링의 매퍼를 쓰도록 바꿀 때 `Ut.java`만 고치면 됩니다. 127강에서 그렇게 합니다.
- Q. `ObjectMapper`를 `static` 필드 하나로 여러 요청이 같이 써도 되나요?
  - A. 됩니다. `ObjectMapper`는 설정을 마친 뒤에는 스레드 안전합니다. 오히려 요청마다 새로 만들면 내부 캐시를 매번 다시 채우느라 느려집니다. 스프링의 매퍼 빈도 앱 전체에 하나뿐입니다.
- Q. `toString`이 실패하면 `null`을 돌려주는데, 그럼 응답 본문에 `null`이 쓰이나요?
  - A. 아닙니다. `PrintWriter.write(String)`에 `null`을 넘기면 `NullPointerException`이 납니다(`print(null)`과 달리 `"null"`을 쓰지 않습니다). 다만 `RsData`는 문자열과 `null`만 담은 레코드라 직렬화가 실패할 일이 사실상 없습니다. 실패가 걱정되는 값이라면 `Ut.json.toString(객체, "{}")`처럼 두 번째 인자로 대체 문자열을 줄 수 있습니다.
- Q. `Object.toString()`과 이름이 같은데 헷갈리지 않나요?
  - A. `Ut.json.toString(x)`는 정적 메서드이고 인자를 받으므로 `x.toString()`과는 다른 메서드입니다. "x를 JSON 문자열로"라는 뜻으로 `Ut.jwt.toString(...)`(값을 JWT 문자열로)과 이름을 맞춘 것입니다.

**IntelliJ에서 열 파일**

- `src/main/java/com/back/standard/util/Ut.java`
- `src/main/java/com/back/global/security/CustomAuthenticationFilter.java`
- `src/main/java/com/back/global/security/SecurityConfig.java`

## 커밋 006: `Ut.json`이 스프링이 만든 `ObjectMapper`를 쓴다 (127강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/app/AppConfig.java` | `Ut`·`PostConstruct`·`Getter`·`ObjectMapper` import 추가. 정적 필드 `objectMapper`(+ `@Getter`), 이것을 채우는 `@Autowired` 세터, `Ut.json.objectMapper`에 넘겨 주는 `@PostConstruct` 메서드 추가 |
| `src/main/java/com/back/standard/util/Ut.java` | `Ut.json`의 매퍼 필드를 `private static final … = new ObjectMapper()`에서 `public static ObjectMapper objectMapper;`(값 없음)로 바꿈 |

테스트는 바뀌지 않았습니다. API 응답도 커밋 005와 같습니다(아래 "실제 서버에서 확인한 것").

### 왜 바꾸나 (127강)

- 커밋 005의 `Ut.json`은 `new ObjectMapper()`로 **자기 매퍼를 따로** 만들었습니다. 스프링 부트도 앱이 뜰 때 `ObjectMapper` 빈을 하나 만듭니다. 컨트롤러가 돌려준 객체를 응답 JSON으로 바꿀 때 쓰는 매퍼가 바로 이 빈입니다.
- 매퍼가 둘이면 **같은 객체가 어디서 JSON이 되느냐에 따라 모양이 달라질 수 있습니다.** 스프링 부트는 빈 매퍼에 `spring.jackson.*` 설정, 등록된 잭슨 모듈, 날짜 형식 같은 규칙을 입혀 둡니다. `new ObjectMapper()`는 그런 설정을 하나도 모릅니다. 지금은 `RsData`가 문자열과 `null`만 담아서 차이가 없지만, 나중에 설정을 하나 넣으면 컨트롤러 응답에는 적용되고 필터·시큐리티의 오류 응답에는 적용되지 않는 일이 생깁니다.
- 그래서 `Ut.json`도 **스프링의 매퍼 빈을 쓰게** 했습니다. 커밋 005에서 JSON 만들기를 `Ut.json` 한 곳으로 모아 둔 덕분에, 부르는 쪽(`CustomAuthenticationFilter`, `SecurityConfig`)은 한 줄도 고치지 않았습니다.

**문제: 정적 유틸리티는 주입을 받을 수 없다**

- `Ut`는 스프링 빈이 아닙니다. 그래서 생성자 주입도, `@Autowired` 필드 주입도 받을 수 없습니다. 스프링이 만든 객체를 누군가 **바깥에서 넣어 줘야** 합니다.
- 이 프로젝트에는 이미 같은 일을 하는 곳이 있습니다. `AppConfig`가 `@Autowired` 세터로 `Environment`를 받아 정적 필드에 넣고, `AppConfig.isDev()` 같은 정적 메서드로 어디서나 쓰게 합니다([16~21]). 매퍼도 같은 방식으로 `AppConfig`가 받아 둡니다.

**강의의 두 단계를 한 커밋으로 합쳤습니다**

- 강의는 두 번에 나눠 고칩니다. 첫 번째(참고 커밋 127)는 `Ut.json`이 쓸 때마다 `AppConfig.getObjectMapper()`를 **꺼내 가게** 했고, 두 번째(127-2)는 `AppConfig`가 앱이 뜰 때 `Ut.json.objectMapper`에 **넣어 주게** 바꿨습니다.
- 두 번째가 첫 번째를 고친 이유: 첫 방식에서는 `com.back.standard.util.Ut`(어느 프로젝트에 가져가도 되는 범용 도구)가 `com.back.global.app.AppConfig`(이 앱의 설정)를 import합니다. 범용 도구가 특정 앱을 알게 되는 방향이라, `Ut`만 떼어 쓰거나 테스트하기 어려워집니다. 넣어 주는 방식으로 바꾸면 **`AppConfig`가 `Ut`를 알고, `Ut`는 `AppConfig`를 모릅니다.** 의존 방향이 "앱 → 도구" 한쪽으로만 흐릅니다.
- 두 번째 변경은 첫 번째 변경을 되돌리는 줄이 대부분이라(`Ut`의 `AppConfig` import 추가 → 삭제, `AppConfig.getObjectMapper()` 호출 → 다시 `objectMapper`), 따로 커밋하면 중간 상태를 설명하고 곧바로 지우게 됩니다. 그래서 최종 모양만 한 커밋으로 남겼습니다.

### 코드 상세 설명

> 줄 번호는 006 커밋 시점의 파일 기준입니다.

**`AppConfig.java`**: import

- 왜 추가했나: 아래에 새로 쓰는 `Ut`, `@PostConstruct`, `@Getter`, `ObjectMapper` 네 가지 때문입니다.

전 (005):

```java
 1  package com.back.global.app;
 2
 3  import org.springframework.beans.factory.annotation.Autowired;
 4  import org.springframework.context.annotation.Bean;
 5  import org.springframework.context.annotation.Configuration;
 6  import org.springframework.core.env.Environment;
 7  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
 8  import org.springframework.security.crypto.password.PasswordEncoder;
 9
10  @Configuration
```

후 (006):

```java
 1  package com.back.global.app;
 2
 3  import com.back.standard.util.Ut;
 4  import jakarta.annotation.PostConstruct;
 5  import lombok.Getter;
 6  import org.springframework.beans.factory.annotation.Autowired;
 7  import org.springframework.context.annotation.Bean;
 8  import org.springframework.context.annotation.Configuration;
 9  import org.springframework.core.env.Environment;
10  import org.springframework.security.crypto.bcrypt.BCryptPasswordEncoder;
11  import org.springframework.security.crypto.password.PasswordEncoder;
12  import tools.jackson.databind.ObjectMapper;
13
14  @Configuration
```

- **[3]** `import com.back.standard.util.Ut;`: [54]에서 `Ut.json.objectMapper`에 값을 넣기 위해서입니다. 위 "두 단계" 설명처럼, 의존은 `AppConfig → Ut` 방향으로만 생깁니다.
- **[4]** `import jakarta.annotation.PostConstruct;`: [52]의 어노테이션입니다. 스프링 6부터는 `javax.annotation`이 아니라 `jakarta.annotation` 패키지입니다. 별도 의존성 없이 스프링 부트가 가져옵니다.
- **[5]** `import lombok.Getter;`: [44]에서 정적 필드의 getter를 만들기 위해서입니다. 이 프로젝트는 이미 롬복을 쓰고 있습니다(`@RequiredArgsConstructor` 등).
- **[12]** `import tools.jackson.databind.ObjectMapper;`: [45]의 필드 타입입니다. 커밋 003~005와 같은 Jackson 3 패키지입니다. Spring Boot 4가 만드는 매퍼 빈이 Jackson 3 타입이라서, Jackson 2의 `com.fasterxml…ObjectMapper`로 받으면 맞는 빈이 없어 앱이 뜨지 않습니다.
- 정렬: `com` → `jakarta` → `lombok` → `org` → `tools` 알파벳 순(IntelliJ 기본)입니다. 위에 3줄이 들어가서 [3~8]의 스프링 import가 [6~11]로 3줄씩 내려가고, [12]가 1줄 더 들어가서 `@Configuration`은 전 [10] → 후 [14]로 4줄 내려갑니다. 그 아래 `environment` 필드, `isDev()`~`passwordEncoder()`도 모두 4줄씩 내려갔고 내용은 그대로입니다(`passwordEncoder()`의 닫는 괄호: 전 [38] → 후 [42]).

**`AppConfig.java`**: 매퍼를 받아 두고 `Ut.json`에 넘겨 주기

- 왜 추가했나: `Ut`는 빈이 아니라 주입을 받지 못하므로, 빈인 `AppConfig`가 스프링의 매퍼를 대신 받아 `Ut.json`에 넣어 줍니다.

전 (005):

```java
35      @Bean
36      public PasswordEncoder passwordEncoder() {
37          return new BCryptPasswordEncoder();
38      }
39  }
```

후 (006):

```java
39      @Bean
40      public PasswordEncoder passwordEncoder() {
41          return new BCryptPasswordEncoder();
42      }
43
44      @Getter
45      private static ObjectMapper objectMapper;
46
47      @Autowired
48      public void setObjectMapper(ObjectMapper objectMapper) {
49          AppConfig.objectMapper = objectMapper;
50      }
51
52      @PostConstruct
53      public void postConstruct() {
54          Ut.json.objectMapper = objectMapper;
55      }
56  }
```

- **[44]** `@Getter`: 롬복이 정적 필드에 붙으면 `public static ObjectMapper getObjectMapper()`를 만들어 줍니다. 그래서 `Ut` 말고도 빈이 아닌 다른 곳에서 `AppConfig.getObjectMapper()`로 스프링의 매퍼를 꺼낼 수 있습니다(강의의 첫 단계에서 `Ut.json`이 이 메서드를 썼고, 두 번째 단계 뒤에도 남겨 둡니다).
- **[45]** `private static ObjectMapper objectMapper;`
  - `static`: 위 `environment`([16])와 같은 이유로, 정적 메서드(`getObjectMapper()`)에서 꺼내 쓰려면 필드도 정적이어야 합니다.
  - `final`이 아닌 이유: 값이 선언할 때가 아니라 [49]의 세터에서 들어오기 때문입니다. 정적 `final` 필드는 클래스가 로드될 때 값을 가져야 해서 나중에 넣을 수 없습니다.
  - `private`: 바깥에서 값을 바꾸지 못하게 하고, 읽기는 [44]의 getter로만 합니다.
- **[47~50]** `@Autowired public void setObjectMapper(ObjectMapper objectMapper)`
  - 스프링은 `AppConfig` 빈을 만든 뒤 `@Autowired`가 붙은 메서드를 불러, 인자 타입에 맞는 빈(스프링 부트가 만든 매퍼)을 넣어 줍니다. 이것을 정적 필드에 옮겨 담습니다.
  - 정적 필드에 `@Autowired`를 바로 붙이지 않은 이유: 스프링은 정적 필드에는 주입하지 않습니다(경고만 남기고 건너뜁니다). 그래서 인스턴스 메서드로 받아 정적 필드에 대입합니다. 바로 위 `setEnvironment`([18~21])와 같은 모양입니다.
  - **[49]** `AppConfig.objectMapper = objectMapper;`: 인자 이름과 필드 이름이 같아서, 정적 필드를 클래스 이름으로 가리켜 구분합니다. 정적 필드라 `this.objectMapper`는 쓰지 않습니다.
- **[52~55]** `@PostConstruct public void postConstruct()`
  - `@PostConstruct`가 붙은 메서드는 스프링이 그 빈의 주입을 **모두 마친 직후** 한 번 부릅니다. 그래서 [49]에서 매퍼가 들어온 뒤에 실행된다는 것이 보장됩니다.
  - **[54]** `Ut.json.objectMapper = objectMapper;`: 받아 둔 스프링의 매퍼를 `Ut.json`에 넣어 줍니다. 이 줄이 실행된 뒤부터 `Ut.json.toString(...)`은 스프링의 매퍼로 JSON을 만듭니다.
  - 세터 안에서 바로 넣지 않고 따로 둔 이유: 세터는 "`AppConfig`가 받는 일", `postConstruct`는 "받은 것으로 다른 곳을 준비하는 일"로 역할을 나눈 것입니다. 나중에 `Ut`의 다른 기능에 넘길 값이 늘어나도 초기화 코드를 이 메서드 한 곳에 모을 수 있습니다. 세터 안에 [54]를 같이 써도 동작은 같습니다.
- 파일이 39줄에서 56줄이 되었습니다(import 4줄 + 빈 줄과 새 코드 13줄).

**`Ut.java`**: 매퍼 필드

- 왜 바꿨나: 이제 매퍼를 스스로 만들지 않고 `AppConfig`가 넣어 주는 것을 씁니다.

전 (005):

```java
73      public static class json {
74          private static final ObjectMapper objectMapper = new ObjectMapper();
75
```

후 (006):

```java
73      public static class json {
74          public static ObjectMapper objectMapper;
75
```

- **[74]** `private static final ObjectMapper objectMapper = new ObjectMapper();` → `public static ObjectMapper objectMapper;`
  - `= new ObjectMapper()` 삭제: 스프링 설정을 모르는 별도 매퍼를 더는 만들지 않습니다. 커밋 005의 "왜 `new ObjectMapper()`인가"에서 남겨 둔 숙제를 여기서 풉니다.
  - `final` 삭제: 값을 바깥([54])에서 나중에 넣어야 하므로 `final`일 수 없습니다.
  - `private` → `public`: 다른 패키지(`com.back.global.app`)의 `AppConfig`가 대입해야 해서 열었습니다. 세터 메서드를 따로 만들 수도 있지만, 강의는 필드 하나를 여는 쪽을 택했습니다. 대가로 아무 곳에서나 바꿔 끼울 수 있게 되었으므로, 이 필드에 대입하는 곳은 `AppConfig` 하나로 지킵니다.
- `import tools.jackson.databind.ObjectMapper;`([7])는 필드 타입으로 계속 쓰므로 그대로 둡니다. [82] `objectMapper.writeValueAsString(object)`도 글자는 같지만, 이제 가리키는 매퍼가 스프링의 빈입니다.
- 줄 수는 88줄 그대로이고, 다른 줄 번호도 바뀌지 않았습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 실패 0). 테스트 코드는 바꾸지 않았습니다.

- 401-1·401-2·401-3·403-1을 확인하는 기존 테스트가 그대로 통과합니다. 테스트 클래스 6개가 모두 스프링 컨텍스트를 띄우므로(`@SpringBootTest`), `AppConfig.postConstruct()`가 실행된 뒤의 `Ut.json`(스프링의 매퍼)으로 오류 응답이 만들어진다는 것도 함께 확인됩니다. 응답을 바꾸지 않는 커밋이라 "구현 전에 실패하는" 테스트는 없습니다.

**실제 서버에서 확인한 것** (006 코드 서버)

| 요청 | 결과 |
|---|---|
| `GET /api/v1/members/me` (인증 정보 없음) | 401, `{"resultCode":"401-1","msg":"로그인 후 이용해주세요.","data":null}` |
| `GET /api/v1/members/me` + `Authorization: key` | 401, `{"resultCode":"401-2","msg":"Authorization 헤더가 Bearer 형식이 아닙니다.","data":null}` |
| `GET /api/v1/members/me` + `Bearer wrong-api-key` | 401, `{"resultCode":"401-3","msg":"API 키가 유효하지 않습니다.","data":null}` |
| `GET /api/v1/adm/members` + user1 로그인 | 403, `{"resultCode":"403-1","msg":"권한이 없습니다.","data":null}` |
| `GET /api/v1/members/me` + user1 로그인 | 200, user1(id 3) |

- 다섯 응답 모두 커밋 005와 같습니다. 매퍼가 바뀌었는데도 `"data":null`이 그대로 쓰이고 `statusCode`가 빠지는 것을 확인했습니다. 지금은 잭슨 설정을 따로 두지 않아서, 스프링의 매퍼와 `new ObjectMapper()`가 이 값들에 대해 같은 JSON을 만들기 때문입니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![커밋 006 변경점](docs/images/006-diff.png)

### 확인 질문과 답

- Q. 응답이 똑같은데 왜 바꾸나요?
  - A. 지금 같은 것은 잭슨 설정이 없어서입니다. 나중에 `spring.jackson.*` 설정이나 잭슨 모듈을 넣으면 스프링의 매퍼에만 적용됩니다. 그때 `Ut.json`이 따로 만든 매퍼를 쓰고 있으면 컨트롤러 응답과 필터·시큐리티의 오류 응답이 서로 다른 규칙으로 만들어집니다. 매퍼를 하나로 맞춰 두면 그런 일이 생기지 않습니다.
- Q. 앱이 다 뜨기 전에 `Ut.json.toString`을 부르면 어떻게 되나요?
  - A. `objectMapper`가 아직 `null`이라 [82]에서 `NullPointerException`이 나고, [83]의 `catch (Exception e)`가 잡아서 `defaultValue`(인자 하나짜리면 `null`)를 돌려줍니다. 스프링 없이 도는 단위 테스트에서 `Ut.json`을 부를 때도 같습니다. 이 프로젝트에서 `Ut.json`을 부르는 곳은 요청을 처리할 때(필터·시큐리티 핸들러)뿐이라, 그때는 이미 `postConstruct`가 끝나 있습니다.
- Q. 강의 첫 단계처럼 `Ut.json`이 `AppConfig.getObjectMapper()`를 부르면 안 되나요?
  - A. 동작은 같습니다. 다만 범용 도구인 `Ut`가 이 앱의 설정 클래스 `AppConfig`를 import하게 됩니다. 넣어 주는 방식이면 `Ut`는 누가 매퍼를 넣는지 몰라도 되므로 다른 프로젝트에 그대로 가져가거나, 테스트에서 원하는 매퍼를 직접 넣어 쓸 수 있습니다.
- Q. `@PostConstruct` 대신 생성자에서 넣으면 안 되나요?
  - A. 생성자 주입으로 바꾸면 가능합니다. 지금 코드는 세터 주입이라, 생성자가 실행되는 시점에는 아직 `objectMapper`가 비어 있습니다. `@PostConstruct`는 세터 주입까지 끝난 뒤에 불리므로 값이 들어 있는 것이 보장됩니다.

## 커밋 007: 회원·관리자 API에도 Swagger 요약을 붙인다 (128강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/domain/member/member/controller/ApiV1AdmMemberController.java` | `Operation` import 추가. `getItems()`에 `@Operation(summary = "다건 조회")`, `getItem()`에 `@Operation(summary = "단건 조회")` 추가 |
| `src/main/java/com/back/domain/member/member/controller/ApiV1MemberController.java` | `Operation` import 추가. `join()`·`login()`·`logout()`·`me()`에 각각 `@Operation(summary = "가입" / "로그인" / "로그아웃" / "내 정보")` 추가 |
| `src/main/java/com/back/domain/post/post/controller/ApiV1AdmPostController.java` | `Operation` import 추가. `count()`에 `@Operation(summary = "전체 글 개수")` 추가 |

테스트는 바뀌지 않았습니다. API 응답도 그대로이고, 바뀌는 것은 Swagger 문서(`/v3/api-docs`)와 Swagger UI 화면뿐입니다.

### 왜 바꾸나 (128강)

- Swagger UI는 API 하나를 한 줄로 보여 줍니다. 줄에는 HTTP 메서드, 경로, 그리고 **`summary`(요약)**가 나옵니다. `summary`가 없으면 경로만 보여서 `GET /api/v1/members/me`가 무엇을 하는지 경로를 읽고 짐작해야 합니다.
- 글 API(`ApiV1PostController`)와 댓글 API(`ApiV1PostCommentController`), `HomeController`에는 이미 `@Operation(summary = …)`가 붙어 있었습니다. 그런데 **회원 API, 관리자 회원 API, 관리자 글 API 세 컨트롤러에는 없었습니다.** 그래서 Swagger UI에서 어떤 API에는 한글 설명이 있고 어떤 API에는 없는, 들쭉날쭉한 화면이 되었습니다.
- 이 커밋은 남은 세 컨트롤러의 API 7개에 모두 `summary`를 붙여서, Swagger UI의 모든 API가 같은 모양(메서드 + 경로 + 한글 요약)으로 보이게 합니다.
- `@Operation`은 **문서용 어노테이션**입니다. springdoc이 `/v3/api-docs` JSON을 만들 때만 읽고, 요청 처리(매핑, 트랜잭션, 보안)에는 아무 영향이 없습니다. 그래서 테스트도 응답도 바뀌지 않습니다.

### 코드 상세 설명

> 줄 번호는 007 커밋 시점의 파일 기준입니다.

**`ApiV1AdmMemberController.java`**: import

- 왜 추가했나: 아래 [28]·[39]에서 쓰는 `@Operation` 어노테이션 때문입니다.

전 (006):

```java
 5  import com.back.domain.member.member.service.MemberService;
 6  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
 7  import io.swagger.v3.oas.annotations.tags.Tag;
```

후 (007):

```java
 5  import com.back.domain.member.member.service.MemberService;
 6  import io.swagger.v3.oas.annotations.Operation;
 7  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
 8  import io.swagger.v3.oas.annotations.tags.Tag;
```

- **[6]** `import io.swagger.v3.oas.annotations.Operation;`: 이미 쓰고 있는 `@Tag`, `@SecurityRequirement`와 같은 swagger-annotations 라이브러리(springdoc이 함께 가져옴)의 어노테이션입니다. 의존성을 새로 추가할 필요가 없습니다.
- 위치: `io.swagger.v3.oas.annotations` 패키지 바로 아래 클래스라서, 하위 패키지(`.security`, `.tags`)의 import보다 앞에 옵니다(IntelliJ 기본 정렬). 1줄이 들어가서 아래 모든 줄이 1줄씩 내려갑니다(`@RestController`: 전 [17] → 후 [18]).

**`ApiV1AdmMemberController.java`**: 두 API에 요약 붙이기

- 왜 추가했나: 관리자용 회원 목록·회원 하나 조회 API가 Swagger UI에서 경로만 보였습니다. 글 API의 같은 역할 메서드(`ApiV1PostController`의 "다건 조회", "단건 조회")와 같은 이름을 붙여 용어를 맞췄습니다.

전 (006):

```java
25      @GetMapping
26      @Transactional(readOnly = true)
27      public List<MemberWithUsernameDto> getItems() {
...
35      @GetMapping("/{id}")
36      @Transactional(readOnly = true)
37      public MemberWithUsernameDto getItem(@PathVariable int id) {
```

후 (007):

```java
26      @GetMapping
27      @Transactional(readOnly = true)
28      @Operation(summary = "다건 조회")
29      public List<MemberWithUsernameDto> getItems() {
...
37      @GetMapping("/{id}")
38      @Transactional(readOnly = true)
39      @Operation(summary = "단건 조회")
40      public MemberWithUsernameDto getItem(@PathVariable int id) {
```

- **[28]** `@Operation(summary = "다건 조회")`: Swagger UI에서 `GET /api/v1/adm/members` 줄 옆에 "다건 조회"가 나옵니다. 어느 컨트롤러의 다건 조회인지는 묶음 제목(`@Tag`의 "관리자용 API 회원 컨트롤러")이 알려 주므로 요약에 "회원"을 또 쓰지 않습니다.
- **[39]** `@Operation(summary = "단건 조회")`: `GET /api/v1/adm/members/{id}` 줄에 나옵니다.
- 어노테이션 위치: 매핑(`@GetMapping`)과 트랜잭션(`@Transactional`) 다음, 메서드 바로 위입니다. 글·댓글 컨트롤러에서 `@Operation`을 둔 자리와 같게 맞췄습니다. 어노테이션 순서는 동작에 영향이 없습니다.
- `description`이 아니라 `summary`만 쓴 이유: `summary`는 접힌 줄에 바로 보이는 짧은 제목이고, `description`은 줄을 펼쳐야 보이는 긴 설명입니다. 목록에서 한눈에 구분하는 것이 목적이라 `summary`만 둡니다.
- `[29]`의 `getItems()`부터 파일 끝까지 내용은 그대로이고, 줄 번호만 [6]의 import와 [28]의 어노테이션 때문에 2줄(`getItem` 이후는 3줄) 내려갔습니다. 파일은 42줄에서 45줄이 되었습니다.

**`ApiV1MemberController.java`**: import

- 왜 추가했나: 아래 네 API에 붙이는 `@Operation` 때문입니다.

전 (006):

```java
 9  import com.back.global.rsData.RsData;
10  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

후 (007):

```java
 9  import com.back.global.rsData.RsData;
10  import io.swagger.v3.oas.annotations.Operation;
11  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
```

- **[10]** `import io.swagger.v3.oas.annotations.Operation;`: `ApiV1AdmMemberController`와 같은 이유, 같은 정렬 규칙입니다. 1줄이 들어가서 `@SecurityRequirement` import부터 아래가 1줄씩 내려갑니다(`@RestController`: 전 [24] → 후 [25]).

**`ApiV1MemberController.java`**: 네 API에 요약 붙이기

- 왜 추가했나: 회원 컨트롤러는 가입·로그인·로그아웃·내 정보처럼 **성격이 전부 다른** API가 모여 있어서, 경로(`POST /api/v1/members`, `POST /api/v1/members/login` …)만으로는 특히 "가입"이 바로 읽히지 않습니다. 각각 한 단어로 역할을 적었습니다.

전 (006):

```java
 46      @PostMapping
 47      @Transactional
 48      public RsData<MemberDto> join(
...
 81      @PostMapping("/login")
 82      @Transactional(readOnly = true)
 83      public RsData<MemberLoginResBody> login(
...
110      @DeleteMapping("/logout")
111      public RsData<Void> logout() {
...
121      @GetMapping("/me")
122      @Transactional(readOnly = true)
123      public MemberWithUsernameDto me() {
```

후 (007):

```java
 47      @PostMapping
 48      @Transactional
 49      @Operation(summary = "가입")
 50      public RsData<MemberDto> join(
...
 83      @PostMapping("/login")
 84      @Transactional(readOnly = true)
 85      @Operation(summary = "로그인")
 86      public RsData<MemberLoginResBody> login(
...
113      @DeleteMapping("/logout")
114      @Operation(summary = "로그아웃")
115      public RsData<Void> logout() {
...
125      @GetMapping("/me")
126      @Transactional(readOnly = true)
127      @Operation(summary = "내 정보")
128      public MemberWithUsernameDto me() {
```

- **[49]** `@Operation(summary = "가입")`: `POST /api/v1/members` 줄에 나옵니다. REST에서는 "회원 컬렉션에 POST = 회원 하나 생성"이라 경로에 `join`이 없으므로, 요약이 있어야 가입 API임을 바로 알 수 있습니다.
- **[85]** `@Operation(summary = "로그인")`: `POST /api/v1/members/login` 줄에 나옵니다.
- **[114]** `@Operation(summary = "로그아웃")`: `DELETE /api/v1/members/logout` 줄에 나옵니다. 이 메서드는 원래 `@Transactional`이 없어서(DB를 건드리지 않고 쿠키만 지움) `@DeleteMapping` 바로 다음에 붙였습니다.
- **[127]** `@Operation(summary = "내 정보")`: `GET /api/v1/members/me` 줄에 나옵니다.
- 줄 이동: [10]의 import 1줄 + 어노테이션이 하나씩 들어갈 때마다 1줄씩 더 내려갑니다. `join` 이후 2줄, `login` 이후 3줄, `logout` 이후 4줄, `me` 이후 5줄입니다. 메서드 본문은 하나도 바뀌지 않았고, 파일은 128줄에서 133줄이 되었습니다.

**`ApiV1AdmPostController.java`**: import와 요약

- 왜 추가했나: 관리자용 글 개수 API(`GET /api/v1/adm/posts/count`)도 Swagger UI에서 경로만 보였습니다.

전 (006):

```java
 3  import com.back.domain.post.post.service.PostService;
 4  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
25      @GetMapping("/count")
26      @Transactional(readOnly = true)
27      public AdmPostCountResBody count() {
```

후 (007):

```java
 3  import com.back.domain.post.post.service.PostService;
 4  import io.swagger.v3.oas.annotations.Operation;
 5  import io.swagger.v3.oas.annotations.security.SecurityRequirement;
...
26      @GetMapping("/count")
27      @Transactional(readOnly = true)
28      @Operation(summary = "전체 글 개수")
29      public AdmPostCountResBody count() {
```

- **[4]** `import io.swagger.v3.oas.annotations.Operation;`: 위 두 파일과 같습니다. 1줄이 들어가서 아래가 1줄씩 내려갑니다(`@RestController`: 전 [12] → 후 [13]).
- **[28]** `@Operation(summary = "전체 글 개수")`: "개수"만 쓰지 않고 "전체 글"을 붙인 이유는 응답(`AdmPostCountResBody`)의 필드 이름이 `all`이고, `postService.count()`가 조건 없이 `postRepository.count()`로 **모든 글**을 세기 때문입니다. 요약만 보고도 무엇을 세는지 알 수 있게 했습니다.
- 파일은 32줄에서 34줄이 되었습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 실패 0). 테스트 코드는 바꾸지 않았습니다.

- 문서용 어노테이션만 붙인 커밋이라 응답이 바뀌지 않고, 그래서 "구현 전에 실패하는" 테스트도 없습니다. 기존 테스트가 그대로 통과하는 것으로 매핑·트랜잭션·보안 동작이 바뀌지 않았음을 확인했습니다.

**실제 서버에서 확인한 것** (007 코드 서버, `GET /v3/api-docs`)

| API | `summary` |
|---|---|
| `GET /api/v1/adm/members` | 다건 조회 |
| `GET /api/v1/adm/members/{id}` | 단건 조회 |
| `POST /api/v1/members` | 가입 |
| `POST /api/v1/members/login` | 로그인 |
| `DELETE /api/v1/members/logout` | 로그아웃 |
| `GET /api/v1/members/me` | 내 정보 |
| `GET /api/v1/adm/posts/count` | 전체 글 개수 |

- springdoc이 만든 문서 JSON에 7개 요약이 모두 들어갔고, 이제 `summary`가 없는 API는 하나도 없습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![커밋 007 변경점](docs/images/007-diff.png)

### 확인 질문과 답

- Q. `@Operation`을 빼먹으면 API가 동작하지 않나요?
  - A. 동작합니다. springdoc은 `@Operation`이 없어도 `@GetMapping` 같은 매핑을 보고 API를 문서에 올립니다. 그때는 요약 없이 경로만 나오고, 내부 이름(`operationId`)은 메서드 이름(`getItems` 등)으로 정해집니다. 이 커밋 전의 회원 API가 그 상태였습니다.
- Q. 요약을 꼭 한글로 써야 하나요?
  - A. 규칙은 없습니다. 이미 있던 글·댓글 API의 요약이 한글("다건 조회", "작성" …)이라 같은 말투로 맞춘 것입니다. 한 Swagger 화면 안에서 말투가 섞이지 않는 것이 중요합니다.
- Q. 관리자 회원 API와 글 API가 둘 다 "다건 조회"인데 헷갈리지 않나요?
  - A. Swagger UI는 API를 `@Tag` 별로 묶어 보여 줍니다. "관리자용 API 회원 컨트롤러" 묶음 안의 "다건 조회"와 "API 글 컨트롤러" 묶음 안의 "다건 조회"로 나뉘어 보이고, 바로 옆에 경로도 나오므로 구분됩니다.

## 커밋 008: REST API에서 쓰지 않는 시큐리티 기능을 명시적으로 끈다 (129강)

**변경 파일**

| 파일 | 무엇이 바뀌었나 |
|---|---|
| `src/main/java/com/back/global/security/SecurityConfig.java` | `.csrf(...)` 다음에 `.formLogin(...)`, `.logout(...)`, `.httpBasic(...)`, `.sessionManagement(...)`를 `AbstractHttpConfigurer::disable`로 끄는 4줄 추가 |

테스트는 바뀌지 않았습니다. `/api/**` 응답도 그대로이고, 달라진 것은 스프링 시큐리티가 기본으로 처리하던 `/logout` 주소뿐입니다(아래 "실제 서버에서 확인한 것").

### 왜 바꾸나 (129강)

- 스프링 시큐리티는 원래 **서버가 HTML 화면을 그려 주는 웹사이트**를 기준으로 만들어졌습니다. 그래서 로그인 폼(`formLogin`), 로그아웃 주소(`logout`), 브라우저 기본 로그인 창(`httpBasic`), 세션으로 로그인 상태를 관리하는 기능(`sessionManagement`) 같은 것을 갖추고 있습니다.
- 이 프로젝트는 **REST API 서버**입니다. 로그인은 `POST /api/v1/members/login`이 JSON으로 받고, 로그아웃은 `DELETE /api/v1/members/logout`이 쿠키를 지우며, 인증은 `CustomAuthenticationFilter`가 요청마다 `apiKey`·`accessToken`을 읽어서 합니다. 시큐리티의 위 네 기능은 하나도 쓰지 않습니다.
- 강의 제목처럼 **꼭 꺼야 동작하는 것은 아닙니다.** 다만 설정에 "끈다"고 적어 두면, `SecurityConfig`만 읽고도 "이 서버는 폼 로그인·HTTP Basic·시큐리티 로그아웃·세션 관리를 쓰지 않는다"는 것을 바로 알 수 있습니다. 적지 않으면 각 기능이 켜져 있는지 꺼져 있는지 스프링 부트의 기본값을 따로 찾아봐야 합니다.
- 실제로 이 중 하나는 **켜져 있었습니다.** 스프링 부트가 넘겨 주는 `HttpSecurity`에는 `logout`이 기본으로 들어 있어서, 변경 전 서버는 `/logout`으로 요청이 오면 시큐리티가 가로채 `/login?logout`으로 보내는(302) 응답을 했습니다. 우리 앱에는 `/login` 화면이 없으니 쓸모없는 응답입니다. 이 커밋 뒤에는 `/logout`이 다른 없는 주소처럼 404가 됩니다.

### 코드 상세 설명

> 줄 번호는 008 커밋 시점의 파일 기준입니다.

**`SecurityConfig.java`**: 쓰지 않는 기능 끄기

- 왜 추가했나: 위 "왜 바꾸나"처럼, REST API에서 쓰지 않는 시큐리티 기능을 설정에 드러내 끄기 위해서입니다. 바로 위의 `.csrf(AbstractHttpConfigurer::disable)`([50])도 같은 이유(쿠키 세션 기반 폼 전송을 막는 기능이라 API 서버에는 필요 없음)로 이미 꺼 두었던 것이라, 그 아래에 나란히 두었습니다.

전 (007):

```java
44                  .headers(
45                          headers -> headers
46                                  .frameOptions(
47                                          HeadersConfigurer.FrameOptionsConfig::sameOrigin
48                                  )
49                  )
50                  .csrf(AbstractHttpConfigurer::disable)
51                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
52                  .exceptionHandling(
```

후 (008):

```java
44                  .headers(
45                          headers -> headers
46                                  .frameOptions(
47                                          HeadersConfigurer.FrameOptionsConfig::sameOrigin
48                                  )
49                  )
50                  .csrf(AbstractHttpConfigurer::disable)
51                  .formLogin(AbstractHttpConfigurer::disable)
52                  .logout(AbstractHttpConfigurer::disable)
53                  .httpBasic(AbstractHttpConfigurer::disable)
54                  .sessionManagement(AbstractHttpConfigurer::disable)
55                  .addFilterBefore(customAuthenticationFilter, UsernamePasswordAuthenticationFilter.class)
56                  .exceptionHandling(
```

- 네 줄 모두 모양이 같습니다. `.기능(설정 람다)`에 `AbstractHttpConfigurer::disable`을 넘깁니다. 각 기능의 설정 객체(`FormLoginConfigurer`, `LogoutConfigurer` …)는 모두 `AbstractHttpConfigurer`를 상속하고, `disable()`은 그 설정을 `HttpSecurity`에서 빼 버려 관련 필터가 만들어지지 않게 합니다. `configurer -> configurer.disable()`을 메서드 참조로 줄여 쓴 것입니다. 이미 import된 `AbstractHttpConfigurer`([10])를 그대로 쓰므로 import는 바뀌지 않았습니다.
- **[51]** `.formLogin(AbstractHttpConfigurer::disable)`: 폼 로그인을 끕니다. 켜면 시큐리티가 `GET /login` 로그인 화면과 `POST /login`(아이디·비밀번호 폼 처리)을 만들어 줍니다. 우리 로그인은 JSON을 받는 `POST /api/v1/members/login`이므로 필요 없습니다. 스프링 부트가 넘겨 주는 `HttpSecurity`에는 폼 로그인이 원래 켜져 있지 않아서(변경 전에도 `GET /login`은 404), 이 줄은 동작을 바꾸지 않고 **"쓰지 않는다"를 적어 두는 역할**입니다.
- **[52]** `.logout(AbstractHttpConfigurer::disable)`: 시큐리티의 로그아웃 처리를 끕니다. 이 기능은 `/logout` 요청을 필터에서 가로채 인증 정보를 지우고 `/login?logout`으로 보냅니다. 우리 로그아웃은 컨트롤러의 `DELETE /api/v1/members/logout`이 `apiKey`·`accessToken` 쿠키를 지우는 방식이라 겹칠 이유가 없습니다. 네 줄 중 **실제 동작이 바뀌는 줄**입니다(302 → 404). 경로가 `/logout`과 `/api/v1/members/logout`으로 달라서, 우리 로그아웃 API는 전에도 지금도 시큐리티 로그아웃과 부딪히지 않습니다.
- **[53]** `.httpBasic(AbstractHttpConfigurer::disable)`: HTTP Basic 인증을 끕니다. 켜면 `Authorization: Basic base64(아이디:비밀번호)` 헤더로 로그인하고, 인증이 없을 때 브라우저가 아이디·비밀번호 팝업 창을 띄웁니다. 우리 서버는 `Authorization: Bearer …`만 받습니다. 폼 로그인처럼 원래 켜져 있지 않았으므로 동작은 같습니다. 그래서 변경 전후 모두 `Basic` 헤더를 보내면 `CustomAuthenticationFilter`가 `401-2`("Bearer 형식이 아닙니다")로 막습니다.
- **[54]** `.sessionManagement(AbstractHttpConfigurer::disable)`: 세션 관리 설정(로그인할 때 세션 아이디를 바꾸는 세션 고정 보호, 동시 로그인 수 제한, 세션 만료 처리 등)을 끕니다. 우리 인증은 요청마다 쿠키나 헤더로 새로 하고 세션에 로그인 상태를 저장하지 않으므로 이 기능들을 쓸 일이 없습니다. 로그인 응답에도 변경 전후 모두 `JSESSIONID` 쿠키는 없고 `apiKey`·`accessToken`만 내려옵니다.
- 위치: `.csrf(...)`와 같은 "끄는 설정" 묶음으로 보이도록 [50] 바로 아래에 두었습니다. `HttpSecurity` 설정은 순서와 관계없이 `http.build()`([90]) 때 한꺼번에 적용되므로, 어디에 두어도 결과는 같습니다.
- 4줄이 들어가서 아래가 모두 4줄씩 내려갔고 내용은 그대로입니다(`addFilterBefore`: 전 [51] → 후 [55], `return http.build();`: 전 [86] → 후 [90]). 파일은 88줄에서 92줄이 되었습니다.

**테스트 결과**: `./gradlew test` 전체 통과 (40개, 실패 0). 테스트 코드는 바꾸지 않았습니다.

- 테스트는 모두 `/api/**` 주소를 부르고, 그 주소의 인증·인가는 `CustomAuthenticationFilter`와 `authorizeHttpRequests`가 맡습니다. 꺼진 네 기능은 여기에 끼어들지 않으므로 응답이 바뀌지 않고, 그래서 "구현 전에 실패하는" 테스트도 없습니다. 기존 401-1·401-2·401-3·403-1과 로그인·로그아웃 테스트가 그대로 통과하는 것으로 이를 확인했습니다.

**실제 서버에서 확인한 것** (007 코드 서버와 008 코드 서버에 같은 요청)

| 요청 | 007 | 008 |
|---|---|---|
| `GET /logout` | 302, `Location: /login?logout` | 404 |
| `POST /logout` | 302, `Location: /login?logout` | 404 |
| `GET /login` | 404 | 404 |
| `GET /api/v1/members/me` + `Authorization: Basic …`(user1:1234) | 401, `401-2` | 401, `401-2` |
| `POST /api/v1/members/login` (user1) | 200, `apiKey`·`accessToken` 쿠키 (`JSESSIONID` 없음) | 200, 같음 |

- 008 서버에서는 커밋 006에서 확인한 응답도 다시 불러 봤고 모두 같았습니다. `GET /api/v1/members/me`는 인증 정보 없이 401 `401-1`, user1 로그인으로 200 user1(id 3), `GET /api/v1/adm/members`는 user1 로그인으로 403 `403-1`입니다.
- 바뀐 것은 시큐리티가 기본으로 처리하던 `/logout` 하나뿐입니다. 나머지 네 줄 중 셋(`formLogin`·`httpBasic`·`sessionManagement`)은 이 앱에서 원래 쓰이지 않던 기능을 "쓰지 않는다"고 적어 둔 것이라 응답이 같습니다.

**결과 화면**: API 응답이 바뀌지 않아 diff를 캡처했습니다.

![커밋 008 변경점](docs/images/008-diff.png)

### 확인 질문과 답

- Q. 원래 켜져 있지 않은 기능을 왜 굳이 끄나요?
  - A. 켜져 있는지 아닌지가 설정 파일에 보이지 않기 때문입니다. 스프링 부트·시큐리티 버전마다 기본값이 조금씩 다르고, 실제로 이 커밋 전에는 `logout`이 켜져 있어서 `/logout`이 302를 돌려주고 있었습니다. 네 기능을 모두 적어서 끄면 기본값을 몰라도 `SecurityConfig`만 보고 이 서버가 무엇을 쓰지 않는지 알 수 있습니다.
- Q. `logout`을 끄면 우리 로그아웃 API(`DELETE /api/v1/members/logout`)도 안 되나요?
  - A. 됩니다. 꺼진 것은 시큐리티가 필터에서 `/logout` 주소를 가로채는 기능이고, 우리 로그아웃은 컨트롤러 메서드가 쿠키를 지우는 일반 API입니다. 로그아웃 테스트가 그대로 통과합니다.
- Q. `sessionManagement`를 끄면 서버가 세션을 전혀 만들지 않게 되나요?
  - A. 아닙니다. 끈 것은 세션 고정 보호·동시 세션 제한 같은 **세션 관리 기능**입니다. 세션을 아예 쓰지 않게 하려면 반대로 `sessionManagement`를 켜 둔 채 정책을 `SessionCreationPolicy.STATELESS`로 정하는 방법이 따로 있습니다. 이 앱은 인증 정보를 세션에 저장하지 않아서, 지금도 로그인 응답에 `JSESSIONID`가 생기지 않습니다.
- Q. `/login`, `/logout`은 `anyRequest().permitAll()`인데 왜 404인가요?
  - A. `permitAll()`은 "인증 없이 지나가도 된다"는 뜻일 뿐, 그 주소를 처리할 컨트롤러가 있다는 뜻이 아닙니다. 시큐리티를 통과한 뒤 맞는 컨트롤러도 정적 파일도 없으니 스프링 MVC가 404를 돌려줍니다. 변경 전 `/logout`이 302였던 것은 컨트롤러까지 가기 전에 시큐리티의 로그아웃 필터가 먼저 응답했기 때문입니다.
