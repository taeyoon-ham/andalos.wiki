# Servlet Application Architecture
* [Guide](https://docs.spring.io/spring-security/reference/servlet/architecture.html)

# Default Filter
* DisableEncodeUrlFilter
* WebAsyncManagerIntegrationFilter
* SecurityContextHolderFilter
* HeaderWriterFilter
* CsrfFilter
* LogoutFilter
* UsernamePasswordAuthenticationFilter
* DefaultLoginPageGeneratingFilter
* DefaultLogoutPageGeneratingFilter
* BasicAuthenticationFilter
* RequestCacheAwareFilter
* SecurityContextHolderAwareRequestFilter
* AnonymousAuthenticationFilter
* ExceptionTranslationFilter
* AuthorizationFilter
```Text
UsernamePasswordAuthenticationFilter
DefaultLoginPageGeneratingFilter
DefaultLogoutPageGeneratingFilter
BasicAuthenticationFilter

위 4개의 필터는 브라우저 기반의 http 인증을 사용할 때 호출된다.
Form 기반 login 을 사용하지 않을 경우 4개의 필터는 제외된다.
```

# Security Config
## SecurityFilterChain
```Java

	@Bean
	public SecurityFilterChain filterChain(HttpSecurity http) throws Exception {
		http
			.csrf(AbstractHttpConfigurer::disable) 
			.addFilterBefore(new JwtAuthenticationCustomFilter(jwtCustomProvider, SECRET_KEY),
				UsernamePasswordAuthenticationFilter.class)
			.authorizeHttpRequests(authorizeRequests ->
				authorizeRequests
					.requestMatchers(
						AntPathRequestMatcher.antMatcher("/api/**")
					).authenticated() // api 가 포함된 url 은 인증된 사용자만.
					.requestMatchers(
						AntPathRequestMatcher.antMatcher("/api/service/**")
					).hasAuthority("ROLE_MEMBER") // /api/service/** 는 회원만.
					.requestMatchers(
						AntPathRequestMatcher.antMatcher("/api/admin/**")
					).hasAuthority("ROLE_ADMIN") // /api/admin/** 는 어드민만.
					.requestMatchers(
						AntPathRequestMatcher.antMatcher("/**")
					).permitAll()
			);
		return http.build();
	}
```
* 여기서는 Rest 기반의 token 인증방식으로 할 것이기에 `.csrf(AbstractHttpConfigurer::disable)` 는 disable 처리한다.
* disable 을 명시하지 않을 경우 api 호출시 csrf token 이 없기에 403 에러가 발생한다.
* token 인증처리를 담당하는 JwtAuthenticationCustomFilter 를 별도로 만들어 UsernamePasswordAuthenticationFilter 이전에 추가한다. (`.addFilterBefore(new JwtAuthenticationCustomFilter(jwtCustomProvider, SECRET_KEY), UsernamePasswordAuthenticationFilter.class)`)
* `.formLogin` 을 설정하지 않았기 때문에 UsernamePasswordAuthenticationFilter 는 작동되지 않으나 JwtAuthenticationCustomFilter 가 위치 해야 할 곳은 UsernamePasswordAuthenticationFilter 이전에 있어야 한다.
* URL 은 크게 3가지로 분리한다.
* 첫번째, /api/** 에 해당하는 url 은 인증처리가 되어야 한다.
* 두번째, /api/service/** 에 해당하는 url 은 회원권한이 있어야 한다.
* 세번째, /api/admin/** 에 해당하는 url 은 어드민권한이 있어야 한다.
* 여기서의 권한은 흔히들 말하는 메뉴별 권한, 유저별 권한, 부서별 권한 보다는 조금 더 넓은 범위의 서비스별 권한으로 해석하는 것이 옳다.
* Actor 가 어드민 사용자인지, BtoC 사용자인지, BtoB 사용자인지 구별하여 서비스별로 권한 체크할 때 사용해야 활용 범위가 넓어진다.