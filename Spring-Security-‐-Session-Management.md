# Authentication Persistence and Session Management
인증 요청을 처리하는 애플리케이션이 있게 되면, 해당 인증이 향후 요청에서 어떻게 유지되고 복원될지 고려하는 것이 중요합니다.

이것은 기본적으로 자동으로 이루어지므로 추가 코드가 필요하지 않지만, HttpSecurity에서 requireExplicitSave가 의미하는 바를 아는 것이 중요합니다.

원한다면, requireExplicitSave가 수행하는 작업이나 그 중요성에 대해 자세히 알아볼 수 있습니다. 그렇지 않으면 대부분의 경우 이 섹션을 완료했습니다.

그러나 떠나기 전에, 다음 사용 사례 중 어느 것이 귀하의 애플리케이션에 적합한지 고려해 보십시오:

* 세션 관리의 구성 요소를 이해하고 싶습니다.
* 동시에 로그인할 수 있는 사용자 수를 제한하고 싶습니다.
* 스프링 시큐리티가 대신 처리하는 것이 아니라 직접 인증을 저장하고 싶습니다.
* 수동으로 인증을 저장하고 있으며 이를 제거하고 싶습니다.
* SessionManagementFilter를 사용하고 있으며 그것으로부터 벗어나는 데 도움이 필요합니다.
* 세션 외의 다른 것에 인증을 저장하고 싶습니다.
* 상태가 없는(stateless) 인증을 사용하고 있지만 여전히 세션에 저장하고 싶습니다.
* SessionCreationPolicy.NEVER를 사용하고 있지만 애플리케이션이 여전히 세션을 생성하고 있습니다.

## Understanding Session Management’s Components
Session Management 지원은 함께 작동하여 기능을 제공하는 몇 가지 구성 요소로 구성됩니다. 그 구성 요소들은 SecurityContextHolderFilter, SecurityContextPersistenceFilter 및 SessionManagementFilter입니다.
> **스프링 시큐리티 6에서는 SecurityContextPersistenceFilter와 SessionManagementFilter가 기본적으로 설정되어 있지 않습니다. 더불어, 모든 애플리케이션은 SecurityContextHolderFilter 또는 SecurityContextPersistenceFilter 중 하나만 설정해야 하며, 둘 다 설정해서는 안 됩니다.**

### SessionManagementFilter
SessionManagementFilter는 현재 SecurityContextHolder의 내용과 SecurityContextRepository의 내용을 비교하여 현재 요청 중에 사용자가 인증되었는지를 결정합니다. 이는 일반적으로 사전 인증(pre-authentication) 또는 리멤버-미(remember-me)와 같은 비대화형 인증 메커니즘을 통해 이루어집니다. 저장소에 보안 컨텍스트가 포함되어 있으면 필터는 아무 것도 하지 않습니다. 그렇지 않고 스레드-로컬 SecurityContext에 (익명이 아닌) Authentication 객체가 포함되어 있다면, 필터는 이전 필터 스택에서 인증이 이루어졌다고 가정합니다. 그러면 구성된 SessionAuthenticationStrategy를 호출합니다.

사용자가 현재 인증되지 않은 경우, 필터는 유효하지 않은 세션 ID(예: 타임아웃으로 인해)가 요청되었는지 확인하고, 설정된 경우 구성된 InvalidSessionStrategy를 호출합니다. 가장 일반적인 행동은 단순히 고정 URL로 리다이렉션하는 것이며, 이는 표준 구현인 SimpleRedirectInvalidSessionStrategy에 의해 캡슐화됩니다. 후자는 앞서 설명한 바와 같이 네임스페이스를 통해 유효하지 않은 세션 URL을 구성할 때도 사용됩니다.

### SessionManagementFilter 벗어나기
스프링 시큐리티 5에서는 기본 구성이 SessionManagementFilter에 의존하여 사용자가 방금 인증되었는지 감지하고 SessionAuthenticationStrategy를 호출합니다. 이로 인한 문제는 일반적인 설정에서 모든 요청에 대해 HttpSession을 읽어야 한다는 것을 의미합니다.

스프링 시큐리티 6에서는 기본적으로 인증 메커니즘 자체가 SessionAuthenticationStrategy를 호출해야 합니다. 이는 인증이 완료되었을 때를 감지할 필요가 없으며 따라서 모든 요청에 대해 HttpSession을 읽을 필요가 없음을 의미합니다.

### SessionManagementFilter 벗어날 때 고려해야 할 사항
스프링 시큐리티 6에서는 기본적으로 SessionManagementFilter가 사용되지 않으므로, sessionManagement DSL의 일부 메소드는 아무런 효과가 없습니다.
* `sessionAuthenticationErrorUrl ` => 인증 메커니즘에서 AuthenticationFailureHandler를 구성합니다.
* `sessionAuthenticationFailureHandler` => 인증 메커니즘에서 AuthenticationFailureHandler를 구성합니다.
* `sessionAuthenticationStrategy` => 인증 메커니즘에서 SessionAuthenticationStrategy를 구성합니다.

## 인증 정보 저장 위치 사용자 정의
기본적으로 스프링 시큐리티는 HTTP 세션에 보안 컨텍스트를 저장합니다. 그러나 이를 사용자 정의하고 싶은 몇 가지 이유가 있을 수 있습니다:

* HttpSessionSecurityContextRepository 인스턴스에 대해 개별 세터를 호출하고 싶을 수 있습니다.
* 수평 확장을 가능하게 하기 위해 캐시나 데이터베이스에 보안 컨텍스트를 저장하고 싶을 수 있습니다.

먼저, SecurityContextRepository의 구현을 생성하거나, HttpSessionSecurityContextRepository와 같은 기존 구현을 사용해야 합니다. 그런 다음, 이를 HttpSecurity에 설정할 수 있습니다.

SecurityContextRepository 사용자 정의하기
```Java
@Bean
public SecurityFilterChain filterChain(HttpSecurity http) {
    SecurityContextRepository repo = new MyCustomSecurityContextRepository();
    http
        // ...
        .securityContext((context) -> context
            .securityContextRepository(repo)
        );
    return http.build();
}
```
> 위의 구성은 SecurityContextHolderFilter와 UsernamePasswordAuthenticationFilter와 같은 참여하는 인증 필터에 SecurityContextRepository를 설정합니다. 무상태 필터에서도 설정하려면, 무상태 인증을 위한 SecurityContextRepository 사용자 정의 방법을 참고하세요.

### 인증 정보를 수동으로 저장하기
예를 들어, 스프링 시큐리티 필터에 의존하는 대신 사용자를 수동으로 인증하는 경우가 있을 수 있습니다. 이를 위해 사용자 정의 필터나 스프링 MVC 컨트롤러 엔드포인트를 사용할 수 있습니다. 요청 사이에 HttpSession에서 인증 정보를 저장하고 싶다면,
```Java
private SecurityContextRepository securityContextRepository =
        new HttpSessionSecurityContextRepository();

@PostMapping("/login")
public void login(@RequestBody LoginRequest loginRequest, HttpServletRequest request, HttpServletResponse response) {
    UsernamePasswordAuthenticationToken token = UsernamePasswordAuthenticationToken.unauthenticated(
        loginRequest.getUsername(), loginRequest.getPassword());
    Authentication authentication = authenticationManager.authenticate(token);
    SecurityContext context = securityContextHolderStrategy.createEmptyContext();
    context.setAuthentication(authentication);
    securityContextHolderStrategy.setContext(context);
    securityContextRepository.saveContext(context, request, response);
}

class LoginRequest {

    private String username;
    private String password;

    // getters and setters
}
```