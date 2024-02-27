## UserDetails Service(Interface) 
- 사용자별 데이터를 로드하는 코어 인터페이스입니다.
프레임워크 전체에서 사용자 DAO로 사용되며 DaoAuthentication Provider에서 사용하는 전략입니다.
인터페이스는 읽기 전용 방식을 하나만 요구하므로 새로운 데이터 액세스 전략에 대한 지원이 간소화됩니다.
- method
  - loadUserByUsername : 사용자 이름을 기준으로 사용자를 찾습니다. 실제 구현에서 검색은 대소문자를 구분할 수도 있고, 구현 인스턴스가 구성되는 방식에 따라 대소문자를 구분할 수도 있습니다

## UserDetailsManager(Interface)
- 새 사용자를 생성하고 기존 사용자를 업데이트할 수 있는 기능을 제공하는 UserDetailsService의 확장입니다.
- method
  - createUser
  - updateUser
  - deleteUser
  - changePassword
  - userExists

## UserDetailsManager 구현체
- InMemoryUserDetailsManger
- JdbcUserDetailsMananger
- LdapUserDetailsUser

---

<img width="1437" alt="Screenshot 2024-02-27 at 10 24 42 AM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/a75a8838-c5e9-419c-88e9-fc60e0c99dec">

---

<img width="1411" alt="Screenshot 2024-02-27 at 2 42 36 PM" src="https://github.com/seulee0862/springsecurtity6/assets/84488007/1e975daa-f793-45a2-8168-3aafa4b323f5">
