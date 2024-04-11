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












