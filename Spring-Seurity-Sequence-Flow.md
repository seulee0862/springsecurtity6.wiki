
1) user의 보안 페이지 접근 첫 시도요청
2) AuthorizationFilter, DefaulLoginPageGeneratingFilter와 같은 필터들에의해 유저의 로그인여부 식별 및 로그인페이지 redirect처리 됩니다.
3) user가 입력한 credential이 Spriing Security Filter에의해 인터셉터 됩니다.
4) AuthenticationManager가 로그인 form object로부터 name, passwrd를 추출한후 ProviderManager의 authenticate() method에 의해UsernamePasswordAuthenticationToken 생성합니다.
5) 인증 관리자의 구현체인 providerManager는 지정된 인증 개체 스타일을 지원하는 사용 가능한 인증 제공자 목록을 식별합니다.
6)DaoAuthenticationProvider invokes the method loadUserByUsername() of ImMemoryUserDetailsManager to load the user details from memory. once the user details loaded, it takes help from the default password encoder implementation to compare the password and validate if the user is authentic or not

---

<img width="1624" alt="Screenshot 2024-02-23 at 5 34 36 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/47164dd1-7f43-4248-b468-0f2c0f1f3cdb">

---

<img width="1599" alt="Screenshot 2024-02-23 at 5 34 51 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/53f70303-d5c9-4704-bec8-3638ad17f7b1">
