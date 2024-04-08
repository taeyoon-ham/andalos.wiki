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