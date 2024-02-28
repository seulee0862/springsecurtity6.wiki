# Spring Security Filters란?
- 일련의 Spring 보안 필터는 각 요청을 가로채고 함께 작동하여 인증이 필요한지 여부를 식별합니다.

## Authentication
- UsernamePasswordAuthenticationFilter와 같은 필터는 HTTP 요청에서 사용자 이름/비밀번호를 추출하고 인증 유형 개체를 준비합니다.

## AuthenticationManager
- 필터의 요청을 받으면 사용 가능한 인증 제공자에게 사용자 세부 정보의 유효성 검사를 위임합니다. 사용 가능한 모든 인증 제공자를 관리하는 것은 인증 관리자의 책임입니다.
- 만약 Spring Security 프레임워크로 충족되지 않는 사용자 정의 인증 요구 사항이 있다면, 인터페이스를 직접 구현함으로써 새로운 인증 로직을 구축할 수 있습니다.

## AuthenticationProvider
- AuthenticationProviders는 인증을 위해 사용자 세부 정보를 검증하는 핵심 로직을 모두 갖추고 있습니다

## UserDetailsManamger / UserDetailsService
- User Details Manager / User Details Service는 DB/스토리지 시스템에서 User Details를 검색, 생성, 업데이트, 삭제하는 데 관여합니다.

## PasswordEncoder
- 암호화 및 해싱에 도움이 되는 서비스 인터페이스 입니다.

## SecurityContext
- 요청이 인증되면 일반적으로 SecurityContextHolder에 의해 관리되는 스레드 로컬 SecurityContext에 인증이 저장됩니다. 

---

<img width="1027" alt="Screenshot 2024-02-23 at 3 20 32 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/b21477f9-66b8-4858-87fd-6a9e325f50a2">


---

<img width="545" alt="Screenshot 2024-02-23 at 3 23 12 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/32fbe2f5-839c-476c-af7f-4f20e3e95437">

---

