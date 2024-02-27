# Spring Seurity Sequence Flow 핵심정리

1) user의 보안 페이지 접근 첫 시도요청

2) AuthorizationFilter, DefaulLoginPageGeneratingFilter와 같은 필터들에의해 
유저의 로그인여부 식별 및 로그인페이지 redirect처리 됩니다.

3) user가 입력한 credential이 Spriing Security Filter에의해 인터셉터 됩니다.

4) AuthenticationManager가 로그인 form object로부터 name, passwrd를 추출한후 
ProviderManager의 authenticate() method에 의해\UsernamePasswordAuthenticationToken 생성합니다.

5) 인증 관리자의 구현체인 providerManager는 지정된 인증 개체 스타일을 지원하는 사용 가능한 인증 제공자 목록을 식별합니다.

6) DaoAuthenticationProvider는 ImMemoryUserDetailsManager의 메서드 loadUserByUserName()을 호출하여 메모리에서 사용자 세부 정보를 로드합니다.  
   사용자 세부 정보가 로드되면 기본 암호 인코더 구현의 도움을 받아 암호를 비교하고 유효햔 사용자를 식별합니다.

7) 인증정보가 포함된 객체를 ProivderManager에게 전달합니다.

8) ProviderManager는 해당 객체의 성공여부를 식별하고, 성공한 정보라면 다른 AuthenticationProviders와 추가로직을, 그렇지 않다면 객체를 그대로 Spring Security Filters로 전달합니다.

9) Authentication object(전달받은 인증객체)는 Security Context의 저장한 후 user에게 반환됩니다.

---

<img width="1624" alt="Screenshot 2024-02-23 at 5 34 36 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/47164dd1-7f43-4248-b468-0f2c0f1f3cdb">

---

<img width="1599" alt="Screenshot 2024-02-23 at 5 34 51 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/53f70303-d5c9-4704-bec8-3638ad17f7b1">
