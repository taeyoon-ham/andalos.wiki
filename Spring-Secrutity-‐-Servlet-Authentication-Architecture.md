# Authentication
Spring Security는 인증에 대한 포괄적인 지원을 제공합니다. 전반적인 서블릿 인증 아키텍처에 대해 논의하는 것부터 시작합니다. 예상할 수 있듯이 이 섹션은 아키텍처가 구체적인 흐름에 어떻게 적용되는지에 대한 많은 논의 없이 아키텍처를 설명하는 보다 추상적입니다.

원하는 경우 사용자가 인증할 수 있는 구체적인 방법은 인증 메커니즘을 참조할 수 있습니다. 이 섹션에서는 인증하려는 특정 방법에 중점을 두고 특정 흐름이 작동하는 방식을 설명하기 위해 아키텍처 섹션을 다시 가리킵니다.

## Authentication Mechanisms
* Username and Password : 사용자 이름/비밀번호로 인증하는 방법
* OAuth 2.0 Login : OpenID Connect 및 비표준 OAuth 2.0 로그인(예: GitHub)을 사용한 OAuth 2.0 로그인
* SAML 2.0 Login : SAML 2.0 로그인 중앙 인증 서버(CAS) - 중앙 인증 서버(CAS) 지원
* Remember Me - 세션 만료 후 사용자를 기억하는 방법
* JAAS Authentication - JAAS 인증
* Pre-Authentication Scenarios - SiteMinder 또는 Java EE 보안과 같은 외부 메커니즘으로 인증하지만 일반적인 악용에 대한 인증 및 보호를 위해 여전히 Spring Security를 ​​사용합니다.
* X509 Authentication - X509 인증

# Servlet Authentication Architecture
Servlet Security 확장 : The Big Picture를 확장하여 Servlet 인증에 사용되는 Spring Security의 주요 아키텍처 구성 요소를 설명합니다. 이러한 부분이 어떻게 결합되는지 설명하는 구체적인 흐름이 필요한 경우 Authentication Mechanisms 관련 섹션을 살펴보세요.

* SecurityContextHolder - SecurityContextHolder는 Spring Security가 인증된 사람에 대한 세부 정보를 저장하는 곳입니다.
* SecurityContext - SecurityContextHolder 에서 가져오며 현재 인증된 사용자의 인증을 포함합니다.
* Authentication - 인증을 위해 사용자가 제공한 자격 증명을 제공하기 위해 AuthenticationManager에 대한 입력이거나 SecurityContext의 현재 사용자일 수 있습니다.
* GrantedAuthority - 인증 시 주체에게 부여되는 권한(예: 역할, 범위 등)
* AuthenticationManager - Spring Security의 필터가 인증을 수행하는 방법을 정의하는 API입니다. * ProviderManager - 가장 일반적인 AuthenticationManager 구현입니다.
* AuthenticationProvider - 특정 유형의 인증을 수행하기 위해 ProviderManager에서 사용됩니다.
* Request Credentials with AuthenticationEntryPoint - 클라이언트에서 자격 증명을 요청하는 데 사용됩니다(예: 로그인 페이지로 리디렉션, WWW-* 인증 응답 전송 등).
* AbstractAuthenticationProcessingFilter - 인증에 사용되는 기본 필터입니다. 이는 또한 높은 수준의 인증 흐름과 여러 부분이 함께 작동하는 방식에 대한 좋은 아이디어를 제공합니다.










